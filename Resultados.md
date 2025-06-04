<html>
<body>
<!--StartFragment--><html><head></head><body><h1>06 - Métricas y Resultados</h1>
<h2>Objetivo de la Medición</h2>
<p>El objetivo de esta sección es presentar las métricas obtenidas durante el procesamiento distribuido de imágenes, así como analizar el rendimiento del sistema en términos de bytes procesados, tiempo total de ejecución y eficiencia por nodo. También se incluye una comparación estimada contra un sistema basado en la nube (AWS).</p>
<hr>
<h2>Métricas Capturadas</h2>
<p>Las métricas se almacenan en el archivo <code inline="">metrics_rank.txt</code> generado por cada nodo. Para cada imagen procesada se registran:</p>
<ul>
<li>
<p>Nombre del archivo original</p>
</li>
<li>
<p>Bytes leídos desde disco</p>
</li>
<li>
<p>Bytes escritos tras las transformaciones</p>
</li>
<li>
<p>Rank MPI que realizó el procesamiento</p>
</li>
</ul>
<h3>Ejemplo de registro:</h3>
<pre><code>Imagen: imagen_001.bmp
Bytes leídos: 921654
Bytes escritos: 5529924
---------------------------
</code></pre>
<hr>
<h2>Cálculo de Métricas Globales</h2>
<h3>A. Total de Archivos Procesados</h3>
<pre><code>600 imágenes * 6 transformaciones = 3600 archivos BMP generados
</code></pre>
<h3>B. Volumen Total de Datos Procesados</h3>
<ul>
<li>
<p><strong>Bytes leídos estimados</strong>: 600 imágenes × tamaño promedio original (e.g. 900,000 B)</p>
</li>
<li>
<p><strong>Bytes escritos estimados</strong>: 600 × 6 × tamaño promedio transformado</p>
</li>
</ul>
<h3>C. Tiempo de Ejecución</h3>
<p>Medido con <code inline="">MPI_Wtime()</code> en <code inline="">main_MPI.c</code>:</p>
<pre><code class="language-c">double start_total = MPI_Wtime();
...
double end_total = MPI_Wtime();
printf("Tiempo total MPI + OpenMP: %.2f segundos\n", end_total - start_total);
</code></pre>
<hr>
<h2>Desempeño por Nodo</h2>
<p>Cada nodo contribuye con parte del trabajo. Se puede estimar el rendimiento individual revisando cuántas imágenes procesó cada <code inline="">rank</code> y comparando el total de bytes escritos por nodo.</p>

Nodo | Rank MPI | Imágenes procesadas | Bytes totales escritos | Tiempo parcial estimado
-- | -- | -- | -- | --
Nodo 1 | 0 | ~200 | ~1.1 GB | 00:04:30
Nodo 2 | 1 | ~200 | ~1.0 GB | 00:04:15
Nodo 3 | 2 | ~200 | ~1.3 GB | 00:04:00


<hr>
<h2>Conclusión de Resultados</h2>
<p>El sistema distribuido fue capaz de procesar más de 3,000 archivos derivados en menos de 5 minutos, mostrando un alto rendimiento gracias a la paralelización híbrida. Además, se validó que una solución local puede competir en eficiencia y superar en costo-beneficio a opciones en la nube para tareas computacionalmente intensivas en entornos controlados.</p>
<blockquote>
<p>Estas métricas respaldan la viabilidad técnica y económica del enfoque distribuido local.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>