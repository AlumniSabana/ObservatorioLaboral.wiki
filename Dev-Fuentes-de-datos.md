# Fuentes de datos

Cada dato que ve el usuario tiene una **naturaleza**. El selector de fuentes y las etiquetas de la interfaz la hacen explícita porque mezclarlas sin decirlo sería engañoso.

| Naturaleza | Qué significa | Fuentes |
|---|---|---|
| **Observado** | Vacantes reales publicadas. Miden lo que el mercado *publica*, no lo que existe. | Adzuna, Google Jobs, LinkedIn, SPE |
| **Normativo** | Qué requiere una ocupación típicamente, no cuánto se demanda hoy. | O\*NET, CNO/SENA |
| **Declarado** | Cifras publicadas por su editor, no medidas por el Observatorio. | Informes PDF de terceros, GEIH/OLE (estadística oficial) |

## Vacantes (el “catálogo” de mercados)
Definido en `Tendencias/tendencias_service.py` → `FUENTES_CATALOGO`. Cada tendencia se guarda con su `(fuente, pais)`.

| Fuente | Códigos de mercado | Cómo se obtiene | Profundidad histórica |
|---|---|---|---|
| **Adzuna** | `us`, `gb`, `ca`, `mx`, `es` | API oficial. *Backfill* mensual hacia el pasado | ~26 meses |
| **Google Jobs** | `co` | SerpApi (cupo mensual de búsquedas, se renueva el día 19) | Solo ~2 meses hacia atrás por recolección (fechas relativas “hace 3 días”) |
| **LinkedIn** | `co_li`, `mx_li`, `ar_li`, `cl_li`, `pe_li` | Endpoint público *jobs-guest* (ofertas, nunca perfiles) | Igual que Google Jobs |

### Por qué LinkedIn lleva sufijo `_li`
`leer_observaciones()` combina países ignorando `fuente`. Si LinkedIn Colombia usara `co`, se sumaría con Google Jobs Colombia y se contaría dos veces el mismo mercado. Por eso **todo** país de LinkedIn lleva `<iso>_li` (`Tendencias/linkedin_sync.py → _pais_linkedin`).

### Reglas de LinkedIn (de cumplimiento, no de rendimiento)
- Solo ofertas públicas de empresas; nunca perfiles ni datos de personas.
- Requiere `LINKEDIN_HABILITADO=true` (aprobación institucional).
- Huella mínima: máx. 3 páginas por keyword (`LINKEDIN_MAX_PAGINAS`), 3 s de pausa (`LINKEDIN_PAUSA_SEG`).
- Un **429 detiene toda la corrida**; nunca se reintenta, ni se rota IP, ni se usan proxies.
- La ubicación es texto libre y las ubicaciones **con tilde no resuelven** (“México”, “Perú” devuelven EE. UU.): en `PAISES_LATAM` se escriben sin tilde (“Mexico”, “Peru”).

## Fuentes de competencias y ocupaciones
| Fuente | Qué aporta | Notas |
|---|---|---|
| **O\*NET 27.3** | Competencias y tecnologías normativas por ocupación, RIASEC, Job Zone | Requiere `ONET_API_KEY`; en inglés, se traduce al mostrar. Se cachea (`Tendencias/_cache_onet.json`, `ONet/_cache_perfil_onet.json`): **bórralos si cambias traducciones**. |
| **CNO 2025 (SENA)** | Habilidades y conocimientos por ocupación, taxonomía oficial colombiana | Mapeo **propio**, distinto del que usa GEIH. |
| **SPE** (Servicio Público de Empleo) | Competencias observadas y tendencia mensual (~1,8 M de vacantes reales) | Anexos hasta **sep-2023**; se actualiza a mano (`SPE/cargar_tendencias.py`). |

## Fuentes salariales y de egresados
| Fuente | Qué aporta |
|---|---|
| **GEIH (DANE)** | Ingreso laboral real por ocupación, pivotado por programa vía CNO (JSON precalculado en `Salarios/data`) |
| **OLE (MinEducación)** | Ingreso de egresados por programa (bandas de SMMLV) |
| **TRM** | Conversión a COP de salarios de Adzuna (`Salarios/trm_service.py`) |

## Programas académicos
`PROGRAMAS_KEYWORDS` (inglés, para Adzuna) y `PROGRAMAS_KEYWORDS_CO` (español, para Google Jobs y LinkedIn) en `config.py`: **29 programas**. Cada vacante se etiqueta con `programa_relacionado` según la **keyword buscada**, no según su título. Dos filtros protegen la calidad:

- `es_pertinente(programa, titulo)` + `EXCLUSIONES_PROGRAMA`: descarta atribuciones engañosas del *full-text search* (p. ej. “registered nurse” trayendo “Registered Veterinary Nurse” a Enfermería).
- `coincide_con_keyword(keyword, titulo)`: descarta vacantes cuyo título no contiene **todas** las palabras significativas de la keyword. Nació por el *backfill* de Adzuna (el orden `sort_direction=up` desactiva la relevancia de la API y devuelve 70–99 % de ruido) y hoy se aplica **al recolectar y al leer** en todas las fuentes. Es la causa principal de que algunas combinaciones tengan pocos datos (compara por subcadena exacta, sin lematizar). Ver [Problemas conocidos](Dev-Problemas-conocidos).

## Fuentes evaluadas y descartadas
Jooble (solo indexa EE. UU.), Careerjet (Colombia con datos muy pobres), Talent.com y WhatJobs (requieren cuenta aprobada y endpoint propio). Antes de evaluar una fuente nueva, revisa si ya se descartó por esto.
