## Contexto del Proyecto
La demanda de procesamientos masivo de datos, ha motivado el desarrollo de sistemas distribuidos que aprovechan múltiples equipos conectados mediante una red para ejecutar tareas de alto rendimiento. Debido a esto, surge este proyecto como parte de la evaluación final del curso TC3003 - Implementación de redes de área amplia y servicios distribuidos en el Tecnológico de Monterrey, con el objetivo de implementar un sistema distribuido que procese grandes volúmenes de imágenes de forma paralela.

## Objetivo General
Implementar un sistema distribuido con 3 computadoras conectadas en red que aplique 6 transformaciones distintas sobre 600 imágenes BMP, utilizando técnicas de paralelización híbrida con MPI y OpenMP

## Propósito
Este proyecto busca validar que una solución local bien diseñada puede ser eficiente, económica y escalable para aplicaciones específicas, como procesamiento de imágenes, visualización científica, o análisis de datos en instituciones educativas. En comparación a la infraestructura en la nube de AWS.

## Tecnologías/Herramientas Empleadas
* **Lenguaje C**: Por su eficiencia en procesamiento de bajo nivel y control de memoria.
* **MPI (Message Passing Interface)**: Para distribuir las imágenes entre los nodos de la red.
* **OpenMP**: Para paralelizar las transformaciones de imagen dentro de cada nodo.
* **Qt Designer + Python (GUI)**: Para ofrecer una interfaz visual amigable que facilite el uso del sistema. ###AGREGAR INFO GUI¨
* SSH (Secure Shell): Comunicación remota y segura entre los nodos, habilitando ejecución distribuida sin necesidad de contraseñas.
* NFS (Network File System): Compartición de archivos entre nodos mediante el montaje de un directorio común (/mirror/), evitando replicación de datos y facilitando la escritura de resultados.
* Linux en 3 nodos conectados por red local.
* VirtualBox: Utilizado para desplegar las máquinas virtuales que actúan como nodos esclavos (PC2 y PC3), en computadoras sin sistema operativo Linux.

# Elementos garantizan los resultados que se esperan obtener
# Alcance del Proyecto
* Procesamiento distribuido de 600 imágenes BMP con 6 transformaciones
  * Escala de grises
  * Espejo horizontal (con y sin gris)
  * Espejo vertical (con y sin gris)
  * Desenfoque con kernel de tamaño 55
* Almacenamiento de métricas detalladas (bytes procesados por imagen).
* Una GUI funcional.
* Comparativa de rendimiento y costo entre el sistema distribuido local y un equivalente en AWS.

## Resultados Esperados
* Reducción significativa del tiempo total de procesamiento en comparación con ejecución secuencial.
* Visualización clara de los resultados por imagen y por nodo.
* Validación de que un clúster local puede superar en costo-beneficio a opciones comerciales bajo ciertas condiciones (AWS).
---