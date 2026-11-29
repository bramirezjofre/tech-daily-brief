---
title: "Las caídas recientes exponen el coste económico de la resiliencia"
author: Bramirezj
pubDatetime: 2026-11-29T05:35:06Z
slug: caidas-recientes-coste-economico-resiliencia
featured: false
draft: false
tags:
  - Seguridad
  - Resiliencia
  - Infraestructura
description: "Bruce Schneier relaciona varias interrupciones recientes con sistemas frágiles y con incentivos que penalizan la resiliencia técnica"
ogImage: "../../assets/images/caidas-recientes-coste-economico-resiliencia-cover.png"
---
![Imagen de referencia](../../assets/images/caidas-recientes-coste-economico-resiliencia-cover.png)

Las interrupciones de Microsoft, la Administración Federal de Aviación estadounidense, varios bancos, United Airlines y Apple ocurrieron durante una misma semana, según Bruce Schneier. El autor sostiene que no formaron parte de un ciberataque coordinado ni de una causa común; tampoco atribuye los incidentes a la inteligencia artificial. La excepción es una red clasificada de la NSA, sobre la que indica que no hay información pública suficiente.

## Qué implica

El problema descrito no es solo la posibilidad de un fallo aislado, sino la fragilidad acumulada de servicios que sostienen actividades cotidianas. Schneier señala que parte de la infraestructura informática es antigua, se ha actualizado mediante parches sucesivos y, en algunos casos, depende de mantenimiento voluntario o de sistemas de respaldo insuficientes.

La centralización agrava ese riesgo. Cuando un componente concentra demasiadas funciones, una interrupción local puede propagarse y afectar a servicios distintos. El resultado son puntos únicos de fallo y secuencias de errores en cascada. Para los equipos técnicos, esto convierte la redundancia, la recuperación y la capacidad de degradación controlada en requisitos operativos, no en mejoras opcionales.

## Hechos confirmados

- El artículo enumera interrupciones recientes que afectaron a Microsoft, la FAA, bancos, United Airlines y Apple.
- Schneier afirma que esos incidentes fueron independientes y que no estuvieron causados por un ciberataque coordinado.
- El texto identifica como problemas técnicos la antigüedad de sistemas, la falta de respaldos adecuados y la concentración de servicios.
- La publicación propone reforzar la resiliencia, eliminar puntos únicos de fallo y mejorar la recuperación ante errores.

## Análisis

La lectura económica del artículo es una interpretación editorial de su autor: las medidas de seguridad, redundancia y recuperación tienen costes visibles, mientras que sus beneficios aparecen sobre todo cuando evitan una crisis. Esa asimetría puede llevar a organizaciones a operar cerca del límite de funcionamiento.

Para la ingeniería, la conclusión práctica es concreta: medir solo el rendimiento normal oculta una parte del riesgo. La arquitectura debería hacer visibles los escenarios de fallo, el tiempo de recuperación y el coste de una interrupción. Las decisiones regulatorias que Schneier plantea quedan fuera del alcance técnico de esta nota, pero la exigencia de demostrar resiliencia sí puede incorporarse a las revisiones de diseño y a los presupuestos de operación.

**Fuente:** [Bruce Schneier](https://www.schneier.com/blog/archives/2026/11/recent-outages-have-economic-causes.html).
