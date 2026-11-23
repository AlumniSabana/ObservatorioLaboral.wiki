# Pruebas automáticas

El proyecto tiene pruebas para el backend (pytest) y el frontend (Vitest), y un flujo de GitHub Actions que las corre en cada *push* y *pull request*. **Ninguna toca la base de datos real ni la red.**

## Cómo correrlas

```bash
# Backend
cd src/backend
pip install -r requirements-dev.txt
python -m pytest

# Frontend (desde la raíz)
npm test            # Vitest, una pasada
npm run test:watch  # modo vigilancia mientras desarrollas
npx tsc --noEmit    # tipos
npm run lint
```

En Windows, si la consola no es UTF-8, define `PYTHONUTF8=1` antes de `pytest`.

## Qué cubren

### Backend — `src/backend/tests/` (45 pruebas)

| Archivo | Qué comprueba |
|---|---|
| `test_sectores.py` | Que los 18 grupos sean 18 y distintos; que **toda** categoría de Adzuna caiga en un grupo válido; el refinamiento por título (`sector_de_vacante`): agua/energía y agro suben a su grupo, petróleo y gas sigue siendo minería, y los falsos amigos (*nuclear medicine*, *Farm Bureau*) no se contaminan |
| `test_auth.py` | Token válido, manipulado y caducado; **401 en cada ruta de Administrador** (`/scrape`, `/informes`, `/tendencias/recolectar`…); login con credenciales buenas y malas; `/auth/yo` |
| `test_actualizacion.py` | El orquestador de “Actualizar histórico” con **todas** sus dependencias simuladas: recalcula al final y limpia cachés, un fallo de una fuente no detiene a las demás, un recálculo fallido marca error, solo una corrida a la vez y fuente desconocida se rechaza liberando el cerrojo |
| `test_normalizacion.py` | `detectar_seniority`, `detectar_escolaridad` y `normalize_title` |

`conftest.py` fija variables de entorno **ficticias** (`SUPABASE_*`, `AUTH_SECRET`, `ADMIN_*`) antes de importar la app: el cliente de Supabase se construye pero nunca llega a hacer una petición. Por eso las pruebas pasan igual con o sin tu `.env`.

### Frontend — `src/lib/__tests__/` (13 pruebas)

| Archivo | Qué comprueba |
|---|---|
| `auth.test.tsx` | `authHeaders` (con y sin token); `SoloAdmin` muestra el *fallback* a un usuario; un token guardado que el servidor no reconoce como Administrador se descarta |
| `chat-sesion.test.ts` | Separación del texto y el “tráiler de uso” del chat (incluido el JSON partido), formato de USD/tokens e id de sesión estable |
| `perfil-pdf.test.ts` | Utilidades del PDF (`rgb`, `cortar`, `fechaHoy`) |

La configuración está en `vitest.config.mts` (entorno `jsdom`, alias `@` → `src`).

## Qué NO cubren (a propósito)
- Las **páginas completas** y las gráficas: se verifican a mano abriendo la app con y sin sesión de Administrador, en modo claro y oscuro.
- Las integraciones externas (Adzuna, SerpApi, LinkedIn, Gemini, Claude, Supabase): requieren credenciales y cuota; se prueban con corridas controladas.
- La calidad de los datos recolectados: la revisan los informes de QA (`docs/qa/`).

## CI
`.github/workflows/tests.yml` tiene dos trabajos en paralelo:
- **backend**: Python 3.12, `pip install -r requirements-dev.txt`, `python -m pytest`.
- **frontend**: Node 22, `npm ci`, `npx tsc --noEmit`, `npm run lint`, `npm test`.

No usa secretos. Si una prueba nueva necesita una variable de entorno, ponle un valor ficticio en `conftest.py` en vez de un secreto del repositorio.

## Añadir una prueba
- **Función pura de Python**: crea `tests/test_<tema>.py`, importa el módulo (`conftest.py` ya deja `src/backend` en el *path*) y usa `@pytest.mark.parametrize` para los casos.
- **Algo que llama a un servicio externo**: guíate por `test_actualizacion.py` y sustituye la dependencia con `monkeypatch.setitem(act.DEPENDENCIAS, ...)`.
- **Ruta protegida nueva**: añádela a `RUTAS_ADMIN` en `test_auth.py`; si olvidas el `Depends(requiere_admin)`, esa prueba falla.
- **Utilidad o componente pequeño del frontend**: `src/lib/__tests__/<nombre>.test.ts(x)`; simula `fetch` con `vi.stubGlobal`.
