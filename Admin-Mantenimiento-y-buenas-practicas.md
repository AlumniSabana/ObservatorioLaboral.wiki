# Mantenimiento y buenas prácticas

Una lista de lo que el Administrador debe hacer con regularidad para que el Observatorio siga siendo confiable.

## Rutina sugerida

| Frecuencia | Tarea | Dónde |
|---|---|---|
| **Mensual** | Actualizar el histórico (Adzuna, Google Jobs, LinkedIn) y recalcular | [Tendencias](Admin-Tendencias-y-actualizacion-de-datos) o [consola](Admin-Recoleccion-por-consola) |
| **Mensual** | Revisar el semáforo de SerpApi **antes** de recolectar (el cupo se renueva el día 19) | Panel de Tendencias |
| **Mensual** | Descargar el [Informe general](Admin-Informe-general) y compartirlo con la Dirección | Tendencias |
| **Cuando haya novedades** | Subir, revisar y validar informes nuevos; retirar los desactualizados | [Informes](Admin-Informes) |
| **Trimestral** | Revisar el [dashboard de uso](Admin-Empresas-dashboard-de-uso) y los costos del asistente | Empresas |
| **Trimestral** | Revisar la lista de cargos que el sistema descarta por estar en inglés (para curar el diccionario) | `GET /tendencias/cargos-descartados` (requiere sesión) |
| **Cuando el DANE/SPE/OLE publique** | Cargar los nuevos cortes de datos oficiales | Equipo de desarrollo |
| **Antes de fin de año** | Actualizar los precios de Gemini si cambian (los vigentes cambian el 1/1/2027) | Variables de entorno |

## Qué hace falta de parte del equipo de desarrollo
Algunas tareas no se hacen desde la interfaz: cargar un nuevo corte del SPE, añadir un país a LinkedIn, ampliar el diccionario de cargos, aplicar una migración. Están explicadas en la [Guía del desarrollador](Dev-Arquitectura); ver sobre todo [Cómo extender el sistema](Dev-Como-extender).

## Reglas que no conviene romper
1. **LinkedIn solo con aprobación institucional** (`LINKEDIN_HABILITADO`). Solo ofertas públicas de empresas, nunca perfiles ni datos de personas. Ante un 429, **detenerse**: no reintentar ni rotar IP ni usar proxies.
2. **No agotar el cupo de SerpApi.** Respeta el semáforo.
3. **No subir informes confidenciales**: los informes validados y sus insights son públicos para los usuarios.
4. **No mezclar** cifras observadas, normativas y declaradas: la interfaz las separa a propósito; no “promedies” a mano.
5. **No bajes los umbrales de calidad** de las tendencias para “tener más datos” (ver [Motor de tendencias](Dev-Motor-de-tendencias)): produce señales falsas.
6. **Cuida las credenciales**: cámbialas antes de producción, no las compartas y no las escribas en el código.

## Cuando los usuarios preguntan “¿por qué no hay datos de…?”
- Un programa o cargo con pocas vacantes: suele ser **falta de datos o de historia**, no un error. Las fuentes colombianas son recientes y solo alcanzan ~2 meses hacia atrás por recolección; hay que recolectar con regularidad para acumular meses.
- La dimensión **Sector** está vacía para Colombia y Latinoamérica porque Google Jobs y LinkedIn no traen categoría.
- Varios programas con el mismo salario: es la granularidad de la GEIH (2 dígitos del CNO).

## Copias de seguridad
La base de datos vive en Supabase (revisa su plan de *backups*). La tabla `vacantes_historicas` **nunca se borra** y es la más valiosa: no se puede reconstruir hacia el pasado con Google Jobs ni LinkedIn.
