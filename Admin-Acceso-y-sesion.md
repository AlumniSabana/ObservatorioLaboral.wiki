# Acceso y sesión del Administrador

El Administrador es quien **mantiene el Observatorio**: actualiza los datos, sube y cura informes, genera insights y supervisa el uso del asistente. Hay **un único Administrador**; sus credenciales viven en la configuración del servidor (nunca en el código).

## Iniciar sesión

1. En la esquina inferior izquierda del menú, pulsa **Iniciar sesión**.
2. Escribe el **correo** y la **contraseña** de administración y pulsa **Iniciar sesión**.

![Pantalla de inicio de sesión](images/login-01.png)

Si las credenciales no coinciden, aparece un mensaje neutro (“Correo o contraseña incorrectos”). Si el servidor no tiene credenciales configuradas, el mensaje lo indica (error del servidor, no tuyo).

Al entrar, vuelves a Tendencias y el pie del menú cambia:

![Menú con sesión de administrador](images/admin-01-menu.png)

- Muestra **Administrador** y el botón **Cerrar sesión**.
- Aparecen funciones nuevas (marcadas “Solo Administrador”) en Tendencias, Informes y Empresas.

## Duración de la sesión
- Una sesión dura **12 horas**. Después hay que volver a iniciar sesión.
- Si el servidor se reinicia **sin** una clave de firma fija (`AUTH_SECRET`), las sesiones se invalidan en cada reinicio. La interfaz lo detecta: ante una acción rechazada con 401, cierra la sesión sola y muestra *“La sesión de Administrador expiró, vuelve a iniciar sesión.”*
- **Cerrar sesión** hace que el navegador olvide el token. No hay nada que cerrar en el servidor.

## Qué puede hacer cada rol

| Función | Usuario | Administrador |
|---|---|---|
| Ver Tendencias, Competencias, Salarios, Perfil, Sobre | ✅ | ✅ |
| Descargar el PDF del Perfil | ✅ | ✅ |
| Chat flotante | ✅ | ✅ |
| Chat de Empresas | ✅ | ❌ (ve el dashboard de uso en su lugar) |
| Ver el catálogo de informes validados, su análisis e insights | ✅ | ✅ |
| Subir informes, validarlos, retirarlos o eliminarlos | ❌ | ✅ |
| Generar insights e insights conjuntos | ❌ | ✅ |
| **Actualizar histórico** y ver fuentes consultadas / semáforo SerpApi | ❌ | ✅ |
| **Informe general (PDF)** | ❌ | ✅ |
| Dashboard de uso del asistente (preguntas y costos) | ❌ | ✅ |

> Los permisos se validan **en el servidor**, no solo ocultando botones: aunque alguien conociera la dirección de una acción de administrador, el servidor responde 401/403 sin una sesión válida.

## Buenas prácticas de seguridad
- **Cambia la contraseña de prueba antes de producción.**
- No compartas la sesión en equipos públicos y cierra sesión al terminar.
- Las credenciales y las claves de las APIs solo deben estar en las variables de entorno del servidor, nunca en el repositorio.

Siguiente: [Tendencias: actualizar los datos](Admin-Tendencias-y-actualizacion-de-datos).
