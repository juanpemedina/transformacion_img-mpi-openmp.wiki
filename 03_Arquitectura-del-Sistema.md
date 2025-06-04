# 03 - Arquitectura del Sistema

## Visión General

El sistema está diseñado como un entorno de procesamiento distribuido en red, en el cual tres nodos colaboran para transformar un conjunto masivo de imágenes BMP de forma eficiente. Utiliza paralelización a dos niveles:

* **Distribución entre nodos** mediante MPI
* **Procesamiento por hilos** en cada nodo con OpenMP

Esta arquitectura híbrida permite aprovechar al máximo los recursos de cómputo de cada equipo.

---

## Diagrama Lógico de Arquitectura

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│ Nodo 1      │       │ Nodo 2      │       │ Nodo 3      │
│ (Master)    │       │ (Worker)    │       │ (Worker)    │
│-------------│       │-------------│       │-------------│
│ MPI Rank 0  │◄─────►│ MPI Rank 1  │◄─────►│ MPI Rank 2  │
│ OpenMP x n  │       │ OpenMP x n  │       │ OpenMP x n  │
└─────────────┘       └─────────────┘       └─────────────┘
```

---

## Flujo de Ejecución

1. **Inicialización:**

   * Se lanza el programa `main_MPI.c` con `mpiexec -hosts`.
   * Cada nodo obtiene su `rank` y el total de procesos (`size`).

2. **Distribución de tareas:**

   * Se reparten las 600 imágenes entre los nodos de forma balanceada (ej. Rank 0 procesa 1, 4, 7...).

3. **Procesamiento paralelo local:**

   * Por cada imagen, se aplica un ciclo `#pragma omp parallel for` con 6 transformaciones distintas.
   * Cada transformación crea una copia de la imagen original.

4. **Almacenamiento de resultados:**

   * Se guardan las imágenes procesadas en subcarpetas bajo `imagen_transform/`.
   * Se registra en `metrics_rank.txt` la cantidad de bytes leídos y escritos.

5. **Finalización:**

   * Todos los nodos sincronizan con `MPI_Barrier()`.
   * El nodo maestro imprime el tiempo total de ejecución.

---

## Estructura del Código

```
proyecto/
├── main_MPI.c            # Lógica principal del clúster
├── image_utils.c/.h      # Funciones de procesamiento de imagen
├── metrics.c/.h          # Escritura de métricas
├── imagenes_bmp/         # Imágenes de entrada (600 archivos)
├── imagen_transform/     # Resultados organizados por imagen
└── metrics_rank.txt      # Archivo de salida con estadísticas
```

---

## Justificación de la Arquitectura

* **Escalabilidad:** Cada nuevo nodo puede asumir parte de la carga sin reestructurar el sistema.
* **Simplicidad:** Se basa en una distribución equitativa de tareas mediante el índice de imagen y el `rank` del proceso.
* **Modularidad:** Separación clara de responsabilidades en archivos `.c/.h`, lo que facilita mantenimiento y expansión.
* **Compatibilidad:** Funciona en sistemas Linux comunes, sin dependencias externas pesadas.

---

> Esta arquitectura permite balancear carga, reutilizar nodos heterogéneos y reducir tiempos de ejecución sin depender de infraestructura en la nube.
