# Frontend

Next.js (App Router) + React + TypeScript + Tailwind v4 + Recharts + jsPDF + lucide-react. Todas las páginas son componentes cliente (`'use client'`) que piden datos al backend con `fetch`.

## Páginas (`src/app`)

| Ruta | Archivo | Rol | Notas |
|---|---|---|---|
| `/` | `page.tsx` | Todos (extra para Admin) | Tendencias. Filtros, KPIs, demanda actual, evolución, detalle, serie SPE. Con fuentes 100 % colombianas ofrece la vista **Por departamento**. Admin: panel de actualización + informe general |
| `/skills-demandadas` | `skills-demandadas/page.tsx` | Todos | Competencias y tecnologías por demanda |
| `/cursos` | `cursos/page.tsx` | Todos | Buscador que abre Coursera, LinkedIn Learning, Google Skills, IBM Training |
| `/salaries` | `salaries/page.tsx` | Todos | Análisis salarial por programa |
| `/perfil-ocupacional` | `perfil-ocupacional/page.tsx` | Todos | Perfil por programa + PDF |
| `/asistente` | `asistente/page.tsx` | Usuario: chat · Admin: dashboard | Empresas. Conmuta por rol |
| `/informes` | `informes/page.tsx` | Conmutador por rol | `vista-admin.tsx` o `vista-usuario.tsx` |
| `/sobre` | `sobre/page.tsx` | Todos | Texto institucional (`lib/sobre-observatorio.tsx`) |
| `/login` | `login/page.tsx` | Todos | Acceso del Admin |
| `/api/chat` | `api/chat/route.ts` | Servidor | Proxy de streaming a Claude o Gemini |
| `/conditions`, `/demand` | — | — | Legado estático; no están en el menú |

## Componentes compartidos (`src/lib`)

| Archivo | Qué es |
|---|---|
| `sidebar.tsx` | `<Sidebar>` (menú fijo, bloque de sesión) y `<PageLayout title>`: marco estándar de toda página. **Una página nueva = `<PageLayout title="…">…</PageLayout>` + un ítem en `navigationItems`** |
| `auth.tsx` | `useAuth`, `<SoloAdmin>`, `authHeaders()` — ver [Autenticación y permisos](Dev-Autenticacion-y-permisos) |
| `selector-fuentes.tsx` | Desplegable de fuentes con checkboxes agrupado por naturaleza, con atajos **Colombia / Latinoamérica / Todas** |
| `mapa-colombia.tsx` | Mapa SVG de departamentos coloreado por volumen (lee `public/geo/colombia-departamentos.json`); llave = código DANE |
| `seccion-departamentos.tsx` | Mapa + panel de detalle del departamento elegido |
| `panel-actualizacion.tsx` | Admin: fuentes consultadas, semáforo SerpApi, botón “Actualizar histórico” y resumen |
| `informe-general.tsx` | Admin: genera el PDF consolidado de tendencias y competencias (jsPDF) |
| `perfil-pdf.ts` | Genera el PDF del Perfil ocupacional; exporta la paleta y helpers que reutiliza el informe general |
| `dashboard-preguntas.tsx` | Admin: uso del asistente de todos los usuarios |
| `floating-chat.tsx` | Burbuja de chat (Claude) presente en las páginas de análisis |
| `chat-sesion.ts` | Id de sesión anónimo y lectura del tráiler de uso de `/api/chat` |
| `markdown.tsx` | Render de Markdown (parser propio, sin `remark-gfm`) |
| `spinner.tsx`, `sobre-observatorio.tsx` | UI menor |

## Carpeta `app/informes`
`page.tsx` solo conmuta por rol. Lo demás vive junto: `vista-admin.tsx`, `vista-usuario.tsx`, `subir-informe.tsx`, `graficas-informe.tsx`, `insights-conjuntos.tsx` y `comun.ts` (tipos, `BACKEND_URL`, `errorDeRespuesta`). Detalle en [Informes e insights](Dev-Informes-e-insights).

## Diseño
- **Paleta Sabana** como variables CSS en `globals.css` (`--sabana-dark-navy`, `--sabana-navy`, `--sabana-light-blue`, `--sabana-sky-blue`, `--sabana-cream`…). Úsalas con `style={{ color: 'var(--sabana-dark-navy)' }}`: cambiar un color ahí lo cambia en toda la app.
- **Colores de tendencia** (`--trend-up/flat/down`: teal / gris / naranja) y **paleta categórica** (`--cat-1…6`) validadas para daltonismo (no se usa verde-rojo).
- **Fondo de página** `--page-bg` (`#EEF2F8`) y tarjetas blancas; la barra lateral mantiene el azul institucional.
- **Tipografía**: *Libre Franklin* (cuerpo, `--font-body`) y *Playfair Display* (títulos h1/h2, `--font-heading`), cargadas con `next/font` en `layout.tsx`.
- **Logo**: `public/logo-talenthub.jpeg` (JPEG con fondo blanco, por eso va en una ficha blanca sobre la barra azul).
- **Modo oscuro**: la plantilla de Next aún reacciona a `prefers-color-scheme`; las tarjetas usan `dark:` de Tailwind y el resultado no está pulido. Es una decisión de producto pendiente (ver [Problemas conocidos](Dev-Problemas-conocidos)).

## Patrones a respetar
- **URL del backend**: `const BACKEND_URL = process.env.NEXT_PUBLIC_BACKEND_URL || 'http://localhost:8000'`.
- **Estado de carga**: `null` = cargando, `[]` = vacío de verdad, y un estado de error aparte. Evita que un fallo de carga parezca “sin datos”.
- **Rutas protegidas**: añade `authHeaders()` al `fetch` y trata el 401 con `logout()`.
- **No tocar el DOM del layout** salvo por `PageLayout`: el título y el espaciado salen de ahí.
- **Gráficas Recharts**: el dato de un `dot` personalizado llega en `props.payload.payload`; las etiquetas largas del eje Y se parten en dos líneas (parece texto pegado, pero los datos están bien).
- **Verificación**: `npx tsc --noEmit` debe quedar limpio (ignora lo que salga de `.next/`).

## Generación de PDF
Los PDFs (`perfil-pdf.ts`, `informe-general.tsx`) se dibujan **programáticamente con jsPDF** en el navegador, no se rasteriza el DOM: salen nítidos, livianos y no se envían a ningún servidor.
