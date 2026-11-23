# Autenticación y permisos

Hay **dos roles** y un solo Administrador.

| Rol | Cómo se obtiene | Puede |
|---|---|---|
| **Usuario** | No requiere cuenta: es cualquier visitante sin sesión | Ver todos los análisis, el catálogo de informes validados, usar los chats |
| **Administrador** | Iniciando sesión en `/login` con `ADMIN_EMAIL` / `ADMIN_PASSWORD` del `.env` | Todo lo anterior + actualizar datos, subir/curar informes, generar insights, ver el dashboard de uso |

## Cómo funciona el token (`src/backend/auth.py`)
- No hay tabla de sesiones ni librerías externas (ni JWT ni OAuth): un único Admin con credenciales en `.env` no lo justifica.
- `POST /auth/login {email, password}` compara con `hmac.compare_digest` (tiempo constante) y devuelve `{token, rol: "admin", expira_en}`.
- El token es `<payload_b64url>.<firma_b64url>`; el payload es JSON `{rol, email, iat, exp}` y la firma es **HMAC-SHA256** con `AUTH_SECRET`. La expiración va *dentro* del payload firmado, así que no se puede estirar. Vigencia: **12 horas**.
- El servidor no guarda nada: “cerrar sesión” es que el navegador olvide el token.
- `GET /auth/yo` responde `{rol}` y **nunca** da 401 (es una consulta, no un acceso).

## Proteger un endpoint
```python
from auth import requiere_admin

@app.post("/algo", dependencies=[Depends(requiere_admin)])
```
Respuestas: **401** sin token / inválido / expirado (con cabecera `WWW-Authenticate: Bearer`), **403** si el rol no alcanza.

### Endpoints que exigen Admin
- Recolección y datos: `POST /scrape`, `POST /scrape/linkedin`, `POST /tendencias/recolectar`, `POST /tendencias/sincronizar-google`, `POST /tendencias/sincronizar-linkedin`
- Estado operativo: `GET /tendencias/fuentes/estado`, `GET /tendencias/serpapi/estado`, `GET /tendencias/actualizacion/estado`, `GET /tendencias/cargos-descartados`
- Informes: `POST /informes/extraer`, `POST /informes`, `POST /informes/{id}/validar`, `POST /informes/{id}/retirar`, `DELETE /informes/{id}`, `POST /informes/insights`, `POST /informes/insights-conjuntos`, `POST /informes/insights-conjuntos/candidatos`
- Empresas: `GET /asistente/preguntas/resumen`

Todo lo demás es de lectura pública. Por eso lo exclusivo del Admin es **operar y curar**, no “ver cifras”.

## En el frontend (`src/lib/auth.tsx`)
```tsx
const { rol, esAdmin, token, cargando, login, logout } = useAuth();

<SoloAdmin fallback={...}>…solo Admin…</SoloAdmin>

fetch(url, { headers: authHeaders() })   // añade Authorization: Bearer …
```
- El token vive en `localStorage` bajo `observatorio_token`.
- Al cargar, **una sola** petición a `/auth/yo` valida el token (compartida por todos los `useAuth()` de la página). Si el backend responde “usuario”, se borra el token.
- Si el backend **no responde** (red/5xx) se conserva el token: no se castiga al Admin por un backend lento.
- Un temporizador borra el token al vencer.
- **Ocultar un botón no es seguridad:** la validación real está en el backend. Cuando un `fetch` protegido devuelve 401 hay que llamar a `logout()` y mostrar “La sesión de Administrador expiró” (ver `errorDeRespuesta` en `src/app/informes/comun.ts`).

## Riesgos conocidos
- No hay límite de intentos en `/auth/login` (fuerza bruta lenta).
- CORS abierto (`*`) con `allow_credentials`: hoy no es explotable porque se usa `Authorization` y no cookies, pero conviene fijar orígenes en producción.
- Si `AUTH_SECRET` no está definido, se genera uno por proceso y se imprime una advertencia: las sesiones caducan al reiniciar.
