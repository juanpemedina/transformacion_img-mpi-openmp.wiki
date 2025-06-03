# 01 - Introducción

## Contexto del Proyecto

La creciente demanda de procesamiento masivo de datos, especialmente en tareas multimedia, ha motivado el desarrollo de sistemas distribuidos que aprovechan múltiples equipos conectados en red para ejecutar tareas de alto rendimiento. En este contexto, surge este proyecto como parte de la evaluación final del curso TC3003, con el objetivo de implementar un sistema distribuido que procese grandes volúmenes de imágenes de forma paralela.

## Objetivo General

Demostrar el poder de procesamiento de una red de tres equipos heterogéneos mediante la implementación de un clúster distribuido que realice transformaciones sobre 600 imágenes BMP de gran tamaño utilizando técnicas de paralelización híbrida con MPI y OpenMP.

## Motivación

Empresas con recursos limitados pueden no tener acceso a infraestructura en la nube como AWS, por lo que este proyecto busca validar que una solución local bien diseñada puede ser eficiente, económica y escalable para aplicaciones específicas, como procesamiento de imágenes, visualización científica, o análisis de datos en instituciones educativas.

## Tecnologías Empleadas

* **Lenguaje C**: Por su eficiencia en procesamiento de bajo nivel y control de memoria.
* **MPI (Message Passing Interface)**: Para distribuir las imágenes entre los nodos de la red.
* **OpenMP**: Para paralelizar las transformaciones de imagen dentro de cada nodo.
* **Qt Designer + Python (GUI)**: Para ofrecer una interfaz visual amigable que facilite el uso del sistema.

## Alcance del Proyecto

* Procesamiento de 600 imágenes BMP con 6 transformaciones distintas.
* Almacenamiento de métricas detalladas (bytes procesados por imagen).
* Implementación de una GUI funcional.
* Comparativa de rendimiento y costo entre el sistema distribuido local y un equivalente en AWS.

## Resultados Esperados

* Reducción significativa del tiempo total de procesamiento en comparación con ejecución secuencial.
* Visualización clara de los resultados por imagen y por nodo.
* Validación de que un clúster local puede superar en costo-beneficio a opciones comerciales bajo ciertas condiciones.

---

> Esta wiki documenta de forma detallada cada componente, implementación, resultado y conclusión del sistema distribuido desarrollado.
