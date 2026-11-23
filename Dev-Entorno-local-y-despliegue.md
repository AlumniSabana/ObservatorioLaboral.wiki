# Entorno local y despliegue

## Requisitos
- Node.js 20+ y npm
- Python 3.13 (con el que se desarrolló; `runtime.txt` fija la versión en Render)
- Un proyecto de Supabase con las migraciones aplicadas (ver [Base de datos](Dev-Base-de-datos))
- Credenciales de las fuentes que se quieran usar (tabla abajo)

## Puesta en marcha

### Backend
```bash
cd src/backend
pip install -r requirements.txt
cp .env.example .env        # y rellena los valores
uvicorn main:app --reload --port 8000
```
- API en `http://localhost:8000`; documentación interactiva (Swagger) en `http://localhost:8000/docs`.
- `--reload` vigila los `.py` pero **no el `.env`**: tras cambiar una variable, reinicia el proceso.
- Con `--reload`, cada recarga reinicia el proceso; si `AUTH_SECRET` no está en el `.env`, **las sesiones de Admin caducan en cada recarga**.

### Frontend
```bash
npm install
npm run dev                 # http://localhost:3000
```
Crea `.env.local` en la raíz (no se versiona):

| Variable | Para qué |
|---|---|
| `NEXT_PUBLIC_BACKEND_URL` | URL del backend (por defecto `http://localhost:8000`) |
| `BACKEND_URL` | URL del backend **vista desde el servidor de Next** (para registrar preguntas del chat); si falta usa la anterior |
| `CLAUDE_API_KEY` (o `ANTHROPIC_API_KEY`) | Chat flotante (Claude) |
| `GEMINI_API_KEY` | Chat de Empresas (Gemini) |
| `GEMINI_USD_POR_1M_ENTRADA` / `_SALIDA` | Precios para el costo **estimado** por pregunta (def. 0.75 / 3.75) |
| `CLAUDE_USD_POR_1M_ENTRADA` / `_SALIDA` | Ídem para Claude (def. 3 / 15) |

## Variables del backend (`src/backend/.env`)
La plantilla completa y comentada es `src/backend/.env.example`.

| Variable | Obligatoria | Descripción |
|---|---|---|
| `SUPABASE_URL`, `SUPABASE_SERVICE_KEY` | Sí | Proyecto de Supabase |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Para el login | Credenciales del único Administrador. **Cámbialas antes de producción.** |
| `AUTH_SECRET` | Recomendada | Clave con la que se firman las sesiones. Genérala larga y aleatoria: `python -c "import secrets; print(secrets.token_urlsafe(48))"` |
| `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` | Adzuna | developer.adzuna.com |
| `SERPAPI_KEY` | Google Jobs | serpapi.com |
| `SERPAPI_MAX_BUSQUEDAS` | No | Búsquedas por corrida (def. 240) |
| `SERPAPI_BUSQUEDAS_MES` | No | Cupo mensual para *estimar* el semáforo si la API de cuenta falla (def. 250) |
| `LINKEDIN_HABILITADO` | No | `true` activa la recolección de LinkedIn (requiere aprobación institucional) |
| `LINKEDIN_MAX_PAGINAS`, `LINKEDIN_PAUSA_SEG` | No | Páginas por keyword (def. 3) y pausa entre peticiones (def. 3 s) |
| `ANTHROPIC_API_KEY` | Documentos | Lector de PDF ad-hoc |
| `GEMINI_API_KEY` | Informes | Insights de informes e insights conjuntos |
| `ONET_API_KEY` | Competencias | O\*NET (gratis); sin ella las listas O\*NET quedan vacías |
| `GCP_PROJECT_ID`, `GCP_LOCATION`, `DOCAI_PROCESSOR`, `GOOGLE_APPLICATION_CREDENTIALS` | No | Document AI para PDFs escaneados; sin esto se usa `pypdf` |

> Nunca subas `.env` ni `.env.local`: están en `.gitignore`. Solo `src/backend/.env.example` es público.

## Despliegue

| Componente | Plataforma | Cómo |
|---|---|---|
| Frontend | **Vercel** | Detecta Next.js solo. Define `NEXT_PUBLIC_BACKEND_URL`, `BACKEND_URL`, `GEMINI_API_KEY`, `CLAUDE_API_KEY` y los precios. Las rutas `/api/*` corren como funciones del servidor, por eso el chat funciona. |
| Backend | **Render** | `render.yaml` es un *Blueprint*: “New + → Blueprint” y conectar el repo. Comando: `uvicorn main:app --host 0.0.0.0 --port $PORT`; *health check* en `/health`. Los secretos (`sync: false`) se piden en el panel. |

Notas:
- `.github/workflows/nextjs.yml` es **legado** del despliegue anterior a GitHub Pages (exportación estática). Hoy el sitio vive en Vercel; el workflow puede eliminarse.
- El plan gratuito de Render “duerme” el servicio: la primera petición tras un rato inactivo tarda, y por eso algunas pantallas muestran *spinners* largos en frío.
- En Render no hay `--reload`: **fija `AUTH_SECRET`** o cada reinicio cerrará las sesiones de Admin.

## Verificación rápida tras desplegar
1. `GET /health` → `{"status":"ok"}`.
2. Abre el sitio, entra a Tendencias y comprueba que cargan KPIs y gráficos.
3. Inicia sesión como Admin y revisa que el panel “Fuentes consultadas” muestre las 11 zonas.
4. Pregunta algo en el chat flotante (confirma que `/api/chat` corre y que las claves están).
