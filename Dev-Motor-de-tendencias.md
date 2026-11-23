# Motor de tendencias

Responde “¿qué cargos y sectores crecen?” usando la **fecha real de publicación** de cada vacante. Está en `src/backend/Tendencias/`. Lee primero la cabecera de `tendencias_service.py`: tiene sutilezas que conviene conocer antes de tocar nada.

## Flujo completo

```mermaid
flowchart TD
    subgraph Recolección
      A1[Adzuna backfill<br/>historical_collector] --> H
      A2[Google Jobs → vacantes_google] -->|google_jobs_sync| H
      A3[LinkedIn → vacantes_linkedin] -->|linkedin_sync| H
    end
    H[(vacantes_historicas)] --> N[Normalización<br/>traducir_cargo · ubicaciones]
    V[(muestreo_volumen)] --> R
    N --> R[recalcular_todo<br/>agregar + ponderar + clasificar]
    R --> T[(tendencias_observaciones)]
    T --> API[GET /tendencias]
    H --> D[demanda_actual<br/>GET /tendencias/demanda]
    H --> G[geografia<br/>GET /tendencias/departamentos]
```

- **Tendencias** (`GET /tendencias`): lee series **ya calculadas** de `tendencias_observaciones`.
- **Demanda actual** (`GET /tendencias/demanda`): agrega *al vuelo* sobre `vacantes_historicas` (con caché de 10 min).
- **Departamentos** (`GET /tendencias/departamentos`): agrega al vuelo sobre las tablas crudas de Google Jobs y LinkedIn Colombia (caché de 5 min). Ver [Normalización de datos](Dev-Normalizacion-de-datos).

Mientras no se corra “Actualizar histórico” (o `recalcular_todo()`), los cambios de normalización **no se ven** en la serie de tendencias.

## Por qué el *scrape* normal no sirve para tendencias
`POST /scrape` trae solo las ~100 vacantes más recientes por keyword: el 91 % cae en un mismo mes. Por eso el *backfill* (`historical_collector.py`) escribe aparte en `vacantes_historicas`, que nunca se borra.

## Cómo se llega al pasado (Adzuna)
Adzuna no tiene filtro “publicado antes de X”, pero combinar `max_days_old=D` con `sort_direction=up` aterriza justo en el borde de edad `D`: barriendo `D` se muestrea cualquier mes. Efecto colateral: `sort_direction=up` **desactiva el orden por relevancia**, de ahí el filtro `coincide_con_keyword`.

## Por qué se pondera la muestra
Se piden ~50 vacantes por keyword y mes: una muestra balanceada por construcción, no por demanda real. El campo `count` de la API da el volumen real de la ventana; restando ventanas consecutivas se obtiene el volumen real por mes, que pondera cada vacante (se guarda en `muestreo_volumen`).

## La métrica es el *share*, no el conteo
Adzuna retira vacantes viejas de su índice (atrición), así que los volúmenes absolutos no son comparables entre meses. Sí lo es el reparto **dentro** de cada mes: `share = vacantes del término / vacantes del mes`. La atrición afecta a todas las keywords por igual y se cancela al dividir.

## Combinar varios países
`paises` acepta varios mercados. Se combinan **promediando el share** de cada uno (cada país pesa igual), nunca sumando volúmenes: EE. UU. concentra ~93 % del volumen estimado y sumarlo haría invisibles a México o España. Google Jobs (`co`) y LinkedIn (`co_li`) son mercados **distintos** a propósito.

## Clasificación
Regresión lineal **ponderada** (más peso a los meses recientes) sobre la serie de shares. La pendiente se normaliza contra la media simple y se clasifica con umbral simétrico `UMBRAL = 0.08` en `creciente` / `estable` / `decreciente`. Para competencias los umbrales son **asimétricos** (más fácil caer a “en declive”, más difícil subir a “emergente”).

## Filtros de calidad (constantes en `tendencias_service.py`)
Operan sobre la **muestra cruda**, nunca sobre cifras ponderadas (un peso alto convertiría una vacante suelta en “señal”).

| Constante | Valor | Significado |
|---|---|---|
| `MIN_VACANTES_MES` | 25 | Un mes con menos vacantes muestreadas no es representativo |
| `MIN_VACANTES_MES_PROGRAMA` | 3 | Lo mismo, pero al filtrar por un programa (volúmenes menores) |
| `MIN_PERIODOS` | 3 | Se necesitan ≥ 3 meses válidos para hablar de tendencia |
| `MIN_MUESTRA_TOTAL` | 15 | El término debe aparecer en ≥ 15 vacantes reales en total |

`terminos_validos_combinados()` decide la validez de un término **sumando todos los mercados**: sin eso, “Abogado” (41 vacantes en 16 meses) quedaba fuera porque ningún mercado por sí solo llegaba a 15.

> **No bajes estos umbrales para “tener más datos”.** Se barrieron hasta 1 y no rescatan a los programas sin señal (Ciencias Políticas, Relaciones Internacionales, Ing. de Bioproducción): su problema es el volumen y las keywords, no el umbral.

## Filtros de la página y dónde se aplican

| Filtro | Se aplica en | Notas |
|---|---|---|
| Fuentes (`paises`) | Tendencias, Demanda, Competencias | Ver [Fuentes de datos](Dev-Fuentes-de-datos) |
| Programa | Tendencias, Demanda | Etiqueta `programa_relacionado` + `es_pertinente` sobre el título |
| Nivel de experiencia | Tendencias, Demanda | `Tendencias/seniority.py`: Senior · Junior · Recién graduado · No especificado, **inferido del título** |
| Grupos de la CUOC | **Solo Demanda actual** (no la serie) | `Tendencias/escolaridad.py`. Grandes Grupos 1–5 de la CUOC; el filtro se llama así por su origen histórico (“escolaridad”). El grupo 6–9 no se ofrece. |
| Sector | Tendencias (dimensión), Demanda | 18 grupos económicos (`traducciones.GRUPOS_SECTOR_18`) |

`no_especificado` **no** significa “sin dato”: es la inmensa mayoría de los títulos, que simplemente no declaran nivel.

## Limitación estructural: Colombia tiene poca historia
Google Jobs y LinkedIn solo entregan fechas **relativas** (“hace 3 días”), así que cada recolección alcanza ~2 meses hacia atrás. Con `MIN_PERIODOS = 3`, la mayoría de las combinaciones colombianas quedan sin tendencia hasta que se acumulen meses. Por eso:
- el análisis por departamento es una **foto del estado actual**, no una serie;
- la dimensión **Sector** está vacía para Colombia/LatAm (Google Jobs y LinkedIn no traen categoría);
- la solución es **recolectar periódicamente**, no cambiar el código.

## Análisis por departamento (`geografia.py`)
- Lee `vacantes_google` y `vacantes_linkedin` (Colombia) y **aplica el mismo filtro `coincide_con_keyword`** que el resto, para que el conteo coincida con Tendencias.
- Detecta el departamento buscando un nombre conocido en **cualquier** componente de `location` (`"Medellín, Antioquia"`, `"Cali, Valle del Cauca, Colombia"`, `"Cundinamarca, Colombia"`). Llave: **código DANE** (no el nombre: el GeoJSON trae nombres sin tildes).
- Lo que dice solo “Colombia” se reporta aparte como “Sin departamento”; nunca se reparte.
- `MIN_MUESTRA_DEPARTAMENTO = 30`: por debajo se muestra con aviso de muestra insuficiente.
- El mapa sale de `public/geo/colombia-departamentos.json` (33 geometrías simplificadas; ver el README de esa carpeta).
