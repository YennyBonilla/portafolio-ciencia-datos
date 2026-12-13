# 12 – Consideraciones Éticas

## **Parte 1 ・ Checklist** de 8 preguntas aplicado a tu proyecto: sí o no y una línea

### **1.** ¿Tiene datos personales? ¿Y sensibles? NO
> Se trata de datos institucionales
### **2.** ¿Se podría reidentificar a alguien cruzando columnas? NO, 
> Sin embargo, se podría identificar a una institución.
### **3.** ¿Qué grupos están sub o sobrerrepresentados? 
> Las instituciones privadas con subsidio están subrepresentadas debido a que son muy pocas instituciones con esas características.
### **4.** ¿Alguna variable es proxy de un atributo sensible? NO
> La información es a nivel institucional
### **5.** ¿Quién podría salir perjudicado por una decisión tomada con mi dashboard? 
> Las instituciones que se perciban con una proporción menor al 50% del personal docente en las instituciones pueden tener problemas políticos o internos por los cambios que se deriven del análisis. 
### **6.** ¿Podría explicarle el resultado a esa persona? SI
> se trata de promedios, conteos y cifras concretas.
### **7.** Si se automatizara, ¿a cuántas personas afectaría? 
> Afectaría a muchas personas, sería a una comunidad educativa.
### **8.** ¿Habría forma de corregir un error o apelar? SI
> Los resultados estarían sujetos a la revisión exhaustiva de las instituciones al interior de sus circunstancias y alternativas en el ámbito de su autonomía.

## **Parte 2 ・ Un caso de O’Neil** (media cuartilla): su opacidad, escala y daño, y un cambio que lo haría menos dañino
### Opacidad
> No habría opacidad, las instituciones involucradas pueden revisar la información, apelarla, justificarla.
### Escala
> En caso de realizarse cambios, sujetos a las consideraciones de las instituciones, serían de decenas a centenas de personas, por lo que la escala es menor a la escala de miles y millones que se espera beneficiar con el paso del tiempo al hacer sostenible a largo plazo a la institución en cuestión.
### Daño
> Podría afectar vidas dependiendo del análisis y decisión de la institución.

Según las consideraciones hasta el momento, se ha considerado todo lo posible para reducir el daño.
## **Parte 3 ・ Ficha de datos** de tu dataset en 5 líneas
### Origen y periodo
> La base `INSTITUCIÓN.xlsx` (Formato 911, cuestionario 911.10, SEP): 5,270 instituciones, ciclo 2025-2026, con el personal por función y sexo (docente, administrativo en escuelas y en áreas centrales), entidad, municipio, control y subcontrol.
### Datos personales
> No se incluyen nombres de personas en la base analizada, sólo conteo de personas y su género por institución. Lo que se incluye son identificadores institucionales.
### Quién falta
> Hay instituciones de educación superior que no incluyeron información respecto al personal que labora con ellas.
### Sesgo conocido
> Hay instituciones que no respondieron el cuestionario y otras que cuentan con muy pocas instituciones en su desagregación por tipo, como las IES privadas con subsidio.
### No usarlo para
> Realizar conjeturas o afirmaciones sin conocer más información y características de las instituciones, hay que considerar que la proporción de docentes en el personal por institución es un posible factor de interés y son las instituciones las que deben evaluar sus posibles alternativas.
