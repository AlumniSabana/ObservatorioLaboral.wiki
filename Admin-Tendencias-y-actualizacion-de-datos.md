# Tendencias: actualizar los datos y supervisar las fuentes

Con sesión de Administrador, al final de la página de **Tendencias** aparece el bloque administrativo (marcado “Solo Administrador”). Aquí se decide **cuándo y cómo recolectar** y se ve el estado de cada fuente.

![Panel de administración de Tendencias](images/admin-03-fuentes-semaforo.png)

## 1. Fuentes consultadas

La tabla lista **cada fuente y zona** del catálogo (11 en total) con:

| Columna | Significado |
|---|---|
| **Fuente — zona** | Adzuna (EE. UU., Reino Unido, Canadá, México, España), Google Jobs Colombia, LinkedIn (Colombia, México, Argentina, Chile, Perú) |
| **Última búsqueda** | Fecha en que entró la última vacante de esa zona (se calcula desde los datos) |
| **Vacantes en histórico** | Cuántas filas tiene esa zona en la muestra histórica |
| **Última actualización** | Resultado de la última corrida *en esta sesión del backend* (“Sin corrida en esta sesión” si el servidor se reinició) |

Si una zona dice **“Nunca”**, todavía no se ha recolectado. Una limitación honesta: la fecha marca cuándo **entró** cada vacante; si una oferta ya existía y solo se actualizó, no cambia la fecha.

## 2. Semáforo de cuota de SerpApi (Google Jobs)

Google Jobs se recolecta con SerpApi, que tiene un **cupo mensual de búsquedas que se renueva el día 19**. Leer la cuenta **no consume búsquedas**.

| Color | Condición | Qué significa |
|---|---|---|
| 🟢 **Verde** | Quedan **al menos** tantas búsquedas como el presupuesto de una corrida (240) | Cabe una corrida completa de Google Jobs |
| 🟡 **Amarillo** | Quedan menos que el presupuesto pero más de 0 | La recolección de Google Jobs saldría **parcial**. Si faltan 2 días o menos para el reset, conviene esperar |
| 🔴 **Rojo** | Quedan 0, o la cuenta no responde y no hay estimación | Se **omite** Google Jobs (cada petición fallaría con 429) |

El recuadro siempre muestra: búsquedas restantes / total, uso del mes, presupuesto por corrida, días y fecha del próximo reset, y una recomendación. Si la API de cuenta falla, se estima con el uso registrado localmente y se marca como *estimado*.

> Tras una corrida completa quedan pocas búsquedas hasta el 19: **no repitas la recolección de Google Jobs el mismo mes** salvo que el semáforo esté en verde.

## 3. Actualizar histórico

El botón **Actualizar histórico (todas las fuentes)** lanza, en este orden:

1. **Adzuna**: backfill de los 5 mercados (cada uno con su propio presupuesto de llamadas; las keywords ya recolectadas no gastan).
2. **Google Jobs Colombia** (SerpApi) + sincronización a la muestra histórica. En rojo se omite la recolección pero **sí se sincroniza** lo ya existente.
3. **LinkedIn** (Colombia, México, Argentina, Chile, Perú) + sincronización.
4. **Ubicaciones observadas**: se refresca la lista de ciudades y departamentos para recortarlos de los títulos.
5. **Recálculo** de todas las series de tendencia y limpieza de cachés.

Reglas de seguridad que el proceso respeta:
- Si una fuente falla, **continúa con la siguiente**.
- LinkedIn exige estar habilitado (`LINKEDIN_HABILITADO`). Si un país responde **429 (throttling)**, la corrida de LinkedIn **se detiene** y los países pendientes quedan como *omitida*; nunca se reintenta.
- Solo puede haber **una corrida a la vez** (una segunda responde “ya hay una actualización en curso”).

![Bloque completo: informe general, fuentes, semáforo y botón](images/admin-04-actualizar-historico.png)

Al terminar se muestra un **resumen por fuente y zona**: estado (`ok`, `sin cambios`, `parcial`, `omitida`, `desactivada`, `error`), filas, llamadas y duración, y el número de observaciones recalculadas. Después la página recarga opciones, tendencias y demanda con los filtros actuales y muestra **todos los KPIs**.

> ⏱ Una corrida completa dura **20 minutos o más**. Si la pestaña se cierra o el navegador corta la petición, la corrida del servidor sigue y su resultado queda disponible; para corridas largas **es más cómodo usar la consola**: [Recolección por consola](Admin-Recoleccion-por-consola).

## 4. Cuándo actualizar
- **Mensual** es una buena cadencia: Google Jobs y LinkedIn solo alcanzan ~2 meses hacia atrás por corrida, así que sin recolección continua se pierden meses y nunca se acumula historia para las tendencias colombianas.
- Revisa el semáforo **antes** de pulsar.
- Tras cambios de normalización (diccionarios de cargos), basta una actualización para recalcular.

## 5. Informe general (PDF)
Justo encima de las fuentes está el recuadro **Informe general (PDF)**. Ver [Informe general](Admin-Informe-general).

## Cuando algo no sale como esperabas
| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Tendencias de Colombia con pocos términos | Pocos meses acumulados (mínimo 3) | Recolectar con regularidad; no es un error |
| Una zona de LinkedIn quedó “omitida” | 429 de LinkedIn en una zona anterior | Esperar unas horas y correr solo esas zonas por consola |
| Semáforo rojo | Cupo de SerpApi agotado | Esperar al día 19 |
| La acción responde “sesión expirada” | Token vencido o servidor reiniciado | Volver a iniciar sesión |
| La primera carga tarda mucho | El servidor estaba “dormido” (plan gratuito) | Esperar unos segundos y reintentar |
