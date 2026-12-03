---
title: "Fortnite llega a Linux mediante Proton, pero sigue fuera de SteamOS"
author: Bramirezj
pubDatetime: 2026-12-02T15:38:48Z
slug: fortnite-linux-proton-sin-steamos
featured: false
draft: false
tags:
  - Linux
  - Videojuegos
  - Software
description: "Epic Games permite instalar Fortnite en Linux con Proton, aunque el juego todavía no es compatible con Steam Deck ni SteamOS"
ogImage: "../../assets/images/fortnite-linux-proton-sin-steamos-cover.png"
---
![Imagen de referencia](../../assets/images/fortnite-linux-proton-sin-steamos-cover.png)

Epic Games anunció que la versión de Windows de Fortnite puede instalarse y ejecutarse en Linux mediante la capa de compatibilidad Proton de Valve. La compañía afirma que probó el juego con su sistema antitrampas EAC Linux v2 en varias distribuciones, pero mantiene fuera de la lista a Steam Deck y SteamOS.

## Qué implica

El anuncio separa dos conceptos que suelen confundirse: compatibilidad con Linux y compatibilidad con el ecosistema SteamOS. Un sistema Linux que cumpla los requisitos anunciados puede ejecutar Fortnite a través de Proton, mientras que los dispositivos de Valve no ofrecen las funciones de Secure Boot en las que se apoya EAC Linux v2.

Epic probó la configuración en Bazzite, CachyOS, Fedora, Omarchy y Ubuntu. Para los usuarios y desarrolladores, la noticia muestra que el soporte de un juego depende de la interacción entre el ejecutable, Proton, el sistema antitrampas y las políticas de arranque seguro, no solo del kernel o de la distribución elegida.

## Hechos confirmados

- Fortnite puede instalarse en Linux mediante Proton.
- Epic probó el juego en Bazzite, CachyOS, Fedora, Omarchy y Ubuntu.
- La configuración usa EAC Linux v2, el sistema antitrampas reconstruido por Epic.
- Steam Deck y SteamOS siguen sin ser compatibles por sus limitaciones con Secure Boot.

La lista de distribuciones probadas tampoco equivale a una garantía universal. Las actualizaciones de Proton, los controladores gráficos, el cargador del juego y el antitrampas pueden cambiar el resultado en cada instalación. Para soporte técnico, conviene registrar la distribución, la versión de Proton y el estado de Secure Boot antes de atribuir un fallo al juego.
 Esa información permite distinguir una incompatibilidad de plataforma de un problema local de configuración.
 En ambos casos, la documentación de requisitos será tan importante como la compatibilidad declarada por Epic.

## Análisis

El soporte amplía el alcance de Fortnite en ordenadores Linux, pero no resuelve la petición más visible de los usuarios de Steam Deck. La dependencia del arranque seguro deja claro que la compatibilidad técnica y la distribución comercial son decisiones distintas. Cualquier cambio futuro requerirá coordinar Proton, el antitrampas y el firmware de los dispositivos.

**Fuente:** [The Verge](https://www.theverge.com/tech/1048679/epic-games-fortnite-linux-proton-anti-cheat).
