---
title: "Undertone prueba mensajería cifrada sin conexión mediante sonido"
author: Bramirezj
pubDatetime: 2026-12-16T04:43:43Z
slug: undertone-mensajeria-cifrada-por-sonido
featured: false
draft: false
tags:
  - Open Source
  - Software Libre
  - Seguridad
description: "Undertone envía textos cifrados entre dispositivos cercanos usando altavoces y micrófonos, sin instalar una aplicación"
ogImage: "../../assets/images/undertone-mensajeria-cifrada-por-sonido-cover.png"
---
![Imagen de referencia](../../assets/images/undertone-mensajeria-cifrada-por-sonido-cover.png)

Undertone es un proyecto de código abierto que explora el envío de mensajes cifrados entre dispositivos cercanos mediante sonido. Su página explica que la comunicación usa los altavoces y micrófonos del navegador, sin requerir una aplicación adicional ni Bluetooth.

El proyecto se presenta como un experimento práctico: dos dispositivos cargan la web y transmiten un texto por el aire. El feed indica que su autor ha probado un alcance máximo de 20 metros al aire libre, aunque la velocidad y la fiabilidad dependen del entorno y del hardware utilizado. La propia descripción sitúa la transferencia como lenta, una limitación coherente con el objetivo exploratorio del proyecto.

## Qué implica

La propuesta resulta interesante para estudiar canales alternativos cuando Wi-Fi, datos móviles o Bluetooth no están disponibles. No significa que el sonido sea un reemplazo general de las redes convencionales. El ruido, la distancia, la orientación de los dispositivos y la tasa de transferencia limitan los casos de uso.

La palabra «cifrado» tampoco elimina la necesidad de revisar el diseño completo. Un canal puede proteger el contenido durante la transmisión y seguir necesitando autenticación, gestión de claves y comprobaciones contra repetición o manipulación. El repositorio y la implementación son los lugares adecuados para auditar esas garantías antes de usar el sistema con información sensible.

## Hechos confirmados

- Undertone permite enviar textos entre teléfonos y portátiles usando sonido.
- La página del proyecto indica que no se necesita instalar una aplicación ni usar Bluetooth.
- El proyecto funciona en el navegador y se describe como de código abierto.
- El feed registra un alcance máximo de 20 metros al aire libre comunicado por su autor.

## Análisis

El valor de Undertone está en hacer visible una posibilidad que normalmente queda fuera de las aplicaciones de mensajería: usar la acústica como transporte. Como herramienta de aprendizaje puede ayudar a entender modulación, sincronización y límites de los canales físicos. Como sistema operativo, todavía exige validar rendimiento, seguridad y recuperación ante errores en condiciones reales.

**Fuente:** [Undertone](https://sparkyniner.github.io/undertone/).
