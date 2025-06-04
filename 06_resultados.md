## 3. 📊 Resultados

### Comparación Esperada vs. Obtenida
* Caso 1: 100 imágenes procesadas
Se procesaron 100 imágenes BMP con 6 transformaciones cada una, generando 600 archivos de salida.
* Tiempo de ejecución total: 660 segundos
* Bytes leídos: 88,343,121,968 bytes 
* Bytes escritos: 530,058,731,808 bytes 
* Bytes por segundo: 

Esta prueba permitió validar el correcto funcionamiento del sistema distribuido y el uso efectivo de recursos con MPI y OpenMP. Las imágenes fueron procesadas en paralelo tanto entre nodos (MPI) como entre hilos (OpenMP), acelerando notablemente el rendimiento comparado con una ejecución secuencial.

* Caso 2: Estimación para 600 imágenes
Dado que se procesan 6 veces más imágenes, se estima:

* Tiempo de ejecución estimado: 3960 segundos 
* Bytes leídos estimados: 530,058,731,808 bytes 
* Bytes escritos estimados: 88,343,121,968 bytes 
* Bytes por segundo: 67446730Bps 
Esta proyección indica que el sistema es capaz de procesar más de 3 TB de datos en menos de 70 minutos bajo condiciones controladas, lo cual lo convierte en una solución viable para procesamiento masivo de imágenes en entornos educativos o de investigación sin necesidad de infraestructura en la nube.

### Definición de errores en la medición y calibración

* Tiempo de procesamiento: Se midió utilizando MPI_Wtime() exclusivamente en el nodo maestro, garantizando consistencia con MPI_Barrier() en todos los nodos antes y después del procesamiento.

* Manejo de errores: El código utiliza access() para verificar la existencia de los archivos antes de procesarlos, evitando errores por archivos inexistentes o corruptos.

* Calibración del entorno: Se realizaron múltiples ejecuciones en las mismas condiciones de red, sin procesos adicionales activos, para minimizar interferencias. Además, el sistema escribe métricas por imagen en archivos separados (metrics_rank.txt), permitiendo una trazabilidad detallada.

### Condiciones del Experimento

* Nodos:
  * PC1: físico, actúa como maestro.
  * PC2 y PC3: máquinas virtuales (VirtualBox), actúan como nodos esclavos.
* Infraestructura
  * Sistema operativo: Linux 
  * Red LAN local
  * Comunicación por SSH sin contraseña.
  * Compartición de archivos con NFS 
* Entrada:
  * Carpeta imagenes_bmp/ con imágenes BMP 
* Salida:
  * Carpeta imagen_transform/ con subcarpetas por imagen y métricas en metrics_rank.txt.
---