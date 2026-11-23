# Problemas conocidos y deuda técnica

Lista honesta de lo que **no está resuelto**, con su causa y qué haría falta. Un informe de QA completo (2.700 combinaciones de demanda, 900 de tendencias y los 29 programas) está en el repositorio: [`docs/qa/2026-09-27-qa-datos-informe.md`](https://github.com/AlumniSabana/ObservatorioLaboral/blob/main/docs/qa/2026-09-27-qa-datos-informe.md). Y el informe de la entrega paralela, en `docs/entregas/`.

## Datos y calidad

| # | Problema | Causa | Qué haría falta |
|---|---|---|---|
| 1 | **`coincide_con_keyword` descarta más de la mitad de Colombia** (~54 %; programas como Ciencias Políticas 100 %, Ing. de Bioproducción 100 %, RR. II. 85 %) | Compara por **subcadena exacta sin lematizar**: “Administración de Empresas” no pasa para la keyword `administrador de empresas`; plural, femenino y sinónimos fallan | Lematización mínima, aceptar N−1 palabras o cambiar keywords. **Cambia todas las vistas**: decidirlo con el equipo |
| 2 | Colombia tiene **pocas tendencias** (819 de 900 combinaciones con 0–2 términos) | Google Jobs/LinkedIn dan fechas relativas: ~2 meses por recolección; el mínimo es 3 | Recolectar con regularidad. **No** bajar `MIN_PERIODOS` |
| 3 | La dimensión **Sector** está vacía para Colombia/LatAm | Google Jobs y LinkedIn no traen categoría (`industries` de LinkedIn requiere el detalle de cada oferta) | Ocultar la gráfica cuando ninguna fuente la tenga; traer el detalle multiplicaría las peticiones a LinkedIn |
| 4 | **Keywords de Adzuna con 99 % de ruido** (`organizational development`, `talent management`, `business administration`, `public policy`, `diplomat`) | La API devuelve resultados sin relación cuando se pide el pasado | Sustituirlas por cargos concretos |
| 5 | Ciencias Políticas, Ing. de Bioproducción y RR. II. **sin señal** | Poco volumen con las keywords actuales | Keywords mejores; no es cuestión de umbral |
| 6 | Inglés residual en top-15 al filtrar programa + experiencia en mercados Adzuna | Faltan modificadores en la composición (`supply chain`, `early childhood`, `area manager operations`) | Curar `CARGOS` con `/tendencias/cargos-descartados` y las ~40 propuestas del informe de QA |
| 7 | El **respaldo** de `traducir_cargo` pierde preposiciones (“Analista compras”) y duplica cargos (“Analista de inversiones” / “Analista inversiones”) | `normalize_title` quita `de/la/en/y` antes del diccionario | Respaldo desde el título crudo |
| 8 | **Empresas duplicadas** por variante (EY/ey, Adecco ×3, Manpower ×2) y placeholders (“Confidential Careers”, “Importante empresa del sector X”) | Sin normalización de clave de empresa | Clave normalizada + regex de prefijo en `_EMPRESAS_CONFIDENCIALES` |
| 9 | **2 de los 18 sectores sin datos** (Agroindustria; Energía, agua y servicios públicos) | Ninguna etiqueta fuente se mapea allí | Revisar el mapeo `GRUPOS_SECTOR` |
| 10 | Competencias O\*NET: ~13 tecnologías en inglés; **EyF y EyF Virtual sin skills** (SOC `13-2051.00`) | Traducciones faltantes; ese SOC no trae skills en O\*NET | Revisar el SOC asignado y traducir |
| 11 | 7 programas con **exactamente el mismo análisis salarial** | GEIH pivotada por CNO de 2 dígitos | Mayor granularidad requiere otra fuente |
| 12 | **El SPE está congelado** en sep-2023 | Los anexos son cortes puntuales | Cargar un corte nuevo cuando se publique |
| 13 | Sin recolección de Google Jobs recientes | Cupo de SerpApi (renueva el 19) | Correr [la recolección](Admin-Recoleccion-por-consola) mensualmente |

## Interfaz

| # | Problema | Detalle |
|---|---|---|
| 14 | **Perfil ocupacional: condición de carrera.** Si cambias de programa mientras carga el anterior, una respuesta vieja puede pisar a la nueva y se ven datos mezclados (p. ej. ocupación de un programa con competencias de otro) | `perfil-ocupacional/page.tsx` no cancela la petición anterior. Arreglo típico: bandera de “vigente” o `AbortController` en el `useEffect` |
| 15 | **Informe general (PDF):** las barras de “Cargos crecientes” salen **todas llenas** | El índice de tendencia llega al tope (100) en muchos cargos; mostrar vacantes o el *score* real en vez del tope |
| 16 | **Modo oscuro** sin pulir | La plantilla reacciona a `prefers-color-scheme`; con el sistema en oscuro, el texto navy queda sobre tarjetas oscuras. Decisión de producto: pulirlo o forzar el esquema claro (`color-scheme: light`) |
| 17 | Dashboard de Empresas muestra “Costo medio: · modelos: —” cuando está vacío | Cosmético: ocultar la línea si no hay datos |
| 18 | El título de la pestaña aún dice “Alumni Sabana - Observatorio Laboral” | `metadata` en `layout.tsx`; el logo ya es TalentHub |
| 19 | `/conditions` y `/demand` | Páginas estáticas heredadas, fuera del menú y sin datos reales: eliminar o conectar |
| 20 | El archivo `public/logo-alumni.png` ya no se usa | Se puede eliminar |

## Operación y seguridad

| # | Problema | Detalle |
|---|---|---|
| 21 | **`POST /tendencias/recolectar` es síncrono** (20+ min) | El navegador puede cortar la petición; el resultado queda en `/tendencias/actualizacion/estado` pero la UI no lo consulta al recargar. Usar la consola o hacer la corrida asíncrona |
| 22 | Sin límite de intentos en `/auth/login`; CORS `*` con `allow_credentials` | Añadir *rate limiting* y fijar orígenes en producción |
| 23 | Credenciales de prueba conocidas | Cambiar `ADMIN_EMAIL`/`ADMIN_PASSWORD` antes de producción |
| 24 | **`POST /informes/extraer`**: sin límite de tamaño de archivo | Ahora es solo Admin, pero conviene limitar los MB |
| 25 | Las preguntas del chat pueden contener datos personales | Definir retención (sugerido 90 días) |
| 26 | Dos `GEMINI_API_KEY` en dos entornos | Confirmar a qué proyecto de GCP se factura cada una; una sin acceso a `generateContent` devuelve 403 |
| 27 | `WinError 10035` en el servidor local de Windows durante cargas en frío | Transitorio; reintentar funciona |
| 28 | **Sin suite de pruebas automatizadas** | La verificación es manual (`tsc`, scripts en memoria, revisión visual) |

## Documentación
- El `README.md` de la raíz está **parcialmente desactualizado**: aún menciona GitHub Pages / exportación estática, LinkedIn “desactivado por defecto” y `document-reader.tsx` (eliminado). Esta wiki es la referencia vigente.
- `.github/workflows/nextjs.yml` (despliegue a GitHub Pages) es **legado**: el frontend se sirve desde Vercel.
- Existe `docs/` con los informes de QA y de entregas, útiles como contexto histórico de decisiones.
