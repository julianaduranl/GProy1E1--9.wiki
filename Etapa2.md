## Presentación:
-

## Video
-

## Roles, tareas y dedicación

## Trabajo en equipo

| Cargo              | Descripción                                                                 | Responsable   |
|--------------------|------------------------------------------------------------------------------|----------------|
| Líder del proyecto | Define los roles y la forma de trabajo del grupo. Coordina una lluvia de ideas sobre cómo abordar el proyecto. | Juliana Durán |
Ingeniero de Datos |  Es responsable de velar por la calidad del proceso de automatización relacionado con la construcción del modelo analítico | Juliana Duran |
Ingeniero de software diseño y resultados | Se encarga de liderar el diseño de la aplicación y de la generación del video con los resultados obtenidos.| Ana Cristina Rodriguez |
Ingeniero de software de desarrollo aplicación final | : Se encarga de gestionar el proceso de construcción de la aplicación.| Felipe Mesa

## Distribución de los 100 puntos

| Cargo              | Descripción                                                                 | Responsable   |
|--------------------|------------------------------------------------------------------------------|----------------|

### Juliana (Líder de proyecto y de datos)  
- **Rol**: Líder del proyecto y encargada del procesamiento, modelado y automatización de datos. Se responsabilizó por coordinar la integración entre la parte analítica (modelos de texto) y la primera parte de la parte de ingeniería (automatización y despliegue del pipeline mediante API REST).
- **Tareas realizadas**: Entre las tareas que realicé se encuentran la limpieza y organización de los datos, el entrenamiento y ajuste del modelo Naive Bayes con representación TF-IDF, y la generación de ejemplos sintéticos mediante técnicas de prompting para balancear las clases minoritarias. También empece construí un pipeline automatizado en scikit-learn, que incluye la preparación, el modelado y la evaluación, y lo integré con una API REST desarrollada en FastAPI.
- **Retos enfrentados**: Durante el proceso enfrenté varios retos. Uno de los principales fue el desbalance de clases en el dataset, ya que la clase minoritaria afectaba la precisión del modelo. Otro desafío importante fue optimizar la generación de datos sintéticos, buscando un equilibrio entre coherencia y diversidad en las respuestas del modelo de lenguaje.
- **Solución**: Para superar estos retos, apliqué prompting controlado con diferentes temperaturas y formatos para generar ejemplos sintéticos de buena calidad.

---

### Ana Cristina (Líder de Negocio)
- **Rol**: 
- **Tareas realizadas**: 
- **Retos enfrentados**: 
- **Solución**: 

---

### Felipe (Líder de Datos y de Analítica)
- **Rol**: 
- **Tareas realizadas**: 
- **Retos enfrentados**: 
- **Solución**:  

## Uso de ChatGPT en el proyecto  
- ChatGPT nos sirvió como apoyo para resolver dudas técnicas.
- También nos ayudó a revisar el código y a estructurar mejor la documentación y los procesos del modelo.

---

## Distribución de puntos (100 total)  
- **Juliana (líder de proyecto y datos): 33 puntos**
- **Ana Cristina (líder de analítica): 33 puntos** 
- **Felipe (líder de negocio): 33 puntos** 
---

## Puntos a mejorar para la siguiente entrega  

Uno de los principales puntos a mejorar es seguir optimizando la calidad de los datos sintéticos generados, buscando que las nuevas instancias sean más variadas y realistas sin perder coherencia con las clases originales. También sería útil probar otros modelos de clasificación o incorporar técnicas más avanzadas, como redes neuronales o modelos basados en transformadores, para comparar su desempeño con el modelo actual.
Otro aspecto importante es fortalecer la validación del modelo después del reentrenamiento, usando métricas más detalladas o validación cruzada, de modo que los resultados reflejen mejor la capacidad de generalización. Finalmente, se podría mejorar la API agregando control de versiones para los modelos entrenados y una interfaz más amigable para interactuar con las predicciones y los procesos de actualización.
---



  

