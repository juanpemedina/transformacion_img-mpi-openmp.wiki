<html>
<body>
<!--StartFragment--><html><head></head><body><h1>04 - Procesamiento de Imágenes</h1>
<h2>Objetivo del Módulo</h2>
<p>Realizar seis transformaciones por cada una de las 600 imágenes BMP proporcionadas, usando paralelización interna por hilos con OpenMP para acelerar cada operación. El procesamiento se realiza en formato RGB sin perder calidad.</p>
<hr>
<h2>Transformaciones Aplicadas</h2>

Nº | Transformación | Descripción
-- | -- | --
1 | Escala de grises | Conversión RGB → gris usando fórmula 0.21R + 0.72G + 0.07B
2 | Grises + espejo horizontal | Aplica escala de grises y luego invierte horizontalmente la imagen
3 | Grises + espejo vertical | Aplica escala de grises y luego invierte verticalmente la imagen
4 | Espejo horizontal a color | Reflejo horizontal sin alterar los valores de color
5 | Espejo vertical a color | Reflejo vertical sin alterar los valores de color
6 | Desenfoque con kernel de 55 | Aplica desenfoque por promedio bidimensional de vecinos


<hr>
<h2>Funciones Involucradas</h2>
<p>Las funciones se implementan en <code inline="">image_utils.c</code> y se declaran en <code inline="">image_utils.h</code>:</p>
<h3>Estructura principal:</h3>
<pre><code class="language-c">struct Image {
    int width;
    int height;
    int size;
    unsigned char *data;
};
</code></pre>
<h3>Funciones de carga y copia</h3>
<ul>
<li>
<p><code inline="">load_image(const char *filepath)</code>: Lee la cabecera BMP y carga los píxeles.</p>
</li>
<li>
<p><code inline="">duplicate_image(const Image *img)</code>: Crea una copia de la imagen para aplicar transformaciones sin modificar el original.</p>
</li>
</ul>
<h3>Transformaciones:</h3>
<ul>
<li>
<p><code inline="">to_grayscale(Image *img)</code>: Convierte cada píxel a escala de grises.</p>
</li>
<li>
<p><code inline="">flip_horizontal(Image *img)</code>: Intercambia columnas izquierda ↔ derecha por fila.</p>
</li>
<li>
<p><code inline="">flip_vertical(Image *img)</code>: Intercambia filas superior ↔ inferior.</p>
</li>
<li>
<p><code inline="">blur(Image *img, int kernel_size)</code>: Aplica filtro promedio horizontal y luego vertical.</p>
</li>
</ul>
<h3>Guardado y liberación:</h3>
<ul>
<li>
<p><code inline="">save_image(const char *filename, Image *img, unsigned char *header)</code>: Escribe cabecera y píxeles en nuevo archivo BMP.</p>
</li>
<li>
<p><code inline="">free_image(Image *img)</code>: Libera memoria asociada a una imagen.</p>
</li>
</ul>
<hr>
<h2>Ejemplo de Ejecución por Imagen</h2>
<p>Cada imagen se procesa con 6 hilos distintos:</p>
<pre><code class="language-c">#pragma omp parallel for schedule(dynamic, 1)
for (int t = 0; t &lt; 6; t++) {
    struct Image temp = duplicate_image(&amp;img);
    switch (t) {
        case 0: to_grayscale(&amp;temp); break;
        case 1: to_grayscale(&amp;temp); flip_horizontal(&amp;temp); break;
        case 2: to_grayscale(&amp;temp); flip_vertical(&amp;temp); break;
        case 3: flip_horizontal(&amp;temp); break;
        case 4: flip_vertical(&amp;temp); break;
        case 5: blur(&amp;temp, 55); break;
    }
    save_image(filename, &amp;temp, header);
    free_image(&amp;temp);
}
</code></pre>
<hr>
<h2>Optimización con OpenMP</h2>
<p>Cada transformación está paralelizada internamente:</p>
<ul>
<li>
<p><code inline="">#pragma omp parallel for collapse(2)</code>: para recorrer píxeles en bucles anidados (y, x).</p>
</li>
<li>
<p>Se evita el acceso concurrente a memoria compartida.</p>
</li>
<li>
<p>Se usa <code inline="">memcpy</code> para acelerar copias en desenfoque vertical y horizontal.</p>
</li>
</ul>
<hr>
<blockquote>
<p>Este módulo permite transformar masivamente imágenes con eficiencia, manteniendo modularidad y claridad en el código.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>