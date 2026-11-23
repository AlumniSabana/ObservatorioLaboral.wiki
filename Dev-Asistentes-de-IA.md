# Asistentes de IA

Hay tres usos de IA, independientes entre sí.

| | Chat flotante | Chat de Empresas | Insights de Informes |
|---|---|---|---|
| Dónde | Burbuja “Preguntar a Claude” en las páginas de análisis | `/asistente` (solo Usuario; el Admin ve el dashboard) | Admin → Informes |
| Modelo | Claude (`claude-sonnet-4-5`) | Gemini (`gemini-3.6-flash`) | Gemini |
| Corre en | `src/app/api/chat/route.ts` (servidor de Next) | Igual, con `modo='empresas'` | Backend Python (`Informes/insights_service.py`) |
| Contexto | **Solo** los datos visibles en la página (`pageTitle` + `pageContent`); no inventa cifras | `GET /asistente/contexto`: hechos reales del Observatorio (empresas, sectores, cargos, salarios). Puede ir más allá, **declarándolo** | Skills ya extraídas de los informes validados |
| Clave | `CLAUDE_API_KEY` / `ANTHROPIC_API_KEY` (frontend) | `GEMINI_API_KEY` (frontend) | `GEMINI_API_KEY` (backend) |

> Hay **dos** `GEMINI_API_KEY` distintas en dos entornos (`.env.local` del frontend y `src/backend/.env`). Si una pertenece a un proyecto de GCP sin acceso a `generateContent`, responde `403 PERMISSION_DENIED`.

Un cuarto componente, el **lector de documentos** (`Documentos/document_service.py`, rutas `/documento/*`), deja subir un PDF ad-hoc para que Claude lo lea con la Files API; no persiste nada.

## `/api/chat` (`src/app/api/chat/route.ts`)
- Recibe `{message, pageTitle, pageContent, modo, history, sessionId}`.
- Arma un *system prompt* que obliga al modelo a responder con base en el contexto (o, en Empresas, a avisar cuando sale de él).
- Responde **texto plano por streaming** (efecto máquina de escribir). El contrato de salida es el mismo para ambos modelos, así el frontend no cambia.
- **Tráiler de uso**: al final del stream añade `\u0000uso:{json}` con tokens y costo estimado. `separarUso()` en `src/lib/chat-sesion.ts` lo separa del texto visible.
- Después registra la pregunta en `POST /asistente/preguntas` (timeout 3 s; **nunca rompe el chat** si falla).

## Costo estimado
- Gemini devuelve `usageMetadata` (`promptTokenCount`, `candidatesTokenCount`, `thoughtsTokenCount`); Claude devuelve `usage`.
- El costo se calcula con precios por variable de entorno (ver [Entorno local y despliegue](Dev-Entorno-local-y-despliegue)). **Es una estimación, no la factura.**
- Los precios por defecto de Gemini 3.6 Flash (0,75 / 3,75 USD por millón de tokens) rigen hasta 2026-12-31; **desde 2027-01-01 pasan a 1,50 / 7,50**.

## Registro de preguntas (`Asistente/preguntas_service.py`)
- Categoría derivada de la página de origen: `perfil_ocupacional`, `analisis_salarial`, `cursos`, `competencias`, `empresas`, `otras`.
- No se guarda IP ni correo; la sesión es un id aleatorio por pestaña (`sessionStorage`).
- Requiere la migración 011; sin ella `guardada:false` y el dashboard dice “pendiente de aplicar migración 011”.
- **Privacidad**: el texto libre puede contener datos personales (Ley 1581). Defina retención.

## Añadir el chat flotante a una página nueva
Pasa a `<FloatingChat pageTitle pageContent />` el título de la sección y un texto con **los datos reales visibles** en esa página: ese es todo el contexto del modelo.
