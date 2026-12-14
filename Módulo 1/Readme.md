# Módulo 1 · Fundamentos y Estratégias: Reporte del proyecto

## ¿Cómo se distribuye el personal de las instituciones de educación superior, esa distribución puede ser un factor de vulnerabilidad financiera?

## El problema

Hay instituciones de educación superior públicas, con subsidio estatal y federal, en crisis financiera. Una parte importante de su gasto es la planta de personal, pero no se conoce bien cómo se distribuye ese personal entre funciones docentes y administrativas, ni cómo varía la presencia de mujeres en cada función por entidad y sostenimiento. Sin ese mapa es difícil planear la planta de personal, ajustar la normativa interna para la sostenibilidad de la institución y diseñar políticas públicas.

## La pregunta

¿Cómo varía la proporción entre personal docente y administrativo, en cada función, institución y sostenimiento en las instituciones de educación superior (públicas y privadas) en el ciclo 2025-2026?

Es una pregunta **descriptiva**: busca describir cómo se reparte el personal entre funciones (docente, administrativo, directivo, investigación) y entre mujeres y hombres, no predecir un caso nuevo ni probar una causa.

## Los datos

- **Fuente:** SEP, Formato 911, cuestionario 911.10 «Institución», ciclo escolar 2025-2026.
- **Universo:** 5,270 instituciones de educación superior (4,109 privadas y 1,161 públicas), con 862 columnas.
- **Diccionario:** el cuestionario en blanco 911.10, que trae el significado de cada columna V.
- **Calidad:** las sumas de control del cuestionario cuadran al 100% en las 5,270 filas. Son conteos agregados por institución, sin datos personales identificables.

## Hallazgos principales

- El personal total suma **881,449** personas y el alumnado **4,201,460**.
- El personal docente en escuelas es **418,649**, con **46.5% de mujeres**; el administrativo en escuelas es **139,153**, con **60.4% de mujeres**. Las mujeres son mayoría en lo administrativo y minoría en la docencia.
- El personal docente e investigador representa **54.9%** del total: **55.0%** en instituciones públicas y **54.8%** en privadas. La composición por función es muy parecida entre sostenimientos.
- Si se cuenta solo la docencia exclusiva (docente + docente-investigador), la proporción es **53.5%** en públicas y **54.4%** en privadas.
- **578 instituciones** no reportan personal; la variable de motivo lo explica: 343 por falta de alumnos, 125 por causa administrativa, 57 clausuradas, 31 por incumplimiento del director o responsable y 22 de nueva creación.
- El criterio de conteo importa: las universidades autónomas son **55 por plantel** (clave de centro de trabajo) y 47 si se agrupa por nombre, porque la UNAM tiene 9 planteles. En este proyecto se cuenta por plantel, que es la unidad del cuestionario.

## ¿A quién le sirve?

A la SEP y a las instituciones de educación superior que planean su planta de personal y sus políticas de igualdad. La decisión que apoya es en qué entidades y tipos de sostenimiento hace falta reforzar la planta docente frente a la administrativa, y dónde las mujeres están menos representadas en la docencia.

## Limitaciones

- Solo cubre el ciclo 2025-2026: describe el momento actual, no la tendencia en el tiempo.
- Trae conteos agregados por institución, no registros individuales: no se puede cruzar el sexo con edad, antigüedad o nivel de estudios.
- Muestra dónde está la brecha, no por qué existe; eso pediría otras fuentes, como encuestas o registros de contratación.

## Siguientes pasos

- **Con Python:** automatizar la limpieza y el análisis de la base 911.10 que hoy hago en Excel, para repetirlo cada ciclo sin rehacer las tablas dinámicas.
- **Con un modelo:** predecir qué instituciones están en riesgo de crisis financiera, cruzando la distribución del personal con los ingresos y gastos de la sección IV del cuestionario.
- **Con un despliegue:** publicar un tablero en la nube que las áreas de planeación puedan consultar cada ciclo, sin necesidad de abrir el notebook.

## Actividades del módulo

### Módulo 1 · Fundamentos y Estrategia en Ciencia de Datos 

Proyecto: ¿Cómo se distribuye el personal de las instituciones de educación superior por función? El reporte completo está en el [README del Módulo 1](<Módulo 1/README.md>).

1. [Perfil](<01 Perfil.md>)
2. [Del problema a la tarea](<02 Del problema a la tarea.md>)
3. [Ficha de proyecto](<03 Ficha de proyecto.md>)
4. [Primer Commit](<04 Primer Commit.md>)
5. [Datos ordenados](<05 Datos ordenados.md>)
6. [Funciones en excel](<06 Funciones en excel.md>)
7. [Tablas dinámicas](<07 Tablas dinámicas.md>)
8. [Visualización](<08 Visualización.md>)
9. [Storytelling](<09 Storytelling.md>)
10. [Power Bi](<10 Power Bi.md>)
11. [Dashboard](<11 Dashboard.md>)
12. [Consideraciones éticas](<12 Consideraciones éticas.md>)
13. [IA](<13 IA.md>)
14. [Siguientes pasos](<14 Siguientes pasos.md>)
15. [Reflexión](<15 Reflexión.md>)

Las capturas están en la carpeta `img/`; el dataset en `datos/` y los archivos de trabajo (.xlsx y .pbix) en `archivos/`.