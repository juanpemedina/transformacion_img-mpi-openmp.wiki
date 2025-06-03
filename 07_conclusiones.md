# 07 - Conclusiones y Propuestas de Mejora

## Conclusiones Generales

Este proyecto demostró que es posible implementar un sistema distribuido eficiente para el procesamiento masivo de imágenes utilizando una red local de tres equipos heterogéneos. A través del uso conjunto de MPI y OpenMP, se logró una paralelización efectiva a nivel de nodo y de hilo, lo que redujo considerablemente el tiempo de procesamiento total.

### Puntos Destacados:

* La arquitectura híbrida permitió aprovechar todos los recursos disponibles en cada equipo.
* La estructura modular del código facilitó su extensión, mantenimiento y depuración.
* Las métricas recopiladas confirmaron un procesamiento superior al millón de bytes por segundo por nodo.
* La interfaz gráfica (GUI) simplificó la interacción con el sistema, haciéndolo accesible para usuarios no técnicos.
* El análisis comparativo con AWS mostró que el sistema local, en este escenario específico, es más económico a largo plazo.

---

## Aprendizajes Clave

* La correcta sincronización y balanceo de carga entre procesos es fundamental en sistemas distribuidos.
* El uso de `#pragma omp parallel for` con estrategias como `schedule(dynamic)` puede marcar una diferencia significativa en la eficiencia del procesamiento local.
* La medición precisa del rendimiento (tiempo, bytes, uso de recursos) permite tomar decisiones fundamentadas sobre escalabilidad y costo-beneficio.

---

## Propuestas de Mejora

1. **Aumento de Escalabilidad**

   * Permitir la detección dinámica del número de nodos disponibles para procesar imágenes de forma aún más balanceada.

2. **Control de fallos y tolerancia**

   * Incluir verificación de estado de cada nodo y reintentos automáticos ante fallos de procesamiento o conexión.

3. **Monitoreo en tiempo real**

   * Añadir soporte para mostrar gráficas de progreso en tiempo real dentro de la GUI o mediante dashboards web.

4. **Compresión y optimización de imágenes**

   * Guardar las imágenes de salida en formatos comprimidos sin pérdida (como PNG) para ahorrar espacio.

5. **Comparación con otros entornos**

   * Repetir el experimento en otras plataformas de nube o con equipos de gama baja para estudiar rendimiento relativo.

---

## Impacto y Aplicabilidad

El enfoque desarrollado no sólo es aplicable al procesamiento de imágenes, sino que puede extenderse a otras áreas de cómputo intensivo como simulaciones científicas, minería de datos, entrenamiento de modelos IA distribuidos y procesamiento de video en tiempo real.

> El sistema desarrollado no solo cumple su propósito académico, sino que sirve como base sólida para aplicaciones prácticas y futuras investigaciones en cómputo distribuido.
