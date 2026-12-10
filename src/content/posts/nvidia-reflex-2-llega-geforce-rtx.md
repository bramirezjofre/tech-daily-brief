---
title: "Nvidia lanza Reflex 2 para reducir la latencia en las GeForce RTX"
author: Bramirezj
pubDatetime: 2026-12-10T10:00:00Z
slug: nvidia-reflex-2-llega-geforce-rtx
featured: false
draft: false
tags:
  - Hardware
  - GPUs
  - Gaming
  - Nvidia
description: "Reflex 2 llega a The Finals con Frame Warp y soporte para todas las GeForce RTX, con una reducción de latencia medida del 74%"
ogImage: "../../assets/images/nvidia-reflex-2-llega-geforce-rtx-cover.png"
---
![Imagen de referencia](../../assets/images/nvidia-reflex-2-llega-geforce-rtx-cover.png)

Nvidia ha comenzado a distribuir Reflex 2, su tecnología para reducir la latencia entre la entrada del jugador y la imagen mostrada. El lanzamiento inicial está limitado a *The Finals*, aunque la compañía afirma que la tecnología se extiende a todas las GPU GeForce RTX y a los dispositivos RTX Spark.

## Qué implica

Reflex 2 amplía el sistema Reflex original con Frame Warp. Según la explicación técnica de Nvidia, el método toma la posición más reciente de la cámara desde la CPU y transforma el fotograma que acaba de renderizar la GPU justo antes de enviarlo a la pantalla. Así puede incorporar movimientos recientes del ratón o del mando sin esperar a completar un fotograma entero.

El sistema también necesita cubrir los pequeños huecos que pueden aparecer cuando cambia la perspectiva. Nvidia describe un algoritmo de renderizado predictivo que utiliza datos de cámara, color y profundidad de fotogramas anteriores para rellenarlos. La técnica está dirigida especialmente a acciones que mueven la cámara, como apuntar o seguir a un objetivo.

## Hechos confirmados

- Reflex 2 se estrena el 10 de diciembre de 2026 en *The Finals*.
- Nvidia afirma que más de 200 juegos ya son compatibles con el Reflex original.
- En una medición con una RTX 5070 y un Ryzen 7 9800X3D, la latencia pasó de 50 milisegundos sin Reflex a 26 con Reflex y 13 con Reflex 2.
- La compañía publicará un SDK de Reflex 2 y había anunciado una futura integración con *Valorant*, sin fecha confirmada.
- Reflex 2 no es compatible actualmente con Frame Generation.

## Análisis

El dato más relevante no es solo la cifra de latencia, sino que la función llegue a hardware RTX anterior a la serie 50. Eso amplía la base potencial de usuarios y reduce la dependencia de una actualización completa de GPU. La limitación inicial a un único juego deja, sin embargo, la prueba práctica en manos de futuras integraciones. Si el SDK permite una adopción sencilla, Frame Warp podría convertirse en una capa habitual de optimización; por ahora, esa expansión sigue siendo una posibilidad.

**Fuente:** [The Verge](https://www.theverge.com/news/1052753/nvidia-reflex-2-release-date-the-finals).
