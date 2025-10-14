## Video

<iframe width="560" height="315" src="https://www.youtube.com/embed/CpAYBjVej_8?si=DxXqo1WvMDMlXII1" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


(Has clic en la imagen del video para visualizarlo.)

## Roles, tareas y dedicación

## Trabajo en equipo

| Cargo              | Descripción                                                                 | Responsable   |
|--------------------|------------------------------------------------------------------------------|----------------|
| Líder del proyecto | Define los roles y la forma de trabajo del grupo. Coordina una lluvia de ideas sobre cómo abordar el proyecto. | Juliana Durán |
Ingeniero de Datos |  Es responsable de velar por la calidad del proceso de automatización relacionado con la construcción del modelo analítico | Juliana Duran |
Ingeniero de software diseño y resultados | Se encarga de liderar el diseño de la aplicación y de la generación del video con los resultados obtenidos.| Felipe Mesa |
Ingeniero de software de desarrollo aplicación final | Se encarga de gestionar el proceso de construcción de la aplicación.| Ana Cristina Rodriguez


### Juliana (Líder de proyecto y de datos)  
- **Rol**: Líder del proyecto y encargada del procesamiento, modelado y automatización de datos. Se responsabilizó por coordinar la integración entre la parte analítica (modelos de texto) y la primera parte de la parte de ingeniería (automatización y despliegue del pipeline mediante API REST).
- **Tareas realizadas**: Entre las tareas que realicé se encuentran la limpieza y organización de los datos, el entrenamiento y ajuste del modelo Naive Bayes con representación TF-IDF, y la generación de ejemplos sintéticos mediante técnicas de prompting para balancear las clases minoritarias. También empece construí un pipeline automatizado en scikit-learn, que incluye la preparación, el modelado y la evaluación, y lo integré con una API REST desarrollada en FastAPI.
- **Retos enfrentados**: Durante el proceso enfrenté varios retos. Uno de los principales fue el desbalance de clases en el dataset, ya que la clase minoritaria afectaba la precisión del modelo. Otro desafío importante fue optimizar la generación de datos sintéticos, buscando un equilibrio entre coherencia y diversidad en las respuestas del modelo de lenguaje.
- **Solución**: Para superar estos retos, apliqué prompting controlado con diferentes temperaturas y formatos para generar ejemplos sintéticos de buena calidad.

---

### Ana Cristina (Ingeniero de software de desarrollo aplicación final)
- **Rol**: Responsable de implementar, integrar y desplegar la aplicación final web, garantizando la comunicación correcta entre el frontend, la API REST y el modelo analítico.
- **Tareas realizadas**: 
* Implementar el frontend 
* Conectar la interfaz con API REST.
* Asegurar el manejo correcto de respuestas 
* Ejecutar pruebas funcionales e integrar los componentes del sistema.
* Documentar el código final.
- **Retos enfrentados**: Problemas al conectar la interfaz de usuario con la API REST del modelo
- **Solución**: 

---

### Felipe (Ingeniero de software responsable del diseño de la aplicación y resultados)
- **Rol**: Encargado de diseñar la estructura, flujo de interacción y visualización de resultados de la aplicación. Define la experiencia del usuario y cómo se presentarán las salidas del modelo analítico dentro del contexto organizacional. Asimismo, verificar los resultados finales de la aplicación y su despliegue correcto. 
- **Tareas realizadas**: 
* Diseñar la interfaz de usuario considerando claridad, usabilidad y accesibilidad.
* Definir la manera de visualizar los resultados (ODS, métricas, probabilidades).
* Coordinar con el ingeniero de datos para entender la estructura del modelo y sus salidas.
* Apoyar la creación del video de resultados y la documentación de uso.
- **Retos enfrentados**: 
- **Solución**:  

## Uso de ChatGPT en el proyecto  
- ChatGPT nos sirvió como apoyo para resolver dudas técnicas.
- También nos ayudó a revisar el código y a estructurar mejor la documentación y los procesos del modelo.

---

## Distribución de puntos (100 total)  
- **Juliana (líder de proyecto y datos): 33 puntos**
- **Ana Cristina (Ingeniero de software de desarrollo aplicación final): 33 puntos** 
- **Felipe (Ingeniero de software responsable del diseño de la aplicación y resultados): 33 puntos** 
---

## Puntos a mejorar para la siguiente entrega  

* Uno de los principales puntos a mejorar es seguir optimizando la calidad de los datos sintéticos generados, buscando que las nuevas instancias sean más variadas y realistas sin perder coherencia con las clases originales. También sería útil probar otros modelos de clasificación o incorporar técnicas más avanzadas, como redes neuronales o modelos basados en transformadores, para comparar su desempeño con el modelo actual.
* Otro aspecto importante es fortalecer la validación del modelo después del reentrenamiento, usando métricas más detalladas o validación cruzada, de modo que los resultados reflejen mejor la capacidad de generalización. Finalmente, se podría mejorar la API agregando control de versiones para los modelos entrenados y una interfaz más amigable para interactuar con las predicciones y los procesos de actualización.



  

