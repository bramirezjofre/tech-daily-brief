---
title: "Una propuesta de foros y parches busca proteger las comunidades open source del ruido generado por IA"
author: Bramirezj
pubDatetime: 2026-12-28T00:25:12Z
slug: open-source-comunidades-frente-al-slop-de-ia
featured: false
draft: false
tags:
  - Open Source
  - Software Libre
  - IA
description: "Un desarrollador propone sustituir los pull requests por parches enviados por correo para reducir contribuciones automáticas de baja calidad"
ogImage: "../../assets/images/open-source-comunidades-frente-al-slop-de-ia-cover.png"
---
![Imagen de referencia](../../assets/images/open-source-comunidades-frente-al-slop-de-ia-cover.png)

El debate sobre las contribuciones generadas con inteligencia artificial está empujando a algunos mantenedores a replantear cómo reciben código y errores. En un artículo publicado por Kerrick, el autor sostiene que el problema no es solo la herramienta: también es la facilidad con la que una persona puede conectar un agente a una cuenta y enviar contenido sin revisar.

La propuesta parte de una observación concreta. Las contribuciones ocasionales siempre han sido una puerta de entrada al software libre, pero el autor afirma que los informes de errores y cambios de baja calidad aumentaron con la popularidad de los agentes de IA. Algunas comunidades han desactivado los pull requests o han migrado a otras plataformas, mientras continúa la discusión sobre qué usos de IA son aceptables.

## Qué implica

El proyecto anunciado en el artículo es `discourse-git-patches`, un plugin para Discourse que permite sustituir los pull requests por parches enviados mediante `git send-email`. La idea es conservar un foro o una lista de correo bajo control de la comunidad y elevar la fricción suficiente para que las contribuciones requieran intención y revisión.

No se trata de prohibir toda asistencia de IA. El autor distingue entre código escrito manualmente, código generado con un agente y revisado por una persona, y código solicitado a un agente con poca o ninguna revisión. Su crítica se centra en el tercer caso, porque puede trasladar el coste de filtrar errores, informes irreales y cambios irrelevantes a los mantenedores.

## Hechos confirmados

- El artículo anuncia el plugin `discourse-git-patches` para recibir parches desde Git.
- La propuesta usa `git send-email` y el flujo `git am` en lugar de pull requests.
- El autor dice haber desactivado pull requests y restringido issues en sus repositorios.
- El texto presenta la iniciativa como parte de una serie de anuncios llamada Rubytide.

## Análisis

Cambiar la interfaz no elimina el contenido de baja calidad, pero sí puede hacer más visible el esfuerzo que requiere contribuir. Un flujo basado en parches favorece a equipos que ya dominan Git y correo, así que también puede cerrar puertas a nuevos participantes si no se acompaña de documentación y espacios de aprendizaje. La decisión razonable dependerá del tamaño del proyecto y del coste real que sus mantenedores estén pagando por revisar contribuciones automáticas.

**Fuente:** [Kerrick](https://kerrick.blog/articles/2026/open-source-is-broken/).
