# Backend y API

FastAPI en `src/backend`. Punto de entrada: `main.py` (todas las rutas). La lógica vive en un paquete por dominio. Swagger: `http://localhost:8000/docs`.

## Módulos

| Carpeta / archivo | Responsabilidad |
|---|---|
| `main.py` | Todas las rutas HTTP, CORS, inclusión del router de auth |
| `auth.py` | Login, token firmado y la dependencia `requiere_admin` |
| `config.py` | Variables de entorno, `PROGRAMAS_KEYWORDS` (EN) y `_CO` (ES), `es_pertinente`, `coincide_con_keyword` |
| `traducciones.py` | Diccionarios y cascada de traducción de cargos, sectores (18 grupos) y modalidades |
| `Adzuna/` | Recolección de vacantes de Adzuna, cliente de Supabase compartido, `normalize_title`, lectura paginada |
| `GoogleJobs/` | Recolección vía SerpApi (`google_jobs_service.py`) y semáforo de cuota (`serpapi_cuota.py`) |
| `LinkedIn/` | Recolección de ofertas públicas por país (`PAISES_LATAM`) |
| `Tendencias/` | Motor de tendencias, demanda actual, competencias demandadas, geografía, orquestador de actualización, sincronizadores. Ver [Motor de tendencias](Dev-Motor-de-tendencias) |
| `ONet/`, `SENA/`, `SPE/`, `OLE/` | Fuentes normativas y oficiales de competencias y empleo |
| `Salarios/` | GEIH pivotado por programa + TRM |
| `Perfil/` | Agregador del Perfil ocupacional (salario + skills + O\*NET + seniority + tendencia + ciudades + sectores) |
| `Informes/` | Ingesta de PDFs, validación, insights (Gemini), insights conjuntos, similitud. Ver [Informes e insights](Dev-Informes-e-insights) |
| `Asistente/` | Contexto factual del chat “Empresas” y registro de preguntas |
| `Documentos/` | Lector de PDF ad-hoc con Claude (efímero) |
| `migrations/` | SQL versionado (ver [Base de datos](Dev-Base-de-datos)) |
| `actualizar_local.py` | Recolección completa desde consola (ver [Recolección por consola](Admin-Recoleccion-por-consola)) |

## Endpoints

🔒 = exige sesión de Administrador. El resto es de lectura pública.

### Análisis (lo que consume el frontend)
| Ruta | Qué devuelve |
|---|---|
| `GET /tendencias` | Serie temporal + clasificación + insights. Parámetros: `dimension` (`cargo`·`sector`), `programa`, `seniority`, `paises` (lista separada por comas), `desde`, `hasta`, `top` |
| `GET /tendencias/opciones` | Valores de filtro con datos: programas, seniority, fuentes disponibles, dimensiones |
| `GET /tendencias/demanda` | Top de cargos, sectores, empresas y programas. Añade `escolaridad` (grupos CUOC) |
| `GET /tendencias/departamentos` | Panel completo por departamento de Colombia (`programa`, `paises=co,co_li`) |
| `GET /skills-demandadas` | Ranking de competencias o tecnologías (`tipo`) |
| `GET /skills-demandadas/evolucion` | Serie suavizada de las top skills |
| `GET /analytics/salarios?programa=` | Salario GEIH + SPE + OLE por programa |
| `GET /perfil-ocupacional?programa=&paises=` | Perfil completo de un programa |
| `GET /spe/*`, `/ole/*`, `/sena/*` | Datos oficiales |
| `GET /programas` | Lista de programas |
| `GET /vacantes/por-cargo` | Vacantes individuales de un cargo (ventana emergente de las barras) |
| `GET /asistente/contexto` | Resumen factual para el chat de Empresas |

### Informes
`GET /informes` (`?estado=validado\|borrador\|retirado\|todos`) · `GET /informes/{id}/detalle` · `GET /informes/{id}/similares` · `GET /informes/comparativa` · `GET /informes/contraste` · `GET /informes/insights-generados?informe_id=&tipo=`
🔒 `POST /informes/extraer` · `POST /informes` · `POST /informes/{id}/validar` · `POST /informes/{id}/retirar` · `DELETE /informes/{id}` · `POST /informes/insights` · `POST /informes/insights-conjuntos/candidatos` · `POST /informes/insights-conjuntos`

### Operación (Admin)
| Ruta | Qué hace |
|---|---|
| 🔒 `POST /tendencias/recolectar` | Orquestador: todas las fuentes y zonas + recálculo. 409 si ya hay una corrida |
| 🔒 `GET /tendencias/fuentes/estado` | Última búsqueda por fuente/zona |
| 🔒 `GET /tendencias/serpapi/estado` | Semáforo de cuota de SerpApi |
| 🔒 `GET /tendencias/actualizacion/estado` | Estado/última corrida del orquestador (memoria del proceso) |
| 🔒 `GET /tendencias/cargos-descartados` | Títulos en inglés intraducibles, para curar el diccionario |
| 🔒 `POST /tendencias/sincronizar-google` / `-linkedin` | Copia las tablas crudas a `vacantes_historicas` |
| 🔒 `POST /scrape`, `POST /scrape/linkedin` | Recolección “cruda” de una fuente |
| 🔒 `GET /asistente/preguntas/resumen` | Dashboard de uso del asistente |
| `POST /asistente/preguntas` | Registro de una pregunta (lo llama `/api/chat`, abierto) |
| `GET /linkedin/estado` | Si LinkedIn está habilitado |

### Sesión
`POST /auth/login` · `GET /auth/yo` · `GET /health`

## Convenciones del código
- **Errores**: los handlers devuelven `JSONResponse(status_code=…, content={"error": …})`; el guard de auth usa `HTTPException` (`{"detail": …}`). El frontend lee ambas formas.
- **Cachés en memoria** (se pierden al reiniciar): `fetch_jobs_from_db` (60 s), demanda actual (10 min), geografía (5 min). Los endpoints que recalculan llaman a `invalidar_*`.
- **Cachés en disco** (gitignored): `Tendencias/_cache_onet.json`, `_cache_opciones.json`, `_cache_ubicaciones.json`, `ONet/_cache_perfil_onet.json`, `GoogleJobs/_uso_serpapi.json`. Bórralas si cambias traducciones.
- **Degradar con gracia**: si una tabla o credencial falta, el servicio responde vacío con un aviso en vez de tirar 500.
- **Windows**: el servidor local puede dar `WinError 10035` (socket no bloqueante) en cargas en frío; es transitorio, reintentar funciona.
