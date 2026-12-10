# 06 — Funciones en Excel

## Hoja resumen: métricas clave de mi dataset

Métricas empleadas:

### Por grupo (SI.CONJUNTO)

Se realizó el conteo del número de Instituciones de Educación Superior (IES) por tipo de institución (privada o pública) con la variable "CONTROL", y la cantidad de IES clasificadas en la variable "SUBCONTROL", es decir, la desagregación por tipo de institución pública (estatales, federales, federal transferido, autónomas, subsidio).

| Tipo de Institución | Cantidades de instituciones | Cantidad de instituciones desagregada | % de IES | Desagregada por Tipo |
| --- | --- | --- | --- | --- |
| Privadas | 4,109 | 4,104 | 77.9% | Privadas |
|  |  | 5 | 0.1% | Subsidio |
| Públicas | 1,161 | 649 | 12.3% | Estatales |
|  |  | 268 | 5.1% | Federales |
|  |  | 189 | 3.6% | Federal Transferido |
|  |  | **55** | **1.0%** | **Autónomas** |
| **Total** | **5,270** | **5,270** | **100%** |  |

Ejemplo de fórmula SI.CONJUNTO (conteo de las 5 con SUBSIDIO):

`=SI.CONJUNTO(rango CONTROL;"PRIVADO";rango SUBCONTROL;"SUBSIDIO")`

El separador (; o ,) depende de la configuración de Excel.

> Nota: 5 instituciones privadas aparecen con SUBCONTROL = SUBSIDIO (Universidad CNCI Campus Saltillo, Escuela Municipal de Danza Contemporánea de Torreón, Universidad José Martí, El Colegio de Jalisco y Centro de Estudios Superiores del Campo Emiliano Zapata); en esta tabla se cuentan como privadas según CONTROL.

### Promedio (=PROMEDIO(F2:F56))

> Permitió calcular la proporción promedio de empleados que realizan actividades docentes y/o de investigación en las IES.

### Desviación estándar (=DESVEST.M(F2:F56))

> Permitió saber qué tanto varía la proporción promedio de empleados que realizan actividades docentes y/o de investigación en las IES.

### Mínimo (=MIN(F2:F56))

> Permitió saber la proporción mínima de empleados que realizan actividades docentes y/o de investigación en las IES.

### Máximo (=MAX(F2:F56))

> Permitió saber la proporción máxima de empleados que realizan actividades docentes y/o de investigación en las IES.

### Mediana (=MEDIANA(F2:F56))

> Permitió conocer el valor central de la proporción de personal docente/investigador por institución.

> Nota sobre los rangos: el rango cambia según el grupo y el número de filas de su hoja. Con el criterio por institución (plantel/CCT), los rangos son: todas las IES 4,692 (F2:F4693), privadas 3,559 (F2:F3560), públicas 1,133 (F2:F1134) y autónomas 55 (F2:F56).

|  | Todas las IES | Privadas | Públicas | Autónomas | Interpretación |
| --- | --- | --- | --- | --- | --- |
| **Proporción de docentes** | 54.9% | 54.8% | 55.0% | 55.8% | Proporción de docentes respecto al total del personal en las IES |
| **IES no respondieron** | 578 | 550 | 28 | 0 | IES no respondieron |
| **IES** | 4,692 | 3,559 | 1,133 | 55 | Total de IES |
| **Promedio** | 59.6% | 61.2% | 54.4% | 52.8% | Proporción promedio de docentes contratados en cada IES |
| **Desviación estándar** | 18.0% | 18.2% | 16.3% | 15.2% | En qué proporción varía la proporción promedio de docentes contratados |
| **Mediana** | 60.2% | 62.5% | 54.5% | 51.1% | Mediana de la proporción de docentes respecto al total del personal que labora en la IES |
| **Min** | 0.2% | 0.2% | 2.0% | 15.9% | Proporción mínima del total del personal que es un docente |
| **Máx** | 100.0% | 100.0% | 100.0% | 88.3% | Proporción máxima de docentes respecto al personal contratado |

> Para las proporciones se dejaron fuera las IES que no capturaron el total de personal por institución o lo dejaron en cero.

> Nota (revisión 10 dic 2026): las estadísticas de esta tabla se calcularon **por institución (plantel/CCT)**, es decir, cada fila de la base cuenta como una institución. Por eso las autónomas son 55 planteles y no 47 nombres: la UNAM aparece en 9 planteles y cada uno cuenta por separado. Con este criterio, verificado contra la base, las cifras de autónomas son promedio 52.8%, desviación 15.2%, mediana 51.1%, mínimo 15.9% y máximo 88.3%. Si se agrupara por nombre de institución (tabla dinámica por nombre, UNAM una sola vez con su proporción agregada de 74.1%), las cifras de autónomas serían promedio 51.1%, desviación 14.2%, mediana 49.6% y máximo 77.2%.

## Captura de la hoja resumen

![Hoja Resumen](img/HojaResumen.png)

## Lo que dice el resumen

Se realizó el análisis de la proporción de personal que realiza actividades docentes y/o de investigación, debido a que el tamaño de las instituciones varía y se requiere de una medida que permita realizar la comparación entre instituciones.

Se encontró que del total del personal contratado en las IES que respondieron el cuestionario, el 54.9% realizan actividades docentes y/o de investigación en las IES, siendo esta proporción más grande en las instituciones públicas etiquetadas como autónomas con un 55.8%, es decir, del total del personal contratado en las IES autónomas el 55.8% son docentes/investigadores.

Respecto a la proporción promedio de docentes/investigadores dentro de cada institución, se encontró que es de un 59.6% en general considerando a todas las instituciones, pero dentro del grupo de las públicas etiquetadas como autónomas tienen un promedio del 52.8% de docentes/investigadores en sus instituciones.
