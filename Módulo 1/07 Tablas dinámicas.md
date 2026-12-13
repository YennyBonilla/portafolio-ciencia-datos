# 07 – Tablas Dinámicas

Como en la primera exploración se identificó que sí hay cambios de cifras entre los trabajadores dentro de la institución dependiendo de si pertenecen al tipo público o privado, se agregan variables ahora restringiendo a los que realizan actividades estrictamente docentes de los que no.

## ¿Hay diferencia entre instituciones públicas y privadas respecto a la proporción de personal contratado dentro de las instituciones que realizan actividades exclusivamente docentes?

### Captura de tabla dinámica

![A7_TD_control](img/A7_TD_control.png)

Variables:

- Suma de V81: Suma de personal que labora en la institución
- Suma de Solo_Docentes: Suma del personal que realiza actividades estrictamente docentes
- Suma de Dif.Docente: Suma del personal que realiza actividades diferentes a la docencia.

### Hallazgo

Con los datos de la tabla dinámica anterior se creó una tabla resumen de proporciones por tipo de institución (públicas y privadas):

|  | **Públicas** | **Privadas** |
| --- | --- | --- |
| Personal con actividades distintas a la docencia | 46.5% | 45.6% |
| Actividad exclusiva de docencia | 53.5% | 54.4% |
| Total | 100.0% | 100.0% |

Dentro de las instituciones públicas y privadas más del 53% del personal contratado realiza actividades exclusivamente docentes.

## ¿Hay diferencia entre la desagregación de instituciones públicas y privadas respecto a la proporción de personal contratado dentro de las instituciones que realizan actividades exclusivamente docentes?

### Captura de tabla dinámica

![A7_TD_subcontrol](img/A7_TD_subcontrol.png)

Variables:

- Suma de V81: Suma de personal que labora en la institución
- Suma de Solo_Docentes: Suma del personal que realiza actividades estrictamente docentes
- Suma de Dif.Docente: Suma del personal que realiza actividades diferentes a la docencia.

### Hallazgo

Con los datos de la tabla dinámica anterior se creó una tabla resumen de proporciones por desagregación dentro de los tipos de institución (públicas y privadas):

| Control | Subcontrol | Personal con actividades distintas a la docencia | Actividad exclusiva de docencia | Total |
| --- | --- | --- | --- | --- |
| Pública | AUTÓNOMO | 46.04% | 53.96% | 100.0% |
| Pública | ESTATAL | 46.40% | 53.60% | 100.0% |
| Pública | FEDERAL | 48.25% | 51.75% | 100.0% |
| Pública | FEDERAL TRANSFERIDO | 45.82% | 54.18% | 100.0% |
| Privada | PRIVADO | 45.56% | 54.44% | 100.0% |
| Privada | SUBSIDIO | 62.46% | 37.54% | 100.0% |

Resalta que, en las instituciones privadas, las que reciben subsidio presentan marcadamente un porcentaje más alto de personal contratado que realiza actividades distintas a la docencia con un 62.46%.

## ¿En qué proporción laboran hombres y mujeres por tipo de institución?

### Captura de tabla dinámica

![TD_HM](img/A7_TD_HM.png)

Variables:

- Suma de V79: Suma de personal masculino que labora en la institución
- Suma de V80: Suma de personal femenino que labora en la institución
- Suma de V81: Suma de personal que labora en la institución
- Suma de Solo_DocentesH: Suma del personal masculino que realiza actividades estrictamente docentes
- Suma de Solo_DocentesM: Suma del personal femenino que realiza actividades estrictamente docentes
- Suma de Solo_Docentes: Suma del personal que realiza actividades estrictamente docentes
- Suma de Dif.DocenteH: Suma del personal masculino que realiza actividades diferentes a la docencia.
- Suma de Dif.DocenteM: Suma del personal femenino que realiza actividades diferentes a la docencia.
- Suma de Dif.Docente: Suma del personal que realiza actividades diferentes a la docencia.

### Hallazgo

Con los datos de la tabla dinámica anterior se creó una tabla resumen de proporciones por género:

|  | Públicas — Hombres | Públicas — Mujeres | Privadas — Hombres | Privadas — Mujeres | Total |
| --- | --- | --- | --- | --- | --- |
| Personal con actividades distintas a la docencia | 26.0% | 28.1% | 19.4% | 26.5% | 100.0% |
| Actividad exclusiva de docencia | 29.3% | 23.9% | 24.7% | 22.1% | 100.0% |

Las mujeres ocupan el mayor porcentaje del personal con actividades distintas a la docencia en instituciones públicas y privadas, con una diferencia más marcada en las instituciones privadas.

Los hombres son los que tienen una presencia mayor en actividades exclusivamente docentes que las mujeres, en instituciones públicas y privadas.

