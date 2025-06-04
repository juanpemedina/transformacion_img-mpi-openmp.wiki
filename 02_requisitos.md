## Requisitos de Hardware
Cada uno de los tres nodos del clúster debe cumplir con características mínimas que aseguren un rendimiento aceptable durante la ejecución del procesamiento de imágenes:

### Especificaciones mínimas por equipo:(VER QUE TAN REAL)
* Procesador: Intel Core i5 de 4 núcleos o superior / AMD Ryzen equivalente
* RAM: 8 GB mínimo
* Almacenamiento: 20 GB libres
* Red: Conectividad Ethernet

### Equipos utilizados en el proyecto: (REMPLAZAR POR DATOS REALES)
1. **Equipo 1 (Master):** Lenovo ThinkStation P3 Tiny, Intel Core i7-14700, 16GB RAM
2. **Equipo 2 (Nodo 2):** Lanix Titan Mini, Intel Core i3-1215U, 16GB RAM
3. **Equipo 3 (Nodo 3):** Xtreme PC Gaming, AMD Ryzen 5 8500G, 32GB RAM

## Requisitos de Software

### Sistema Operativo
* Ubuntu 22.04 LTS o compatible (preferible en todos los nodos para compatibilidad de librerías)

### Librerías y herramientas necesarias
* **MPICH**: Implementación de MPI para ejecutar procesos distribuidos
  * Instalación: `sudo apt install mpich`
* **GCC y OpenMP**: Compilador de C con soporte para multithreading
  * Instalación: `sudo apt install build-essential`
* **Python 3**: Para la GUI (si se usa el frontend) ************************ 
* **Qt Designer**: Herramienta visual para diseñar la interfaz gráfica *******************
* **OpenSSH**: Para la conexión remota entre nodos via `mpiexec -hosts`

### Dependencias Python para la GUI
```bash
pip install PyQt5
```

## Configuración de Red
Para ejecutar MPI entre los nodos, estos deben estar conectados mediante una red estable y deben:
* Compartir un mismo segmento de red
* Tener configurado `~/.ssh/config` para acceso sin contraseña
* Tener habilitado el demonio SSH (`sudo systemctl status ssh`)

### Ejemplo de hosts configurados
Archivo `/etc/hosts`:
Donde -> pc1 es el maestro
      -> pc2 es el nodo 2
      -> pc2 es el nodo 3
```
192.168.1.11 pc1
192.168.1.10 pc2
192.168.1.12 pc3
```
---