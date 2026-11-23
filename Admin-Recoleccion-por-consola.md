# Recolección de datos por consola

Además del botón **Actualizar histórico**, la recolección se puede correr **desde la consola local** con `actualizar_local.py`. Es la opción recomendada para corridas largas (20+ minutos): no depende de que la pestaña siga abierta ni del *timeout* de una petición HTTP, y deja un resumen claro por fuente.

Ejecuta el **mismo orquestador** que el botón (`Tendencias/actualizacion.py`) y respeta las mismas reglas de seguridad (cupo de SerpApi, 429 de LinkedIn, `LINKEDIN_HABILITADO`). **Escribe en la base de datos real de Supabase.**

## Antes de empezar
1. Ten el entorno del backend listo (`pip install -r requirements.txt`) y el archivo `src/backend/.env` con las credenciales (ver [Entorno local](Dev-Entorno-local-y-despliegue)).
2. **Revisa el semáforo de SerpApi** (panel de Administrador en Tendencias o `GET /tendencias/serpapi/estado`). Una corrida completa gasta ~240 búsquedas de Google Jobs.
3. Si vas a recolectar LinkedIn, confirma que `LINKEDIN_HABILITADO=true`.

## Comandos

Desde la carpeta del backend:

```bash
cd src/backend
```

**Todo (todas las fuentes y zonas + recálculo):**
```bash
python actualizar_local.py
```

**Solo algunas fuentes:**
```bash
python actualizar_local.py --fuentes linkedin
python actualizar_local.py --fuentes adzuna google_jobs
```

**LinkedIn con huella mínima, solo algunos países:**
```bash
python actualizar_local.py --fuentes linkedin --paises pe mx --keywords 1 --paginas 2 --pausa 5
```

### Opciones

| Opción | Por defecto | Qué hace |
|---|---|---|
| `--fuentes` | todas | Limita la corrida a `adzuna`, `google_jobs` y/o `linkedin` |
| `--meses` | 24 | Meses hacia atrás del *backfill* de Adzuna |
| `--presupuesto` | 250 | Llamadas de Adzuna **por mercado** |
| `--keywords` | 1 | Keywords por programa (LinkedIn y Adzuna). Más keywords = más cobertura y más peticiones |
| `--paises` | todos | Solo LinkedIn: códigos `co mx ar cl pe`. Los demás salen como *omitida* en el resumen |
| `--paginas` | `LINKEDIN_MAX_PAGINAS` (3) | Solo LinkedIn: páginas por keyword |
| `--pausa` | `LINKEDIN_PAUSA_SEG` (3) | Solo LinkedIn: segundos entre peticiones |

## Qué verás
Al final imprime un resumen:

```
=== RESUMEN ===
status: parcial · duración: 1112.5 s
  Adzuna — Canadá              ok           filas=12 llamadas=24 30.8s
  Google Jobs — Colombia       ok           filas=4944 llamadas=240 626.2s
  LinkedIn — México            parcial      filas=76 ... LinkedIn respondió 429 (throttling): corrida detenida por diseño.
  LinkedIn — Argentina         omitida      No se alcanzó: la corrida se detuvo antes por throttling.
recálculo: {"observaciones": 19293, "mercados": [...]}
```

Estados posibles: `ok`, `sin_cambios`, `parcial`, `omitida`, `desactivada`, `error`. El código de salida es 0 salvo `status: error`.

## LinkedIn: cómo no toparse con el 429
LinkedIn limita las peticiones seguidas. El script **se detiene a propósito** ante un 429 (nunca reintenta, rota IP ni usa proxies) para mantener una huella mínima y cumplir lo aprobado por la Universidad. En la práctica:

- Una corrida de los 5 países seguidos suele cortarse hacia el segundo o tercer país. Eso es normal.
- Corre los países **por tandas** y con huella reducida (`--keywords 1 --paginas 2 --pausa 5`), espaciadas por **varias horas**.
- Empieza por los países pendientes (la tabla “Fuentes consultadas” muestra la última búsqueda de cada uno).
- Solo ofertas públicas de empresas; nunca perfiles ni datos de personas.

## Después de la corrida
- El recálculo ya está hecho: refresca la página de Tendencias (y, si el backend estaba corriendo, los cachés de demanda y geografía se invalidan al recalcular desde el mismo proceso del servidor; si corriste el script en otro proceso, el servidor tomará los datos nuevos al expirar su caché —unos minutos— o al reiniciarlo).
- Confirma en **Fuentes consultadas** que las fechas de última búsqueda se movieron.
- Guarda el resumen si quieres llevar un registro de qué se recolectó y cuándo.

## Problemas frecuentes
| Problema | Causa | Solución |
|---|---|---|
| `Ya hay una actualización en curso` | Hay otra corrida en el mismo proceso | Espera a que termine |
| Google Jobs `omitida` | Semáforo en rojo (cupo agotado) | Espera al día 19 del mes |
| LinkedIn `desactivada` | `LINKEDIN_HABILITADO` no es `true` | Solo actívalo con aprobación institucional |
| Error de credenciales de Supabase | `.env` ausente o incompleto | Revisa `SUPABASE_URL` y `SUPABASE_SERVICE_KEY` |
| En Windows, `python` abre la Microsoft Store | Alias de la tienda | Usa la ruta completa a `python.exe` o desactiva el alias |
