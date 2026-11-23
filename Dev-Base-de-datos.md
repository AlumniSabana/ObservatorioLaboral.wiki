# Base de datos (Supabase)

El backend usa la **service key** de Supabase (`SUPABASE_SERVICE_KEY`), así que no hay políticas RLS entre el backend y la base: la seguridad vive en la API (ver [Autenticación y permisos](Dev-Autenticacion-y-permisos)).

> **Límite de 1000 filas.** Supabase corta silenciosamente cada consulta en 1000 filas. Toda lectura grande **debe paginar** (`.range(i, i+999)` en bucle). Olvidarlo produce conteos “casi correctos” que cuesta mucho detectar. Los lectores existentes (`fetch_jobs_from_db`, `leer_historico`, `geografia._leer_tabla`…) ya paginan.

## Tablas

### Vacantes crudas, una por fuente
| Tabla | Fuente | Notas |
|---|---|---|
| `vacantes` | Adzuna | Recolección “normal” (las ~100 más recientes por keyword). Se usa para analítica salarial. |
| `vacantes_google` | Google Jobs (SerpApi) | Trae `location`, `city`, modalidad, plataforma de origen. |
| `vacantes_linkedin` | LinkedIn | Solo ofertas públicas (empresa, ciudad, fecha). Columna `pais` (`co`, `mx`, `ar`, `cl`, `pe`). **Nunca datos de personas.** |

### Agregadas / calculadas
| Tabla | Qué es | La escribe | La lee |
|---|---|---|---|
| `vacantes_historicas` | Muestra histórica unificada: backfill de Adzuna + sincronización de Google Jobs y LinkedIn. **Nunca se borra.** `fuente` + `pais` identifican el mercado (`co` = Google Jobs, `co_li` = LinkedIn Colombia, `mx_li`…). | `historical_collector`, `google_jobs_sync`, `linkedin_sync` | Tendencias, Demanda actual, Skills |
| `muestreo_volumen` | Volumen **real** por keyword/mes/país (resta de ventanas de Adzuna) para ponderar la muestra | `historical_collector` | `tendencias_service` |
| `tendencias_observaciones` | Series ya calculadas (dimensión × término × mes × fuente × país × programa × seniority) | `recalcular_todo()` | `GET /tendencias` |

### Fuentes oficiales y normativas
`spe_ocupaciones`, `spe_competencias`, `spe_tendencias` (SPE) · `sena_cno_ocupaciones`, `sena_cno_atributos` (SENA CNO 2025) · `ole_ibc_sabana`, `ole_ibc_nacional` (OLE). Se cargan con scripts (`SPE/cargar_tendencias.py`, etc.); el SPE publica cortes puntuales y **no se actualiza solo**.

### Informes e insights
| Tabla | Qué guarda |
|---|---|
| `informes` | Un informe PDF de un tercero: título, editor, año, cobertura, `hash_pdf` (único), `estado` (`borrador` · `validado` · `retirado`) |
| `informes_observaciones` | Cada skill extraída del informe, con su página y su cita literal |
| `insights_generados` | Insights de IA: `tipo` (`individual` · `conjunto`), `informe_ids text[]`, `informes jsonb` (snapshot), `titulo`, `contenido` (Markdown), `modelo`, `motivo_grupo` |

### Uso del asistente
| Tabla | Qué guarda |
|---|---|
| `preguntas_asistente` | Una fila por pregunta hecha en los chats: `categoria`, `pagina`, `pregunta`, `pregunta_normalizada`, `sesion_id` (aleatorio, sin datos personales), `modelo`, tokens y costo **estimado** |

> El texto libre de las preguntas puede contener datos personales (Ley 1581 de 2012). Defina una política de retención (sugerido: borrar a los 90 días) y documéntela.

## Migraciones (`src/backend/migrations/`)
Se aplican **a mano** en el *SQL Editor* de Supabase, en orden (no hay herramienta automática).

| Archivo | Crea |
|---|---|
| `002_tendencias.sql` | `vacantes_historicas`, `muestreo_volumen`, `tendencias_observaciones` |
| `003_tendencias_filtros.sql` | Columnas de segmentación (programa, seniority…) |
| `004_google_jobs_tendencias.sql` | Integración de Google Jobs a Tendencias/Skills |
| `005_linkedin.sql` | `vacantes_linkedin` |
| `006_informes.sql` | `informes`, `informes_observaciones` |
| `007_spe_competencias.sql` | `spe_ocupaciones`, `spe_competencias` |
| `008_spe_tendencias.sql` | `spe_tendencias` |
| `009_sena_cno.sql` | `sena_cno_ocupaciones`, `sena_cno_atributos` |
| `010_ole_ibc.sql` | `ole_ibc_sabana`, `ole_ibc_nacional` |
| `011_preguntas_asistente.sql` | `preguntas_asistente` |
| `012_insights_generados.sql` | `insights_generados` |

- La tabla `vacantes` (Adzuna) y `vacantes_google` ya existían antes de estas migraciones. El docstring de `google_jobs_service.py` menciona un `001_vacantes_google.sql` que **no existe** en la carpeta; si se reconstruye desde cero hay que crearla a mano.
- El código **degrada con gracia** si una tabla nueva no existe (p. ej. `preguntas_asistente` o `insights_generados`): la API responde `disponible: false` y la interfaz dice “pendiente de aplicar la migración 0XX”, en lugar de fallar.
- `insights_generados` no tiene clave foránea a `informes` a propósito: guarda un *snapshot* (`informes jsonb`) para que un insight siga siendo legible aunque el informe se elimine.
