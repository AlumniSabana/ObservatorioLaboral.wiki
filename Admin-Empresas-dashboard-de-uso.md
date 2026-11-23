# Empresas: dashboard de uso del asistente

Para el Administrador, **Empresas no es un chat**: es un panel que resume cómo usan los **usuarios** los asistentes de IA y cuánto cuesta. (Los usuarios ven el chat de Empresas; ver [Empresas (usuario)](Usuario-Empresas).)

![Dashboard de uso del asistente](images/admin-08-empresas-dashboard.png)

## Qué muestra

**Uso del asistente — todos los usuarios.** El resumen es de **todos los usuarios**, no de la sesión del Administrador. El botón **Actualizar** vuelve a leerlo.

| Tarjeta | Significado |
|---|---|
| **Preguntas** | Total de preguntas registradas en los chats |
| **Sesiones** | Sesiones distintas (un identificador aleatorio por pestaña) |
| **Tokens (entrada / salida)** | Tokens enviados al modelo y recibidos |
| **Costo estimado total** | Suma de los costos estimados en dólares |

Debajo, el **costo medio por sesión y por pregunta** y los **modelos** usados, con el detalle por categoría:

| Categoría | De dónde viene la pregunta |
|---|---|
| **Perfil ocupacional** | Chat flotante en esa página |
| **Análisis salarial** | Chat flotante en esa página |
| **Cursos** | Chat flotante en esa página |
| **Competencias** | Chat flotante en esa página |
| **Empresas** | El chat de la sección Empresas (aparece cuando tiene preguntas) |
| **Otras** | Preguntas hechas desde el chat flotante de cualquier otra página (por ejemplo, Tendencias) |

Cada categoría muestra sus preguntas, sesiones y costo, y el **top de preguntas más repetidas** (con cuántas veces se hicieron). Sirve para saber qué quieren saber los usuarios y qué contenido falta o confunde.

## Cómo interpretarlo
- **El costo es una estimación**, no la factura del proveedor: se calcula con los tokens que devuelve cada modelo y los precios configurados por variable de entorno (por defecto, Gemini 3.6 Flash a 0,75 USD de entrada y 3,75 USD de salida por millón de tokens, vigentes hasta el 31/12/2026; desde el 1/1/2027 pasan a 1,50 y 7,50). Si cambian las tarifas, actualiza las variables (ver [Entorno](Dev-Entorno-local-y-despliegue)).
- Una pregunta sin conteo de tokens (si el modelo no lo devuelve) se registra igual y muestra “—”.

## Si el panel dice “pendiente de aplicar migración 011”
La tabla `preguntas_asistente` no existe en Supabase: aplica `src/backend/migrations/011_preguntas_asistente.sql` en el *SQL Editor*. Hasta entonces las preguntas **no se registran** (el chat sigue funcionando).

## Privacidad (importante)
- El registro es **anónimo**: no guarda IP ni correo; solo un identificador aleatorio de pestaña.
- El **texto de la pregunta es libre** y puede contener datos personales (Ley 1581 de 2012) si el usuario los escribe. La Universidad debe **definir una política de retención** (sugerencia: borrar a los 90 días) y quién puede ver este panel. Hoy solo lo ve el Administrador.
