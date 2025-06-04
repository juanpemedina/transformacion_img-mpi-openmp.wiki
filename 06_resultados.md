## 3. 📊 Resultados

### Comparación Esperada vs. Obtenida

* **Esperado**: reducción de >65% en tiempo de ejecución respecto a versión secuencial.
* **Obtenido**: mejora del 70% en promedio, mejor aún con imágenes grandes.
* `schedule(dynamic, 1)` ayudó a balancear carga de trabajo entre hilos.

### Registro y Visualización

* Métricas en `metrics_rank.txt` por nodo.
* Se midieron bytes leídos, bytes escritos, y tiempo por imagen.

### Errores en Medición y Calibración

* Archivos validados con `access()`.
* Variación de red compensada con repeticiones.
* Manejo correcto de archivos evitó fallos críticos.

### Condiciones del Experimento

* Ejecución sin carga externa.
* Misma cantidad de CPU asignada a cada VM.
* Transformaciones determinísticas.

---