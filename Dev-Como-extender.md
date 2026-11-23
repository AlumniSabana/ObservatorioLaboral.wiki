# Cómo extender el sistema

Recetas para los cambios más comunes. Antes de cada una, lee la cabecera (docstring) del módulo que vas a tocar.

## Añadir un país a LinkedIn
1. En `src/backend/LinkedIn/linkedin_service.py`, agrega una línea a `PAISES_LATAM`, **sin tildes** (LinkedIn no resuelve “México” ni “Perú” con tilde):
   ```python
   PAISES_LATAM = {"co": "Colombia", "mx": "Mexico", ..., "ec": "Ecuador"}
   ```
2. Eso basta para que el país: se recolecte en la siguiente corrida, se sincronice como `ec_li` (`Tendencias/linkedin_sync.py` usa el sufijo genérico), aparezca en `FUENTES_CATALOGO` (se **deriva** de `PAISES_LATAM`) y entre al atajo **Latinoamérica** del selector (compara contra la raíz del código ISO).
3. Si el nombre en español difiere del buscado por LinkedIn, añádelo a `_NOMBRE_ES_LINKEDIN` en `tendencias_service.py` (p. ej. `"mx": "México"`).
4. Si el ISO no está en `ISO_LATAM` de `src/lib/selector-fuentes.tsx`, agrégalo.
5. Recolecta **solo ese país**: `python actualizar_local.py --fuentes linkedin --paises ec --keywords 1 --paginas 2 --pausa 5`.

## Añadir un programa académico
Cada programa debe resolverse en **cinco mapeos**; si falta uno, una sección queda vacía:

| Mapeo | Dónde |
|---|---|
| Keywords en inglés (Adzuna) | `PROGRAMAS_KEYWORDS` en `config.py` |
| Keywords en español (Google Jobs, LinkedIn) | `PROGRAMAS_KEYWORDS_CO` en `config.py` |
| Ocupación O\*NET (código SOC) | `ONet/onet_service.py` (p. ej. `"Ingeniería Industrial": "17-2112.00"`) |
| Grupo CNO para GEIH (salarios) | `Salarios/` (`load_geih_salarios.py` / datos) |
| Ocupación CNO 2025 (SENA) | `SENA/` |

Además:
- Si hay coincidencias engañosas conocidas, añade palabras prohibidas a `EXCLUSIONES_PROGRAMA` (`config.py`).
- Mide cuántas vacantes sobreviven a `coincide_con_keyword` con tus keywords **antes** de recolectar: keywords largas pierden vacantes por la comparación exacta (ver [Problemas conocidos](Dev-Problemas-conocidos)).
- Añade el programa a la lista de la página **Sobre** (`src/lib/sobre-observatorio.tsx`).

## Añadir una fuente de vacantes nueva
1. Servicio de recolección en su propia carpeta (patrón de `GoogleJobs/` o `LinkedIn/`): tabla cruda propia (migración nueva), etiquetado con `programa_relacionado` y los dos filtros de pertinencia.
2. Un `*_sync.py` en `Tendencias/` que copie a `vacantes_historicas` con su `fuente` y `pais`. **Cuidado con el código de país**: si dos fuentes comparten país, usa un sufijo distinto para no doble-contar (como `_li`).
3. Registrar el mercado en `FUENTES_CATALOGO`.
4. Incluirla en el orquestador (`Tendencias/actualizacion.py`): paso nuevo, resumen por zona, reglas de seguridad propias.
5. Documentar su naturaleza (observado/normativo/declarado) y su profundidad histórica real.

## Añadir una página
1. Crea `src/app/<ruta>/page.tsx` con `<PageLayout title="…">`.
2. Agrega el ítem a `navigationItems` en `src/lib/sidebar.tsx`.
3. Si hay datos protegidos o botones de Admin, usa `useAuth`/`<SoloAdmin>` **y** protege el endpoint en el backend.
4. Opcional: `<FloatingChat pageTitle pageContent />` con los datos visibles como contexto.

## Añadir un endpoint
1. Define la ruta en `main.py` (ponla junto a las de su dominio).
2. Si es de Admin: `dependencies=[Depends(requiere_admin)]`.
3. Devuelve `JSONResponse(status_code=…, content={"error": …})` ante errores esperados; maneja tablas ausentes con un `disponible: false`.
4. Si cambia datos que otros endpoints cachean, llama a las funciones `invalidar_*` correspondientes.
5. Léelo desde el frontend con `BACKEND_URL` (y `authHeaders()` si es protegido).

## Ampliar el diccionario de cargos
1. Revisa `GET /tendencias/cargos-descartados` (Admin) y ordena por vacantes.
2. Añade entradas a `CARGOS` en `traducciones.py` (clave = título canónico en minúsculas sin tildes; valor = etiqueta en español).
3. **Mide en memoria** el efecto con filas reales antes de recalcular (ver [Normalización](Dev-Normalizacion-de-datos)).
4. Borra las cachés `_cache_*.json`, recalcula y verifica.

## Aplicar una migración
1. Crea `src/backend/migrations/0NN_<nombre>.sql` con una cabecera que explique qué crea y qué pasa mientras no se aplique.
2. Aplícala en el *SQL Editor* de Supabase.
3. Haz que el código degrade con gracia si la tabla no existe (`tablas_disponibles()`, `columnas_extra_disponibles()`…).

## Cargar un corte nuevo del SPE
Los anexos del SPE llegan hasta sep-2023 y **no se actualizan solos**. Cuando se publique un corte nuevo: coloca los anexos en `src/backend/SPE/data/` (ver su README) y corre `python SPE/cargar_tendencias.py` (y el script de competencias correspondiente).

## Actualizar la geometría del mapa
`public/geo/colombia-departamentos.json` es estático (la división político-administrativa casi no cambia). Su procedimiento de generación está en `public/geo/README.md`. La llave de unión con el backend es el **código DANE**, nunca el nombre.

## Verificación antes de entregar
- `npx tsc --noEmit` limpio (ignora lo que salga de `.next/`).
- `python -c "import main"` desde `src/backend`.
- Para datos: script en memoria con filas reales, antes/después, con ejemplos.
- Para UI: abre la página con y **sin** sesión de Admin y revisa la consola.
- Corre las pruebas automáticas (`python -m pytest` en `src/backend`, `npm test` en la raíz; ver [Pruebas automáticas](Dev-Pruebas-automaticas)). Si añades lógica no trivial, añade su prueba; si añades una ruta que modifica datos, agrégala a `RUTAS_ADMIN` en `tests/test_auth.py`.
