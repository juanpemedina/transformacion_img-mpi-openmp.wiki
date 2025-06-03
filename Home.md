# 📘 Wiki del Proyecto: Procesamiento Distribuido de Imágenes con MPI y OpenMP

## 📊 Introducción

Este proyecto implementa un sistema distribuido que procesa masivamente imágenes BMP en una red de tres equipos, utilizando técnicas de paralelización híbrida con MPI y OpenMP. Se procesan 600 imágenes aplicando transformaciones visuales como escala de grises, espejado y desenfoque.

## 🔧 Arquitectura y Diseño

### Estructura de Código

- `main_MPI.c`: programa principal que coordina el uso de MPI y OpenMP.
- `image_utils.c/h`: funciones para manipular imágenes (cargar, transformar, guardar).
- `metrics.c/h`: funciones para generar métricas de procesamiento.
- Carpeta `imagenes_bmp/`: contiene imágenes BMP de entrada.
- Carpeta `imagen_transform/`: contiene los resultados generados (6 por imagen).

### Transformaciones aplicadas

Cada imagen se transforma en 6 variantes:
1. Escala de grises
2. Escala de grises + espejo horizontal
3. Escala de grises + espejo vertical
4. Espejo horizontal en color
5. Espejo vertical en color
6. Desenfoque (kernel 55)

### Flujo de procesamiento

1. MPI distribuye imágenes entre nodos.
2. Cada nodo ejecuta 6 transformaciones en paralelo con OpenMP.
3. Se guardan resultados con nombres indicativos.
4. Se genera `metrics_rank.txt` con datos de bytes procesados.

## 🧪 Resultados

- 600 imágenes procesadas
- 3600 archivos generados
- Uso de OpenMP con `omp_get_max_threads()`
- Sincronización de nodos con `MPI_Barrier()`
- Comparación de rendimiento contra instancias de AWS EC2

## 🔄 Conclusiones

- El uso conjunto de MPI y OpenMP permite una paralelización efectiva.
- Se redujo el tiempo de procesamiento y se mejoró el balanceo de carga.
- El sistema distribuido local resultó más económico que AWS para cargas constantes.

## 🖥️ Interfaz Gráfica

Incluye:
- Selector de carpeta de entrada
- Visualización de carpeta de salida
- Barra de progreso
- Resumen de métricas y créditos del equipo

## 📂 Repositorio

- Código fuente (`.c`, `.h`)
- Carpeta `imagenes_bmp/` (o generador de imágenes de prueba)
- Carpeta `imagen_transform/` con resultados
- `metrics_rank.txt`
- `gui/` con interfaz Qt
- Este `wiki/index.md`

> **Autores:** [Nombres del equipo]  
> **Curso:** TC3003  
> **Institución:** Tecnológico de Monterrey, Campus Puebla
