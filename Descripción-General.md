# Descripción General
Este proyecto tiene como objetivo evaluar el poder de procesamiento de tres equipos conectados en red mediante la implementación de un sistema distribuido para el procesamiento masivo de imágenes BMP. Se procesan 600 imágenes de gran formato aplicando transformaciones como:
* Escala de grises
* Espejado horizontal y vertical (en color y en grises)
* Desenfoque con kernel de tamaño 55

Se emplea:
* MPI para distribución del trabajo entre equipos.
* OpenMP para paralelismo a nivel de hilo por imagen.
* C como lenguaje base para implementar las transformaciones.
* ++++++ para la interfaz gráfica.
Los resultados incluyen mediciones de rendimiento, volumen de datos procesados y una comparativa de costos contra soluciones en la nube como AWS.

# Metodología
## Diseño de la Solución
La implementación se divide en tres componentes principales:
### 1.  Programa principal (main_MPI.c)
### 2.  Librería de procesamiento de imagen (image_utils.h)
### 3.  Módulo de métricas (metrics.h)


