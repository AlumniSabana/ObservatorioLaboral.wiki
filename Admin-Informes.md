# Informes: subir, validar y generar insights

En **Informes**, el Administrador convierte un PDF de un tercero (por ejemplo, un *Job Skills Report*) en una **fuente de skills** del Observatorio y genera análisis con IA. Los usuarios solo **leen** el resultado: ver [Informes (usuario)](Usuario-Informes).

![Vista de administrador de Informes](images/admin-05-informes-subir.png)

## Flujo en tres pasos (con un humano en el medio)

```
1. Subir  →  2. Revisar  →  3. Validar
                           (recién aquí el informe llega al usuario)
```

Ese paso humano es intencional: un informe mal leído contaminaría el dashboard.

### 1. Subir informe
1. Pulsa **Seleccionar PDF** y elige el archivo.
2. El sistema lo lee y **extrae las skills**. El PDF debe tener texto seleccionable; para informes **escaneados** hace falta configurar Google Document AI en el backend (de lo contrario, se usa `pypdf`).
3. **No se guarda el archivo**, solo las skills detectadas, sus metadatos y la cita de dónde salió cada una.

Si el PDF ya fue ingerido y está **activo** (borrador o validado), el sistema lo rechaza (“Ese informe ya fue ingerido”). Si está **retirado**, ver [Reactivar](#reactivar-un-informe-retirado).

### 2. Revisar antes de guardar

![Paso de revisión](images/admin-09-revisar-antes-de-guardar.png)

- Verifica o corrige **Título**, **Editor**, **Año de referencia** y **Cobertura** (los campos con * son obligatorios). El sistema propone los valores leyendo el propio PDF.
- La tabla muestra **cada skill con su número de menciones, la página y una cita literal** del documento: así cualquier cifra es rastreable al PDF. Revisa que las skills tengan sentido.
- **Guardar como borrador** lo registra (sigue invisible para los usuarios). **Descartar** lo elimina sin guardar nada.

> En la imagen, el título (“general”) y el editor (“Microsoft”) son los valores que el sistema *adivinó* de un archivo de prueba: siempre corrígelos antes de guardar.

### 3. Informes ingeridos: validar, retirar, eliminar

![Catálogo de informes ingeridos](images/admin-06-informes-catalogo.png)

Cada informe aparece con su estado y sus acciones:

| Estado | Acciones disponibles | Visible para el usuario |
|---|---|---|
| **borrador** | **Validar** · **Eliminar** · Ver gráficas | No |
| **validado** | **Retirar** · casilla **Para insights** · Ver gráficas | **Sí** |
| **retirado** | (se puede reactivar subiendo el mismo PDF) | No |

- **Validar**: a partir de aquí el informe entra al catálogo del usuario, al selector de fuentes y a la comparativa.
- **Retirar**: lo saca del catálogo y del selector, pero **conserva sus datos**.
- **Eliminar** (solo borradores): lo borra definitivamente.
- **Ver gráficas**: abre su análisis (skills más citadas y reparto Habilidades técnicas / Power skills).

#### Reactivar un informe retirado
Un informe retirado **no queda bloqueado**: si subes **el mismo PDF**, el sistema detecta que corresponde a un informe retirado, te lo indica (“Este PDF corresponde al informe retirado…”) y al guardar **reactiva ese mismo registro** (mismo identificador, skills re-extraídas, vuelve a *borrador* para pasar otra vez por validación). Así no se rompen los insights ya generados que lo citaban.

## Insights con IA (Gemini)

![Insights conjuntos propuestos por la IA](images/admin-07-insights-conjuntos.png)

Todas estas acciones son **solo del Administrador** y **cuestan una llamada al modelo**: úsalas con criterio.

### Informe de insights
1. Marca **Para insights** en uno o más informes **validados**.
2. Pulsa **Generar informe de insights (N)**.
3. Gemini redacta un análisis narrativo a partir de las skills **ya extraídas y verificadas** (no vuelve a leer el PDF). Aparece con la lista de informes en que se basa (con aviso si alguno tiene más de 2 años).
4. El insight **se guarda** y los usuarios lo verán en el detalle de ese informe. Si aún no se aplicó la migración de insights, el sistema avisa que no quedó guardado.

### Insights conjuntos
Sirven para analizar **varios informes juntos** (por ejemplo, varios reportes sobre IA y empleo).

1. Pulsa **Insights Conjuntos**. La IA propone **grupos de informes afines**, cada uno con un título, una frase de motivo y su **afinidad** (porcentaje de skills en común). Primero se calcula el solapamiento sin IA y luego Gemini agrupa y explica; si Gemini falla, hay un respaldo heurístico (se indica “método: heurístico”).
2. En el grupo que te interese pulsa **Generar Insight Conjunto**: se crea la síntesis comparativa (por qué van juntos, coincidencias, diferencias, evolución, implicación para egresados y límites).
3. Queda guardada en **Insights conjuntos guardados** (así no pagas dos veces por lo mismo) y los usuarios la ven con el botón *Ver insights en conjunto* del informe correspondiente.
4. **Volver a proponer** vuelve a pedir candidatos (otra llamada al modelo).

Se necesitan **al menos 2 informes validados** para proponer grupos.

## Comparativa entre informes
Con 2 o más informes validados aparece una tabla que muestra la **posición** de cada skill en cada informe. Se comparan *posiciones*, no menciones: el conteo depende de la extensión de cada documento.

## Buenas prácticas
- **Revisa antes de validar**: el valor del informe es que un humano confirmó que las skills son correctas.
- Cada informe son cifras **declaradas por su editor**: se muestran como contraste, **nunca** promediadas con las vacantes.
- Cuida el costo: no generes el mismo insight varias veces; reutiliza los guardados.
- Los informes y sus insights son públicos para los usuarios: **no subas documentos confidenciales**.

## Problemas frecuentes
| Problema | Causa | Solución |
|---|---|---|
| “No se pudo cargar el catálogo” | Backend caído o reiniciándose | Pulsa *Reintentar* |
| “Pendiente de aplicar la migración 012” | Falta la tabla de insights en Supabase | Aplicar `012_insights_generados.sql` (ver [Base de datos](Dev-Base-de-datos)) |
| El insight falla con un error de permisos | Clave de Gemini del backend inválida o sin acceso | Revisar `GEMINI_API_KEY` del backend |
| Un 503 de Gemini | Alta demanda del servicio | Se reintenta automáticamente; si persiste, repetir más tarde |
| “La sesión de Administrador expiró” | Token vencido | Volver a iniciar sesión |
