# LDA_ARBOLES_DE_DECISION

Se estará trabajando con el dataset proveniente del [National Institute of Diabetes and Digestive and Kidney Diseases.](https://www.niddk.nih.gov/) El objetivo es predecir de manera diagnóstica si una paciente presenta diabetes a partir de distintas mediciones clínicas.
En este contexto todas las pacientes son mujeres de al menos 21 años, de ascendencia Pima.

Como contenido este dataset incluye variables médicas como: 
* Número de embarazos, número de embarazos que ha tenido la paciente.
* Nivel de glucosa, concentración de glucosa en plasma a las 2 horas en una prueba de tolerancia oral a la glucosa.
* Presión sanguínea, presión arterial diastólica (mm Hg).
* Grosor de la piel, grosor del pliegue cutáneo del tríceps (mm).
* Insulina, insulina sérica de 2 horas (mu U/ml).
* Índice de masa corporal (BMI), índice de masa corporal (peso en kg / (altura en m)^2).
* Función de pedigrí de diabetes y edad, función de pedigrí de diabetes, que estima la probabilidad de diabetes en función del historial familiar.
* Age, edad de la paciente (años).
* Nuestra variable objetivo es Outcome (0 = no diabética, 1 = diabética).

Comparamos dos metodologías de clasificación supervisada:

1. Regresión logística (GLM) + selección de variables más relevantes.

2. Linear Discriminant Analysis (LDA).

3. Árbol de Decisión con poda mediante ccp_alpha usando LOOCV.

Este proyecto incluye los siguientes documentos:
* [Reporte en formato ipynb](A2.2_645700.ipynb)
* [Reporte en formato html](A2.2_645700.html)
* [Base de datos](diabetes2.csv)
   
