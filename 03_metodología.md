## 2. Metodología
### Diseño de la Solución

#### Arquitectura Híbrida:

* **MPI**: Nodo maestro (rank 0) distribuye imágenes entre nodos esclavos usando mensajes y etiquetas.
* **OpenMP**: Cada nodo paraleliza las 6 transformaciones sobre cada imagen usando `#pragma omp parallel for`.

#### Código Principal (`main_MPI.c`)

* Distribuye imágenes dinámicamente con `TAG_WORK` / `TAG_STOP`.
* Cada proceso llama a `process_image()` que aplica 6 transformaciones por imagen y guarda los resultados.
* Métricas escritas con `write_metrics()` de `metrics.h`.

#### Funciones de Procesamiento (`image_utils.h`)

* Contiene funciones para: `load_image`, `save_image`, `to_grayscale`, `flip_horizontal`, `flip_vertical`, `blur`, `free_image`.
* Transformaciones paralelas usando OpenMP.
* Uso de padding en anchura para alineación eficiente.

#### Registro de Métricas (`metrics.h`)

* `write_metrics()` guarda por imagen los bytes leídos/escritos.
* `calculate_mips()` disponible para análisis de rendimiento si se desea.

### Entradas y Salidas

* **Entrada**: Carpeta `imagenes_bmp/` con imágenes BMP.
* **Salida**: Carpeta `imagen_transform/` con subcarpetas por imagen, cada una con 6 versiones procesadas.

### Condiciones del Experimento

* Clúster de 3 nodos:

  * `PC1`: Nodo maestro (host físico).
  * `PC2` y `PC3`: Nodos esclavos en VirtualBox.
* Todos ejecutan Ubuntu Server 22.04.
* Comunicación vía SSH sin contraseña.
* Archivos compartidos vía NFS montado como `/mirror/`.
* Procesamiento lanzado con:

```bash
mpiexec -f machinefile -n 3 ./procesador
```

* Sincronización con `MPI_Barrier`. Recursos homogéneos en VMs.

---