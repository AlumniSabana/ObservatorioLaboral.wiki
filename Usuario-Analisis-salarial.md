# Análisis salarial

Salarios de referencia en **pesos colombianos (COP)** por programa académico, a partir de datos oficiales.

![Análisis salarial de un programa](images/salarios-01-programa.png)

**Fuentes:** GEIH (DANE, ingreso laboral real por ocupación) · SPE Colombia (rangos de vacantes) · OLE (MinEducación, egresados por programa).

## Cómo usarlo
Elige un **Programa académico** en el desplegable. La página se actualiza con cuatro bloques.

### 1. La ocupación asociada (GEIH)
Cada programa se asocia a un **gran grupo ocupacional** (CNO a 2 dígitos) —por ejemplo, *Psicología* → “Profesionales en derecho, ciencias sociales y culturales”— y se muestran, sobre los trabajadores de la GEIH en ese grupo:

| Cifra | Significado |
|---|---|
| **Mediana mensual** | La mitad gana más y la mitad menos |
| **Percentil 25 / 75** | El cuarto más bajo / más alto de los ingresos |
| **Rango típico (p10–p90)** | Entre dónde queda el 80 % central |

Mide **la ocupación**, no el programa: incluye a quien ejerce el oficio venga de la universidad que venga. Como el pivote es por grupo de 2 dígitos, **varios programas comparten exactamente la misma cifra** (no es un error: es la granularidad de la fuente).

### 2. Graduados de La Sabana (OLE)
Ingreso de los graduados del programa (promociones por años) que cotizan a seguridad social. A diferencia del bloque anterior, **mide el programa**: son nuestros egresados.

- **Mediana — La Sabana** y **mismo programa en el país**, en pesos y en SMMLV. El OLE publica *en qué banda de ingreso* cae cada graduado, no el salario exacto: la mediana es una **estimación** a partir de esa distribución (la etiqueta lo dice).
- **Diferencia** frente a la mediana nacional del programa y el % de graduados que gana más de 4 SMMLV.
- Un gráfico con **cómo se reparten por rango de ingreso**.

### 3. Comparativa y rangos
![Comparativa salarial entre grupos ocupacionales](images/salarios-02-comparativa.png)

- **Comparativa salarial entre grupos ocupacionales**: dónde queda el grupo de tu programa frente a los demás.

![Rangos salariales en vacantes activas — SPE](images/salarios-03-rangos-spe.png)

- **Rangos salariales en vacantes activas (SPE Colombia)** y en qué rango cae la mediana.
- **Salario según nivel educativo**: cuánto más se gana con especialización, maestría, etc., frente al pregrado.

## Cómo interpretarlo
- Son salarios **de referencia** y datos oficiales rezagados (la fecha de corte está en el encabezado). No son ofertas actuales.
- Las vacantes de Adzuna con salario se pueden ver, convertidas a COP con la TRM del día, en **Tendencias** al elegir un programa.
- Google Jobs y LinkedIn **no traen salario estructurado**.
