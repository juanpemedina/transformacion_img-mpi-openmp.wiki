# 07 - Conclusiones

## Elementos importantes para la obtención de los resultados

Los resultados obtenidos demuestran que la implementación de un sistema distribuido con paralelización híbrida (MPI + OpenMP) es altamente efectiva para procesar grandes volúmenes de datos. Los elementos más relevantes que contribuyeron al éxito del sistema son:
* Distribución dinámica del trabajo con MPI, que balanceó la carga entre nodos y evitó la ociosidad de recursos.
* Paralelismo interno con OpenMP, que permitió ejecutar múltiples transformaciones simultáneamente dentro de cada nodo.
* Estructura modular y optimizada del código, que facilitó la lectura, transformación y guardado eficiente de imágenes en memoria.
* Uso de NFS para compartir datos entre nodos, reduciendo la redundancia y asegurando acceso uniforme a los archivos.
* Medición precisa de rendimiento mediante metrics_rank.txt y MPI_Wtime().
Estos factores combinados lograron que el sistema procesara más de 88 GB de entrada y generara casi 500 GB de salida en 660 segundos (para 100 imágenes), proyectando más de 3 TB de datos procesados en 3960 segundos para 600 imágenes.


### Qué se puede modificar o mejorar según los datos del experimento:
A partir del comportamiento observado en los resultados y el entorno de ejecución, se identifican oportunidades de mejora que podrían incrementar aún más el rendimiento y eficiencia del sistema:

* Ajuste de la estrategia de programación en OpenMP: probar schedule(guided) o schedule(auto) para distribuciones de carga más heterogéneas.
* Uso de compresión de salida o reducción del número de transformaciones, si se prioriza almacenamiento por encima de procesamiento completo.
* Incorporar una política de tolerancia a fallos: permitir que nodos se recuperen de caídas parciales sin abortar todo el procesamiento.
* Automatizar la gestión de NFS y SSH para evitar fallos en el montaje o comunicación durante el despliegue.
* Monitoreo en tiempo real mediante la GUI para detectar cuellos de botella y redistribuir trabajo si es necesario.
* Escalar a más nodos físicos o virtuales, lo que permitiría reducir el tiempo total de procesamiento incluso para cargas mayores a 600 imágenes.
