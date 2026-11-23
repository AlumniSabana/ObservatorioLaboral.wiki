# Arquitectura general

El Observatorio son **dos aplicaciones independientes** que se despliegan por separado y hablan por HTTP, más una base de datos y varios servicios externos.

```mermaid
flowchart LR
    U[Navegador] -->|páginas| F[Frontend<br/>Next.js · Vercel]
    F -->|fetch /tendencias, /informes…| B[Backend<br/>FastAPI · Render]
    F -->|/api/chat · streaming| C[(Claude / Gemini)]
    B --> S[(Supabase<br/>Postgres)]
    B --> A[Adzuna]
    B --> G[SerpApi<br/>Google Jobs]
    B --> L[LinkedIn<br/>ofertas públicas]
    B --> O[O*NET]
    B --> M[Gemini<br/>insights de informes]
```

| Parte | Tecnología | Dónde vive | Qué hace |
|---|---|---|---|
| **Frontend** | Next.js (App Router) + React + TypeScript + Tailwind + Recharts + jsPDF | `src/app`, `src/lib` · se despliega en **Vercel** | Páginas, gráficos, login, PDF del perfil y del informe general, chats de IA |
| **Backend** | FastAPI (Python) | `src/backend` · se despliega en **Render** (`render.yaml`) | Recolecta vacantes, calcula tendencias/competencias/salarios, sirve todo en JSON, protege las acciones de Admin |
| **Base de datos** | Supabase (Postgres) | Servicio externo | Guarda vacantes crudas, la muestra histórica, las series ya calculadas, informes e insights |

## Principios de diseño que conviene conocer

1. **Cada fuente es independiente.** Si falta una credencial, esa fuente se omite y el resto sigue funcionando.
2. **Se separa lo observado de lo normativo y lo declarado.** Vacantes reales (*observado*), O\*NET/CUOC (*normativo*), informes de terceros (*declarado*). Nunca se promedian entre sí. Ver [Fuentes de datos](Dev-Fuentes-de-datos).
3. **Lo caro se precalcula.** Las series de tendencia se calculan al “Actualizar histórico” y se guardan en `tendencias_observaciones`; la API solo las lee.
4. **No se inventa señal.** Si hay pocos datos, se muestra “muestra insuficiente” o “sin datos” en vez de un número engañoso (umbrales en [Motor de tendencias](Dev-Motor-de-tendencias)).
5. **Los permisos se validan en el backend**, no solo ocultando botones. Ver [Autenticación y permisos](Dev-Autenticacion-y-permisos).
6. **Cada módulo explica el porqué en su cabecera.** Antes de tocar `Tendencias/`, `config.py` o `traducciones.py`, lee su docstring: hay decisiones medidas con datos reales que no son obvias.

## Mapa de carpetas

```
.
├── src/
│   ├── app/                   # Páginas (una carpeta = una ruta)
│   │   ├── page.tsx           #   /  Tendencias (portada)
│   │   ├── skills-demandadas/ #   Competencias
│   │   ├── cursos/            #   Cursos y formación
│   │   ├── salaries/          #   Análisis salarial
│   │   ├── perfil-ocupacional/
│   │   ├── asistente/         #   Empresas (chat para usuarios · dashboard para Admin)
│   │   ├── informes/          #   Informes (vista Admin / vista Usuario)
│   │   ├── sobre/             #   Sobre el observatorio
│   │   ├── login/             #   Acceso del Administrador
│   │   ├── api/chat/route.ts  #   Proxy de streaming a Claude/Gemini (corre en el servidor de Next)
│   │   └── conditions/, demand/   # Legado estático, fuera del menú
│   ├── lib/                   # Componentes y utilidades compartidas (sidebar, auth, mapa, PDF…)
│   └── backend/               # API Python (NO la compila Next.js)
├── public/                    # Logo TalentHub, GeoJSON de departamentos, fondos
├── docs/                      # Informes de QA y de entregas
├── render.yaml                # Blueprint del backend en Render
└── next.config.ts             # Next.js nativo (ya no es exportación estática)
```

Siguiente: [Entorno local y despliegue](Dev-Entorno-local-y-despliegue).
