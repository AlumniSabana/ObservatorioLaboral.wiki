# Informes e insights

Permite convertir un PDF de un tercero (p. ej. un *Job Skills Report*) en una **fuente de skills declarada** del Observatorio y generar análisis con IA. Código: `src/backend/Informes/` y `src/app/informes/`.

## Ciclo de vida de un informe

```mermaid
stateDiagram-v2
    [*] --> borrador: Admin sube PDF y guarda
    borrador --> validado: Admin valida
    borrador --> [*]: Admin elimina
    validado --> retirado: Admin retira
    retirado --> borrador: Admin vuelve a subir el mismo PDF (reactivación)
```

| Estado | Visible para el Usuario | Entra como fuente | Notas |
|---|---|---|---|
| `borrador` | No | No | Recién subido, sin revisar |
| `validado` | **Sí** (catálogo) | Sí (selector de fuentes, comparativa, insights) | Revisado por un humano |
| `retirado` | No | No | Se conserva la fila y su hash |

El paso humano de validación es intencional: un informe mal leído contaminaría el dashboard.

## Extracción (`informe_extractor.py`, `pdf_texto.py`)
1. `POST /informes/extraer` lee el PDF (con `pypdf`, o Document AI si hay credenciales, para escaneos), detecta metadatos (título, editor, año) y extrae skills con el **diccionario de skills** (`Tendencias/diccionario_skills.json`).
2. **Cada cifra se verifica contra el texto del propio documento**: cada skill trae una cita literal localizable y su página. Nada se guarda aún: devuelve un *borrador*.
3. `POST /informes` guarda en `informes` + `informes_observaciones` (queda en `borrador`).
4. No se guarda el PDF, solo hash, metadatos y skills con su cita.

### Deduplicación y reactivación
`hash_pdf` es único. `existe_hash()` solo considera informes **activos** (`borrador`/`validado`): un PDF cuyo informe está **retirado** puede volver a subirse; el backend responde con `reactiva` y al guardar se **reutiliza el mismo id** (se borran sus observaciones viejas, vuelve a `borrador`). Así no se rompen los `informe_ids` de insights ya generados.

## Insights con IA (`insights_service.py`, `insights_conjuntos.py`, `insights_repo.py`)
- **Insight individual**: `POST /informes/insights` con 1+ informes validados. Gemini recibe las **skills ya extraídas y verificadas** (no relee el PDF) y devuelve un análisis narrativo.
- **Insights conjuntos**: 
  - `POST /informes/insights-conjuntos/candidatos` es **híbrido**: en Python se calcula el solapamiento (Jaccard) de skills entre cada par de informes validados y ese resumen —nunca el PDF— se pasa a Gemini en modo JSON para agrupar y redactar el motivo. Si Gemini falla, hay **respaldo heurístico** (pares con Jaccard ≥ 0,15) y la respuesta lo indica (`metodo: "heuristico"`).
  - `POST /informes/insights-conjuntos` genera el análisis comparativo del grupo.
- Los insights se **persisten** en `insights_generados` (migración 012) con `tipo` individual o conjunto. Sin la tabla, el endpoint devuelve el texto con `persistido:false` y la interfaz avisa.
- `llamar_gemini(system, user, max_tokens, json_mode)` está centralizado y **reintenta** ante 503 (2 intentos, 4 s / 8 s).
- Cada llamada cuesta dinero: no las pongas en bucles ni en cargas de página.

## Similitud (sin IA)
`GET /informes/{id}/similares` compara el informe con los **validados** (nunca con borradores) por Jaccard sobre términos canónicos y devuelve el top 5 con `afinidad`, `n_compartidas` y las skills compartidas. Es barato y se consulta cada vez.

## Vistas del frontend
| Vista | Archivo | Qué muestra |
|---|---|---|
| **Admin** | `vista-admin.tsx` | Subir/revisar (`subir-informe.tsx`), catálogo con validar/retirar/eliminar, “Informe de insights”, “Insights Conjuntos” (`insights-conjuntos.tsx`), comparativa entre informes |
| **Usuario** | `vista-usuario.tsx` | **Solo lectura**: catálogo de informes validados → detalle (análisis, insights del Admin) → informes relacionados navegables → botón “Ver insights en conjunto” (bajo demanda: `GET /informes/insights-generados?informe_id=X&tipo=conjunto`) |

El Usuario **no puede subir nada**: `/informes/extraer` y `POST /informes` exigen sesión de Admin en el backend.

## Cómo añadir una skill detectable
Edita `Tendencias/diccionario_skills.json`. Las skills se clasifican en *Habilidades técnicas* vs *Power skills* con `Informes/power_skills.py` (no con la categoría O\*NET, que clasifica mal los informes de tendencias tecnológicas).
