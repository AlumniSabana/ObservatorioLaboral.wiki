# Tendencias

La portada responde: **¿qué cargos y sectores están creciendo, estables o decreciendo en el mercado?** Usa la fecha real de publicación de cada vacante.

## 1. Filtros

![Filtros y KPIs de Tendencias](images/tendencias-01-filtros-kpis.png)

| Filtro | Qué hace |
|---|---|
| **Fuentes de datos** | Qué mercados alimentan el análisis. Ver [el selector](Usuario-Primeros-pasos#el-selector-de-fuentes-aparece-en-tendencias-y-competencias) |
| **Analizar por** | **Cargos** (títulos de cargo normalizados en español) o **Sectores** (18 grupos económicos) |
| **Programa académico** | Filtra por uno de los 29 programas. “Todos los programas” muestra el mercado completo |
| **Nivel de experiencia** | Senior · Junior · Recién graduado · No especificado. Se **infiere del título** (la mayoría no declara nivel, por eso “No especificado” domina) |
| **Grupos de la CUOC** | Tipo de ocupación según la Clasificación Única de Ocupaciones para Colombia (directivos, profesionales, técnicos, apoyo administrativo, servicios y ventas). **Solo afecta a “Demanda actual”**, no a la serie temporal |
| **Desde / Hasta** | Ventana de meses |
| **Top N** | Cuántos elementos mostrar en rankings y gráficas |
| **Limpiar filtros** | Aparece cuando hay filtros activos y los restablece |

Al elegir un programa, además se muestra el **salario promedio (GEIH)** del programa y, si hay fuentes de Adzuna, el promedio de las vacantes convertido a COP.

## 2. KPIs

Cinco tarjetas resumen el análisis con los filtros actuales:

| KPI | Significado |
|---|---|
| **Vacantes analizadas** | Ofertas recolectadas que pasan los filtros de calidad |
| **Cargos (o sectores) con tendencia** | Los que tienen suficiente historia mensual para calcular una tendencia |
| ▲ **Crecientes** | Su participación en el mercado sube |
| ■ **Estables** | Sin cambio apreciable |
| ▼ **Decrecientes** | Su participación baja |

> La tendencia se mide sobre la **proporción de vacantes de cada mes**, no sobre el conteo absoluto, porque los volúmenes de las fuentes no son comparables entre meses. Es una tendencia **observada**, no una proyección.

Cuando una fuente es nueva y aún no acumula meses suficientes, los KPIs de tendencia aparecen en 0 con el aviso “sin historia mensual suficiente todavía”; “Vacantes analizadas” sigue mostrando el volumen.

## 3. Demanda actual

![Demanda actual](images/tendencias-03-demanda-actual.png)

Tres gráficas de barras sobre la muestra, respetando los filtros: **cargos más demandados** (o **sectores con mayor actividad**, si en “Analizar por” eliges *Sectores*), **empresas con mayor actividad de contratación** y **programas académicos relacionados con mayor demanda**. Más abajo se listan los **cargos crecientes** y **en decrecimiento** del periodo.

> Los sectores salen solo de Adzuna: Google Jobs y LinkedIn no traen sector, así que para Colombia esa gráfica queda vacía.

## 4. Crecimiento y evolución

![Crecimiento de vacantes](images/tendencias-04-crecimiento.png)

- **Crecimiento de vacantes**: barras con la fuerza de la señal de cada cargo; el filtro *Todas · Crecientes · Estables · Decrecientes* acota la lista.

![Evolución temporal](images/tendencias-05-evolucion.png)

- **Evolución temporal**: líneas con la participación mensual de hasta 6 cargos (el color sigue al cargo, no a su posición, para que no cambie al filtrar).

![Tabla de detalle](images/tendencias-06-detalle.png)

- **Detalle**: la misma información en tabla —cargo (o sector), tendencia, vacantes y meses con datos—. Muestra los primeros 20 y un botón para ver el resto.

## 5. Serie mensual del SPE — Colombia

![Serie del SPE](images/tendencias-07-serie-spe.png)

Es una serie **observada** sobre ~1,8 millones de vacantes del Servicio Público de Empleo (octubre 2022 – septiembre 2023). Está aparte a propósito: es otro universo y otro periodo, y compararla con los gráficos de arriba sería engañoso. **No está al día**: el SPE publica cortes puntuales y se carga a mano.

## 6. Vista “Por departamento” (solo con fuentes colombianas)

Si dejas seleccionadas **solo** fuentes colombianas (por ejemplo, con el atajo **Colombia**), aparece un selector **General / Por departamento** encima de los KPIs.

![Selector General / Por departamento](images/tendencias-08-colombia-vista-general.png)

Al elegir **Por departamento** ves un mapa de Colombia coloreado por volumen de vacantes:

![Mapa de departamentos](images/tendencias-09-mapa-departamentos.png)

Haz clic en un departamento para ver su detalle:

![Detalle de un departamento](images/tendencias-10-departamento-detalle.png)

El panel muestra vacantes, cargos distintos, empresas y ciudades, y rankings de **cargos**, **ciudades**, **empresas que más publican**, **grupos de la CUOC** y **nivel de experiencia**. “Ver todo el país” vuelve al consolidado.

Cosas que conviene saber:
- Es una **foto del estado actual**, no una serie de crecimiento (las vacantes colombianas cubren pocos meses).
- Los departamentos con **menos de 30 vacantes** muestran un aviso de *muestra insuficiente*: la cifra es real, pero muy pequeña para leerla como patrón.
- Las vacantes que solo dicen “Colombia” (nacionales o remotas) no aparecen en el mapa, pero **sí cuentan** en el consolidado nacional. Un aviso al final lo indica.
- El total coincide con el de la vista General para los mismos filtros.
