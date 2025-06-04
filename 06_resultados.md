## 3. 📊 Resultados

### Comparación Esperada vs. Obtenida

El sistema fue evaluado inicialmente con 100 imágenes BMP, a las cuales se aplicaron 6 transformaciones por imagen, generando un total de 600 archivos de salida.

* Tiempo de ejecución total: 660 segundos
* Bytes leídos en total: 88,343,121,968 bytes (~82.3 GB)
* Bytes escritos en total: 530,058,731,808 bytes (~493.8 GB)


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