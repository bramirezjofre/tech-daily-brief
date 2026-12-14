---
title: "Gravity Linux llega a los Mac M4 con Vulkan 1.4 y soporte para juegos AAA"
author: Bramirezj
pubDatetime: 2026-12-13T19:39:58Z
slug: gravity-linux-llega-a-macs-m4-con-vulkan-14
featured: false
draft: false
tags:
  - Open Source
  - Linux
  - Hardware
description: "Gravity Linux publica una versión alpha para Mac M4 y MacBook Neo con Vulkan 1.4, nuevos controladores y varios entornos de escritorio"
ogImage: "../../assets/images/gravity-linux-llega-a-macs-m4-con-vulkan-14-cover.png"
---
![Imagen de referencia](../../assets/images/gravity-linux-llega-a-macs-m4-con-vulkan-14-cover.png)

Gravity Linux publicó una versión alpha para todos los Mac de clase M4 y el MacBook Neo. La actualización incorpora soporte para Vulkan 1.4, monitores externos por USB-C, una pila de audio renovada y un instalador gráfico y de texto reescrito. El proyecto también afirma que su controlador permite ejecutar juegos AAA mediante varias capas de traducción.

## Qué implica

La propuesta combina Linux nativo con componentes que traducen aplicaciones y gráficos diseñados para otras plataformas. Gravity Linux utiliza Wine para la compatibilidad de sistema, DXVK y vkd3d-proton para DirectX, FEX para traducir x86-64 a ARM64 y P3S para abordar páginas de memoria de 4 KB frente a 16 KB.

El soporte no es todavía uniforme. Los equipos que no han sido probados por un miembro del equipo principal quedan detrás de un modo de desarrollador activable en el instalador. Esa decisión reduce el alcance inicial, pero hace visible qué combinaciones de hardware están realmente verificadas.

## Hechos confirmados

- La versión alpha ofrece KDE, GNOME y Sway, con KDE como entorno más probado según el proyecto.
- Gravity Linux indica que Elden Ring alcanza entre 40 y 45 fotogramas por segundo a 1080p en un Mac mini M4 durante sus pruebas.
- El lector de huellas no funciona todavía; también hay limitaciones con Wi-Fi de 6 GHz, cámaras web, HDR y algunas funciones de Thunderbolt 4.
- El equipo ha probado directamente un MacBook Pro M4 Max de 16 pulgadas, un MacBook Air M4 de 13 pulgadas, un Mac mini M4 y un MacBook Neo.

## Análisis

La actualización es relevante porque traslada a hardware Apple reciente una parte importante del trabajo que normalmente se asocia con equipos x86. El rendimiento descrito es prometedor, pero no equivale a compatibilidad general: la propia clasificación alpha y las limitaciones por dispositivo aconsejan probar cada modelo antes de usarlo como estación principal.

**Fuente:** [Gravity Linux](https://gravitylinux.org/blog/m4-release/).

El proyecto mantiene además una meta de upstreaming: compartir el soporte con el ecosistema Linux en lugar de mantenerlo únicamente como una solución aislada. El éxito de esa estrategia dependerá de la revisión del código, de las pruebas con más dispositivos y de que las correcciones puedan mantenerse cuando cambien macOS y el hardware de Apple.
