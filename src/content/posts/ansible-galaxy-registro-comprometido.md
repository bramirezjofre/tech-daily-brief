---
title: "Ansible Galaxy permanece fuera de servicio tras una intrusión en su registro oficial"
author: Bramirezj
pubDatetime: 2026-12-28T17:00:54Z
slug: ansible-galaxy-registro-comprometido
featured: false
draft: false
tags:
  - Seguridad
  - Open Source
  - DevOps
description: "Una vulnerabilidad de día cero comprometió la infraestructura de Ansible Galaxy y obliga a revisar colecciones descargadas desde el 7 de diciembre"
ogImage: "../../assets/images/ansible-galaxy-registro-comprometido-cover.png"
---
![Imagen de referencia](../../assets/images/ansible-galaxy-registro-comprometido-cover.png)

La infraestructura de Ansible Galaxy, el registro público de colecciones y roles para automatización, permanece fuera de servicio después de que Lava detectara una intrusión en su entorno de producción. El incidente afecta a una pieza habitual de las cadenas de despliegue: las colecciones descargadas desde Galaxy pueden terminar ejecutándose con privilegios elevados sobre servidores, redes y servicios cloud.

## Qué implica

Lava informó que descubrió el 26 de diciembre de 2026 la explotación de una vulnerabilidad de día cero contra la infraestructura de producción de Ansible Galaxy. Según su análisis, el ataque podía abrir la puerta a actualizaciones maliciosas dentro de colecciones consideradas confiables. La empresa notificó el hallazgo a Red Hat ese mismo día, y el equipo de la comunidad de Ansible confirmó públicamente el incidente el 28 de diciembre mientras continúa la investigación.

La recomendación no se limita a los equipos que descargaron directamente desde el sitio web. También deben revisar su exposición las organizaciones cuyos pipelines de CI/CD, repositorios internos, cachés o espejos hayan obtenido colecciones de Galaxy desde el 7 de diciembre. Lava advierte que fijar una versión no garantiza por sí solo que el contenido descargado coincida con el artefacto revisado originalmente.

## Hechos confirmados

- Lava sitúa el inicio del compromiso en el 7 de diciembre de 2026 y su descubrimiento en el 26 de diciembre.
- Red Hat recibió el reporte y confirmó que investiga el incidente; Galaxy permanece fuera de servicio.
- La revisión debe cubrir archivos descargados, registros de compilación y artefactos almacenados en cachés o espejos.
- Lava recomienda comparar las sumas SHA-256 con registros de confianza, verificar manifiestos firmados cuando existan y tratar como sospechosa cualquier diferencia no explicada.
- Si una colección potencialmente alterada se ejecutó, la empresa recomienda considerar comprometidos los sistemas alcanzables y rotar las credenciales a las que la automatización pudo acceder.

## Análisis

El riesgo principal está en la confianza transitiva: una colección que parece un componente rutinario puede heredar los privilegios del pipeline o de la cuenta que ejecuta el playbook. Por eso, la respuesta más sólida no consiste en descargar otra copia y compararla con el estado actual del registro, sino en recuperar los archivos y hashes conservados durante las compilaciones originales.

La interrupción de Galaxy también ofrece una señal operativa útil. Mientras Red Hat completa la investigación, los equipos deberían pausar actualizaciones automáticas de colecciones, preservar evidencias y revisar qué credenciales y sistemas quedaron al alcance de cada ejecución. Estas medidas son una recomendación editorial basada en el alcance descrito por Lava, no una confirmación de que todas las colecciones o instalaciones hayan sido alteradas.

**Fuente:** [Lava](https://lava.security/blog/ansible-galaxy-compromise), verificada y abierta.
