---
title: "Un investigador publica un RCE de día cero en el códec de vídeo de Zoom"
author: Bramirezj
pubDatetime: 2026-12-08T01:32:55Z
slug: zero-day-rce-codec-video-personalizado-zoom
featured: false
draft: false
tags:
  - Seguridad
  - Ciberseguridad
  - Software
description: "Un análisis independiente describe un desbordamiento en el códec de vídeo de Zoom y afirma que sigue sin parchear en varias plataformas"
ogImage: "../../assets/images/zero-day-rce-codec-video-personalizado-zoom-cover.png"
---
![Imagen de referencia](../../assets/images/zero-day-rce-codec-video-personalizado-zoom-cover.png)

Un análisis independiente describe un posible RCE en el códec de vídeo personalizado de Zoom. El autor afirma que encontró un desbordamiento de búfer en el decodificador y que la versión más reciente de la aplicación seguía expuesta al publicar el informe.

## Qué implica

El problema se concentra en `zlt.dll` y sus equivalentes para otras plataformas, una biblioteca que el investigador identifica como el codificador y decodificador de vídeo H.264 escrito en C++. El análisis explica que determinados tamaños declarados en tramas SPS y SEI pueden hacer que el programa reserve menos memoria de la necesaria. A partir de ahí, el autor describe una posible sobrescritura de una tabla virtual y la ejecución de código.

El informe no demuestra una explotación remota general contra cualquier reunión. El propio investigador indica que no pudo activar de forma remota la ruta de Scalable Video Coding en sus pruebas. Esa limitación es importante: el hallazgo describe una condición técnica seria, pero no equivale a confirmar explotación activa en la red de Zoom.

## Hechos confirmados

- El análisis identifica un tamaño fijo de 5120 bytes para una clase de trama y un cálculo basado en ancho y alto para otras tramas.
- El autor afirma haber obtenido ejecución local de comandos con una trama de vídeo maliciosa durante sus pruebas.
- El informe dice que comunicó el problema a Zoom en agosto, que el reporte fue cerrado como informativo y que la vulnerabilidad seguía presente en las versiones de Android, Linux, macOS y Windows que revisó.

## Análisis

La publicación merece tratamiento como investigación no confirmada por el fabricante, no como un aviso de seguridad de Zoom. Los administradores deberían esperar una evaluación oficial antes de declarar una mitigación, pero pueden reducir exposición desactivando funciones de vídeo innecesarias y restringiendo el uso de clientes no actualizados según sus políticas internas. En paralelo, el caso ilustra por qué los códecs nativos requieren límites de tamaño, validación en el receptor y pruebas de fuzzing que cubran todas las plataformas.

**Fuente:** [MrBruh’s Epic Blog](https://mrbruh.com/zoom/).
