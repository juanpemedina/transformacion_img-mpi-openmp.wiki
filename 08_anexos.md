# 08 - Anexos

## 📁 Estructura del Proyecto

```
proyecto/
├── main_MPI.c               # Lógica principal MPI + OpenMP
├── image_utils.c / .h       # Funciones para manipulación de imágenes
├── metrics.c / .h           # Registro de métricas por imagen
├── imagenes_bmp/            # Carpeta con imágenes de entrada (BMP)
├── imagen_transform/        # Carpeta con resultados generados
│   └── img_001/             # Subcarpetas por imagen
│       └── imagen_001_gray.bmp, etc.
├── metrics_rank.txt         # Métricas globales generadas por nodos
├── gui/
│   ├── gui.ui               # Diseño en Qt Designer
│   ├── gui.py               # Código funcional de la GUI en Python
│   └── logo.png             # Imagen decorativa (opcional)
└── wiki/
    ├── index.md             # Página principal
    ├── 01_introduccion.md
    ├── 02_requisitos.md
    ├── 03_arquitectura.md
    ├── 04_procesamiento.md
    ├── 05_gui.md
    ├── 06_metricas.md
    ├── 07_conclusiones.md
    └── 08_anexos.md
```

---

## 🛠️ Comandos de Compilación y Ejecución

### Compilación

```bash
gcc -fopenmp main_MPI.c image_utils.c metrics.c -o main -lmpi
```

### Ejecución en clúster (3 nodos)

```bash
mpiexec -hosts pc1,pc2,pc3 -np 3 ./main
```

### Ejecución desde GUI (Python)

```python
subprocess.run(["mpiexec", "-hosts", "pc1,pc2,pc3", "-np", "3", "./main"])
```

---

## 🔍 Formato de Nombres de Archivos Generados

Cada imagen de entrada genera 6 versiones con sufijos:

* `imagen_001_gray.bmp`
* `imagen_001_gray_hmirror.bmp`
* `imagen_001_gray_vmirror.bmp`
* `imagen_001_col_hmirror.bmp`
* `imagen_001_col_vmirror.bmp`
* `imagen_001_blur_55.bmp`

---

## 📚 Referencias

* Tanenbaum, A. & Van Steen, M. (2006). *Sistemas distribuidos: principios y paradigmas*. Pearson.
* Chapman, B., Jost, G., & Van der Pas, R. (2007). *Using OpenMP*. MIT Press.
* Stallings, W. (2005). *Computer organization and architecture*. Macmillan.
* Guía MPICH: [https://help.ubuntu.com/community/MpichCluster](https://help.ubuntu.com/community/MpichCluster)
* Qt Designer: [https://build-system.fman.io/qt-designer-download](https://build-system.fman.io/qt-designer-download)
* Calculadora AWS: [https://calculator.aws/#/](https://calculator.aws/#/)

---

> Este anexo reúne recursos técnicos esenciales para reproducir, compilar y ejecutar el sistema en diferentes entornos.
