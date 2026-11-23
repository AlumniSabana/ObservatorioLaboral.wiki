# Informe general (PDF)

Un PDF con el **panorama completo del Observatorio**, sin discriminar por programa. Es el hermano del reporte del [Perfil ocupacional](Usuario-Perfil-ocupacional) (misma paleta y estilo), pero consolida *todas* las fuentes y *todos* los programas.

## Cómo descargarlo
1. Inicia sesión como Administrador ([guía](Admin-Acceso-y-sesion)).
2. En **Tendencias**, baja hasta el bloque administrativo: el recuadro **Informe general (PDF)** está justo encima de “Fuentes consultadas”.

![Recuadro del informe general](images/admin-02-informe-general-panel.png)

3. Pulsa **Descargar informe general**. Mientras se reúnen los datos verás “Generando…” (puede tardar **hasta un minuto** si el servidor estaba inactivo).
4. El navegador guarda `Informe_General_Observatorio_AAAA-MM-DD.pdf`.

Si algo falla, el recuadro muestra el endpoint que respondió con error (por ejemplo, si el backend está caído).

## Qué contiene

### Página 1
![Informe general, página 1](images/pdf-general-p1.png)

| Sección | Contenido |
|---|---|
| **Resumen** | Vacantes analizadas, cargos con tendencia, crecientes/estables y decrecientes |
| **Tendencias de cargos** | Top 10 de **cargos crecientes** y de **decrecientes** (índice de tendencia 0–100) |
| **Demanda actual** | Top 10 de **cargos** y de **sectores** por vacantes |

### Página 2
![Informe general, página 2](images/pdf-general-p2.png)

| Sección | Contenido |
|---|---|
| **Demanda actual** (cont.) | Top 10 de **empresas** y de **programas** con más demanda |
| **Competencias y tecnologías** | Top 15 de **competencias** y de **tecnologías** más demandadas (índice 0–100) |

El pie de cada página indica las fuentes (Adzuna · Google Jobs · LinkedIn · O\*NET) y la numeración.

## Cómo se genera y qué hay que saber
- Se arma **en tu navegador** con los mismos datos públicos que alimentan las páginas (no se envía nada a ningún servidor ni hay endpoint nuevo). Usa **todas las fuentes** que ofrece Tendencias y “Todos los programas”, sin filtros de experiencia ni de CUOC.
- Refleja el estado de la muestra **en ese momento**: si acabas de actualizar el histórico, el informe incluye los datos nuevos; si no, los del último recálculo.
- **Limitación conocida del gráfico de crecientes:** el índice de tendencia llega al tope de 100 en muchos cargos, por lo que las barras de “Cargos crecientes” pueden verse todas llenas; el orden de la lista sí es significativo (de mayor a menor señal). Los decrecientes suelen mostrar más variación.
- No incluye salarios ni el análisis por departamento. Para esos, ver [Análisis salarial](Usuario-Analisis-salarial) y la vista [Por departamento](Usuario-Tendencias).
- Cualquiera puede *obtener los mismos datos* por la API (son lecturas públicas); lo exclusivo del Administrador es **el botón**.

## Cuándo usarlo
- Para reportes periódicos a la Dirección (por ejemplo, mensuales, después de [actualizar el histórico](Admin-Tendencias-y-actualizacion-de-datos)).
- Como insumo de reuniones con programas académicos: complementa el Perfil ocupacional de cada programa con la vista de todo el mercado.
