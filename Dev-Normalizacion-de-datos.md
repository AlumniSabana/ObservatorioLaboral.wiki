# Normalización de datos

Los títulos de cargo, sectores y ciudades llegan sucios (inglés, ubicaciones pegadas, variantes de tildes). Toda la limpieza vive en `src/backend/traducciones.py` y módulos hermanos; se aplica de forma **compartida** (Tendencias, Demanda, Departamentos, Perfil).

## 1. Cargos: `traducir_cargo`
`normalize_title()` (en `Adzuna/adzuna_service.py`) simplifica el título (minúsculas, quita seniority, números, stopwords, estandariza `engineer/developer…`) y luego `traducir_cargo()` lo lleva a una etiqueta en español con una **cascada de 4 niveles**, de más preciso a más general:

```
canonizar → exacto → prefijo → contenido → composición → respaldo
```

| Nivel | Qué hace |
|---|---|
| **canonizar** | Plegado de tildes/espacios y ruido (`canonizar_cargo(texto, plegar=True)`: pliega para *comparar*, conserva tildes para *mostrar*) |
| **exacto** | Búsqueda en el diccionario `CARGOS` (cientos de entradas curadas) |
| **prefijo / contenido** | El título empieza por / contiene una clave conocida |
| **composición** | Arma el cargo con núcleo + modificadores (`_NUCLEOS`, `_MODIFICADORES`: p. ej. “Supply Chain Analyst” → “Analista de cadena de suministro”) |
| **respaldo** | Mejor esfuerzo en español |

Si **nada** traduce y el título *parece* inglés (`_parece_ingles`, heurística de léxico y sufijos), `traducir_cargo` devuelve **`None`**: ese título se descarta de la dimensión *cargo* (la vacante sigue contando en total, sector y programa). El Admin puede ver qué se descartó en `GET /tendencias/cargos-descartados` para **curar `CARGOS`**.

> Reglas de oro al añadir entradas:
> - Una entrada nueva se mide primero en memoria con filas reales (ver *Cómo verificar* abajo).
> - Cuidado con palabras que son vocabulario de cargo y también ciudad (“Control”, “Banco”, “Mesa”): ver `_NUNCA_UBICACION`.
> - “software engineer” **no** se colapsa a “engineer”: llega entero al diccionario (“Ingeniero de software”).
> - Tras cambiar traducciones hay que **recalcular** (Actualizar histórico o `recalcular_todo`) y borrar las cachés `_cache_*.json`.

## 2. Ubicaciones dentro del cargo
Ej.: “Analista de Datos Bogotá” → “Analista de datos”.
- Lista curada `_UBICACIONES` (cualquier posición) + lista **dinámica** (`Tendencias/ubicaciones.py`): lee los 32 departamentos de `geografia.DEPARTAMENTOS` y las ciudades distintas de `vacantes_google.city` / `vacantes_linkedin.city`, con caché de 7 días (`_cache_ubicaciones.json`).
- Las dinámicas se recortan **solo en los extremos** del título y repetidamente, nunca en medio, porque `city` contiene valores que también son vocabulario de cargo.
- Las **siglas de 2 letras** de estados de EE. UU. que chocan con español (`ia`, `al`, `ma`, `ok`, `on`, `or`, `us`) se quitaron de `_UBICACIONES`: borraban “IA” de “Especialista en IA”.
- El orquestador refresca esta lista **antes** de recalcular.

## 3. Ciudades en las fuentes
- **LinkedIn**: `linkedin_service._normalizar_ciudad` unifica Bogotá (`Bogota`, `Bogotá D.C. Metropolitan Area`, `Capital District`, y localidades como Chapinero o Suba → “Bogotá”). Se aplica al guardar.
- **Google Jobs**: `_extract_city` quita el sufijo “(y N ubicaciones más)”.
- **Panel por departamento y Perfil**: agrupan ciudades por forma sin tildes y muestran la grafía más frecuente; `geografia.ciudad_visible()` descarta “Colombia” y los departamentos (no son ciudades).
- Los **departamentos** se conservan como valor de `city` cuando la vacante no declara municipio (decisión del equipo: se usan para el mapa).

## 4. Sectores: 18 grupos económicos
`traducir_sector()` + `agrupar_sector()` llevan las etiquetas de Adzuna (y variantes “Empleos en X” / “Trabajos de X”) a **uno de 18 grupos** (`GRUPOS_SECTOR_18`): Agroindustria · Minería, petróleo y gas · Industria y manufactura · Energía, agua y servicios públicos · Construcción · Comercio y retail · Transporte y logística · Turismo, hotelería y gastronomía · Medios y contenidos · Tecnología/software/telecom/datos · Servicios financieros y Fintech · Inmobiliario · Consultoría y servicios profesionales · Servicios empresariales/BPO/talento humano · Gobierno · Educación · Salud y ciencias de la vida · Industrias creativas/cultura/deporte.
- Decisiones documentadas: “Ingeniería” (una *función*, no un sector) → Industria y manufactura; “Energy, Oil & Gas” → Minería.
- Adzuna no tiene categoría agropecuaria ni de servicios públicos, así que esos dos grupos quedaban siempre en cero. `sector_de_vacante(categoria, titulo)` los refina **por título**, y solo cuando la vacante YA trae categoría y esta cae en Industria, Construcción, Minería, Consultoría u Otros: ahí un título con *water/wastewater, solar, lineman, substation…* pasa a **Energía, agua y servicios públicos**, y uno con *farm, agricultural, irrigation, dairy…* a **Agroindustria**. Un título de petróleo/gas/minería se queda en Minería, y la restricción de bases evita falsos amigos (*Farm Bureau* es seguros, *nuclear medicine* es salud).
- Es una **heurística acotada**, no un sector real de la empresa. Resultado medido en la muestra: Energía ≈ 690 vacantes; Agroindustria ≈ 24 (no alcanza para una tendencia; ver [Problemas conocidos](Dev-Problemas-conocidos)). Google Jobs y LinkedIn siguen sin sector: no se les inventa uno.
- **Todos los puntos de lectura usan `sector_de_vacante`** (series de Tendencias, Demanda actual y Perfil ocupacional) para que las tres vistas coincidan. Tras cambiar este mapa hay que **recalcular** las series (Actualizar histórico, o `recalcular_todo`) y reiniciar el backend para vaciar cachés.

## 5. Competencias
O\*NET llega en inglés y se traduce en `ONet/onet_service.py` y `traducciones.py`. Las competencias homologables a las **13 habilidades generales** del estudio “Monitoreo entorno” de Alumni Sabana se marcan en negrilla y muestran su categoría al pasar el cursor.

## Cómo verificar un cambio de normalización (sin tocar la base)
1. Lee filas reales de `vacantes_historicas` (paginando de a 1000).
2. Aplica `traducir_cargo(normalize_title(titulo))` **en memoria** antes y después.
3. Compara: cuántas etiquetas cambian, cuántas quedan en inglés, ejemplos.
4. Solo entonces recalcula con `python actualizar_local.py` o el botón de Admin.
