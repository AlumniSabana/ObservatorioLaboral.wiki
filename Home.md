# Observatorio Laboral — TalentHub UniSabana

Plataforma web que analiza el **mercado laboral para los egresados de la Universidad de La Sabana**: combina vacantes reales (Adzuna, Google Jobs, LinkedIn), fuentes normativas (O\*NET, CNO/SENA) y estadística oficial (GEIH, SPE, OLE) en un conjunto de análisis organizados por **programa académico** (29 programas), más asistentes de IA que ayudan a interpretarlos.

![Observatorio Laboral: Tendencias](images/tendencias-01-filtros-kpis.png)

Esta wiki tiene **tres manuales**. Elige el tuyo:

## 👤 Manual del usuario
Para quien consulta el Observatorio (no requiere cuenta).

1. [Primeros pasos](Usuario-Primeros-pasos) — el menú, cómo leer las cifras y el selector de fuentes
2. [Tendencias](Usuario-Tendencias) — qué cargos crecen; mapa por departamento
3. [Competencias](Usuario-Competencias) — competencias y tecnologías más demandadas
4. [Cursos y formación](Usuario-Cursos-y-formacion) — buscar formación
5. [Análisis salarial](Usuario-Analisis-salarial) — cuánto se gana por programa
6. [Perfil ocupacional](Usuario-Perfil-ocupacional) — un programa en una vista, con PDF
7. [Empresas](Usuario-Empresas) — asistente sobre empresas y cultura
8. [Informes](Usuario-Informes) — catálogo de informes con análisis e insights
9. [Chat flotante y “Sobre el observatorio”](Usuario-Chat-flotante-y-Sobre)
10. [Preguntas frecuentes y glosario](Usuario-Preguntas-frecuentes-y-glosario)

## 🛠 Manual del administrador
Para el equipo que mantiene el Observatorio (requiere sesión de Administrador).

1. [Acceso y sesión](Admin-Acceso-y-sesion) — login, roles y permisos
2. [Tendencias: actualizar los datos](Admin-Tendencias-y-actualizacion-de-datos) — fuentes consultadas, semáforo de SerpApi, “Actualizar histórico”
3. [Informe general (PDF)](Admin-Informe-general) — panorama completo descargable
4. [Recolección por consola](Admin-Recoleccion-por-consola) — `actualizar_local.py`
5. [Informes](Admin-Informes) — subir, revisar, validar y generar insights
6. [Empresas: dashboard de uso](Admin-Empresas-dashboard-de-uso) — preguntas y costos
7. [Mantenimiento y buenas prácticas](Admin-Mantenimiento-y-buenas-practicas)

## 💻 Guía del desarrollador
Para quien continúe el desarrollo: cómo está construida la aplicación, de las páginas a la base de datos.

1. [Arquitectura general](Dev-Arquitectura)
2. [Entorno local y despliegue](Dev-Entorno-local-y-despliegue)
3. [Frontend](Dev-Frontend)
4. [Backend y API](Dev-Backend-y-API)
5. [Base de datos](Dev-Base-de-datos)
6. [Fuentes de datos](Dev-Fuentes-de-datos)
7. [Motor de tendencias](Dev-Motor-de-tendencias)
8. [Normalización de datos](Dev-Normalizacion-de-datos)
9. [Autenticación y permisos](Dev-Autenticacion-y-permisos)
10. [Informes e insights](Dev-Informes-e-insights)
11. [Asistentes de IA](Dev-Asistentes-de-IA)
12. [Cómo extender el sistema](Dev-Como-extender)
13. [Pruebas automáticas](Dev-Pruebas-automaticas)
14. [Problemas conocidos y deuda técnica](Dev-Problemas-conocidos)

---

## Resumen en una mirada

| | |
|---|---|
| **Frontend** | Next.js + React + TypeScript + Tailwind + Recharts + jsPDF (Vercel) |
| **Backend** | FastAPI / Python (Render) |
| **Base de datos** | Supabase (Postgres) |
| **IA** | Claude (chat flotante) · Gemini (Empresas e insights de informes) |
| **Roles** | Usuario (sin cuenta, solo lectura) · Administrador (login) |
| **Repositorio** | [AlumniSabana/ObservatorioLaboral](https://github.com/AlumniSabana/ObservatorioLaboral) |

> Los datos son **públicos y no contienen información personal**. Las cifras son una muestra recolectada periódicamente, no el universo del mercado: lee [Cómo leer las cifras](Usuario-Primeros-pasos#cómo-leer-las-cifras-importante).
