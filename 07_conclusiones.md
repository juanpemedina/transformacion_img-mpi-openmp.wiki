# 07 - Conclusiones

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

## Impacto y Aplicabilidad

El enfoque desarrollado no sólo es aplicable al procesamiento de imágenes, sino que puede extenderse a otras áreas de cómputo intensivo como simulaciones científicas, minería de datos, entrenamiento de modelos IA distribuidos y procesamiento de video en tiempo real.
