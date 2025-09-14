## Presentación:
[P_BI.pdf](https://github.com/user-attachments/files/22318718/P_BI.pdf)

## Video

[![Watch the video](https://img.youtube.com/vi/Z1OtltyP_iA/0.jpg)](https://www.youtube.com/watch?v=Z1OtltyP_iA)


## Canvas
https://uniandes-my.sharepoint.com/:w:/g/personal/ac_rodriguezd1_uniandes_edu_co/EZVzNWLDsT1ChPtYufAas2ABAUaWiqRMULm8aVldRnnq-g?e=d6dhYA

## Roles, tareas y dedicación

### Juliana (Líder de proyecto y de datos)  
- **Rol**: Coordine la gestión del proyecto y la organización de las reuniones. Fui responsable de la preparación, limpieza y estructuración de los datos para los diferentes experimentos del grupo. Hice el modelo de linear SVC y expliqué todo esto en la presentación. Además, me encargué de subir la entrega final al repositorio y verificar que mis compañeros sí estuvieran trabajando. 
- **Tareas realizadas**:Definí la estrategia de limpieza y preprocesamiento de los textos (tokenización, normalización y vectorización con TF-IDF). Entrene el clasificador **LinearSVC**, evalúe métricas de desempeño y documente tdos mis resultados el preprocesamiento de los resultados.    
- **Retos enfrentados**: dificultades con librerías (NLTK y spaCy), diferenciación de datos de entrenamiento y validación, y ajuste de hiperparámetros (C en SVM).  
- **Solución**: pruebas con distintos pipelines, integración de validación cruzada y apoyo de ChatGPT para resolver errores técnicos y documentar la metodología.  

---

### Ana Cristina (Líder de Negocio)
- **Rol**: Entender y comunicar información pertiente del problema para que el resultado final se alinee con las necesidades del negocio por encima de las decisiones puramente técnicas.
- **Tareas realizadas**: El modelo de Naive Bayes y Canvas
- **Retos enfrentados**: Manejo del tiempo.
- **Solución**: Enfocarse mucho al final.

---

### Felipe (Líder de Datos y de Analítica)
- **Rol**: Me encargué de coordinar qué tipos de modelos podrían ser utilizados, junto con las restricciones tecnológicas y técnicas que cada uno de estos requiere. Posteriormente analicé el método de implementación y optimización de cada modelo, asegurándome de que se llegara a una comparación final que permitiera evaluar y seleccionar el mejor modelo de los 3.
- **Tareas realizadas**: Modelo de Transformadores de Texto (BERT).
- **Retos enfrentados**: Encontrar e instalar versiones de librerías y dependencias compatibles con las máquinas de todos los integrantes.
- **Solución**: Crear un nuevo ambiente virtual aislado y buscar las librerías con sus versiones correctas sobre el código completo.

## Uso de ChatGPT en el proyecto  
- Apoyo en la depuración de errores técnicos (NLTK, spaCy, scikit-learn).  
- Explicaciones conceptuales y documentación.  
- Propuestas para la estructura del informe y la presentación final.  

---

## Distribución de puntos (100 total)  
- **Juliana (líder de proyecto y datos): 33 puntos**
- **Ana Cristina (líder de analítica): 33 puntos** 
- **Felipe (líder de negocio): 33 puntos** 
---

## Puntos a mejorar para la siguiente entrega  
1. Establecer un cronograma más estricto para evitar dudas sobre los conjuntos de datos.  
2. Definir más temprano los modelos que trabajará cada integrante. 

---

## Documentación del modelo

| **TAREA DE APRENDIZAJE** | **DECISIONES** | **PROPUESTA DE VALOR** |
|---------------------------|----------------|-------------------------|
| **Tipo de aprendizaje:** Supervisado, porque se tiene un conjunto de datos etiquetados con opiniones de ciudadanos vinculadas con su clase correspondiente (ODS). <br><br> **¿Qué se predice?** Se predice a cuál ODS pertenece una opinión ciudadana, entre las categorías ODS 1 (Fin de la pobreza), ODS 3 (Salud y bienestar) y ODS 4 (Educación de calidad). El modelo predice la etiqueta de la opinión. <br><br> **Resultado del modelo:** etiqueta de clasificación correspondiente al ODS (1, 3 o 4) y la probabilidad asociada a cada clase. | Los resultados del modelo se convierten en decisiones procesables al clasificar automáticamente las opiniones en ODS específicos, lo que permite al usuario final priorizar recursos, diseñar políticas focalizadas y monitorear tendencias de manera rápida y basada en evidencia. | **Beneficiario final:** Fondo de Población de las Naciones Unidas (UNFPA) en Colombia. <br><br> **Problemas abordados:** dificultad para procesar grandes volúmenes de opiniones ciudadanas y necesidad de vincularlas con ODS para orientar decisiones de política pública. <br><br> **Riesgos:** la clasificación errónea de las opiniones podría llevar a malinterpretaciones o a sesgos si los datos no representan adecuadamente a toda la población. |

| **FUENTES DE DATOS** | **SIMULACIÓN DE IMPACTO** | **APRENDIZAJE (USO DEL MODELO)** |
|-----------------------|---------------------------|----------------------------------|
| **Bases de datos internas del proyecto:** conjunto de opiniones ciudadanas en formato tabular con los textos y sus etiquetas asociadas a los ODS. | Los costos/beneficios se reflejan en la asignación de recursos: una clasificación correcta permite orientar programas y políticas hacia el ODS adecuado (beneficio social y de gestión), mientras que una clasificación incorrecta puede causar mala asignación de recursos o desatención de un problema prioritario. <br><br> **Criterios de éxito:** mantener un F1-macro alto y estable con un desempeño balanceado entre clases. <br><br> **Restricciones de equidad:** posibles sesgos si hay categorías subrepresentadas, lo que obliga a monitorear y aplicar técnicas de balance. | El modelo está pensado principalmente para un **uso por lotes**, dado que los datos se recopilan periódicamente y luego se procesan en conjunto. <br><br> No obstante, puede escalar a **tiempo real** si se implementa en una plataforma digital de participación ciudadana, permitiendo clasificar cada nueva opinión al momento de recibirse. |

| **CONSTRUCCIÓN DEL MODELO** | **INGENIERÍA DE CARACTERÍSTICAS** |
|------------------------------|-----------------------------------|
| Se implementaron tres modelos de clasificación (Naive Bayes, LinearSVC con TF-IDF y un tercer modelo comparativo), con el fin de seleccionar el de mejor desempeño. Estos modelos se actualizarán periódicamente con nuevos datos, idealmente de forma anual o semestral, para mantenerlos alineados con los cambios en el lenguaje ciudadano. El tiempo estimado para su generación, incluyendo ingeniería de características, entrenamiento, validación y evaluación comparativa, es de unas horas a pocos días. | El modelo utiliza como variable principal el **contenido textual** de las opiniones ciudadanas. Se aplicaron transformaciones de preprocesamiento de lenguaje natural: limpieza básica (eliminación de mayúsculas, acentos y caracteres especiales), normalización y tokenización. <br><br> En el modelo de Naive Bayes, los textos se transformaron en vectores numéricos mediante **TF-IDF**, capturando la importancia relativa de cada palabra o combinación de palabras (unigramas y bigramas). |


  

