# 05 — Datos ordenados

## Fuente

Base de datos — INSTITUCIÓN.xlsx

- SEP, Formato 911, cuestionario 911.10 "Institución", ciclo escolar 2025-2026.
- Hoja: "F911 10 Instituciones Ciclo 2025-2026".
- Diccionario de variables: cuestionario en blanco `INSTITUCIÓN.pdf` (911.10, ciclo 2025-2026).

## Tamaño

- 5,270 instituciones (5,271 filas con encabezado).
- 862 columnas.
- 15.2 MB.
- Control: 4,109 privadas y 1,161 públicas.
- 578 instituciones no reportan personal (total de personal = 0); todas tienen un motivo registrado: 343 por falta de alumnos, 125 por causa administrativa, 57 clausuradas, 31 por incumplimiento del director o responsable y 22 de nueva creación.

## Tres problemas que encontraste y cómo los corregiste

- La mayor parte de los datos no cuenta con información perdida, pero se corroboró revisando a detalle el documento correspondiente al cuestionario y revisando los datos de cada columna de interés.

  ![Datos de interés en el cuestionario](img/Fragmento_de_cuestionario.png)

- La información viene desagregada según los campos requeridos en el cuestionario 911, por lo que fue necesario crear nuevas columnas que agruparan la información de interés para su análisis.
- Como la información es mucha se optó por trabajar una versión más reducida dejando sólo las variables de interés y las variables recién creadas, posteriormente fue necesario armar tablas dinámicas para explorar la información.

## Columnas que usa el proyecto

- Docente: `V44` hombres, `V45` mujeres, `V46` total.
- Docente-Investigador: `V49` hombres, `V50` mujeres, `V51` total.
- Investigador: `V54` hombres, `V55` mujeres, `V56` total.
- Administrativo en escuelas: `V64` hombres, `V65` mujeres, `V66` total.
- Otros (choferes, personal de limpieza, servicios generales, etc.): `V69` hombres, `V70` mujeres, `V71` total.
- Totales: `V76` (escuelas), `V79` hombres, `V80` mujeres, `V81` total (institución).
- CCT, Nombre de la Institución, Entidad, municipio, control y subcontrol.

## Totales nacionales (calculados el 18 nov 2026)

- Personal docente en escuelas: 418,649 — 194,652 mujeres (46.5%).
- Personal administrativo en escuelas: 139,153 — 84,013 mujeres (60.4%).
- Docente-investigador: 56,716.
- Total de personal de las instituciones: 881,449.
- Alumnado total: 4,201,460.

## Capturas del antes de los datos

Por lo anterior, se comparten capturas del documento con los datos utilizados en el proyecto:

![Inicio de datos](img/911_2025-2026_01.png)

![Última parte de datos](img/911_2025-2026_02.png)

## Capturas después del documento de datos

Capturas del documento con los datos utilizados en el proyecto:

![Después inicio](img/911_2025-2026_01_02.png)

![Después final](img/911_2025-2026_02_02.png)

## Una pregunta sencilla de tu proyecto respondida con ordenar o filtrar

**Considerando a todas las IES de la encuesta, ¿qué proporción del personal contratado realiza actividades docentes o relacionadas con la docencia como la investigación?**

> En términos generales, el personal de las instituciones se compone por un 54.9% de personal docente o de investigación (incluyendo auxiliares de investigación) y el 45.1% lo ocupa personal **no docente** (directivos, administrativos y otros: choferes, personal de limpieza, servicios generales, etc.).

| Tipo de Institución | Cantidades de instituciones | Personal docente | Administrativo | Personal no docente | Total de personal |
| --- | --- | --- | --- | --- | --- |
| Privadas | 3,559 | 224,351 | 87,806 | 184,744 | 409,095 |
|  | 550 | 0 | 0 | 0 | 0 |
| Públicas | 1,133 | 259,652 | 125,334 | 212,702 | 472,354 |
|  | 28 | 0 | 0 | 0 | 0 |
| Total | 5,270 | 484,003 | 213,140 | 397,446 | 881,449 |

| Tipo de Institución | Personal docente | Administrativo | Personal no docente |
| --- | --- | --- | --- |
| Privadas | 54.8% | 21.5% | 45.2% |
| Públicas | 55.0% | 26.5% | 45.0% |
| Total | 54.9% | 24.2% | 45.1% |

> Las filas con 0 corresponden a las 578 IES sin personal registrado (550 privadas y 28 públicas); sus motivos están en la sección Tamaño. La columna "Administrativo" suma el personal directivo, administrativo y otros en escuelas; el personal de las áreas centrales queda dentro de "Personal no docente".

