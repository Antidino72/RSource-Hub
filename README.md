# RSource Hub

![Status](https://img.shields.io/badge/Status-In_Development-orange)
![License](https://img.shields.io/badge/License-MIT-blue)
![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react)
![Rust](https://img.shields.io/badge/Backend-Rust-orange?logo=rust)

**RSource Hub** est une application desktop destinée à gérer et étendre l'écosystème RSource grâce à un système de plugins.

Son objectif est de fournir une plateforme centralisée permettant d'installer, de gérer et d'exécuter des plugins, tout en proposant une API commune aux développeurs.

## Objectifs

- **Gestion des plugins** — Installer, mettre à jour, désactiver et supprimer des plugins.
- **Architecture modulaire** — Permettre aux plugins d'apporter leurs propres fonctionnalités et outils.
- **API commune** — Fournir des services accessibles aux plugins via une interface standardisée.
- **Système de permissions** — Contrôler les capacités accordées à chaque plugin.
- **Système de confiance** — Donner aux utilisateurs des informations sur le niveau de vérification des plugins.
- **Écosystème ouvert** — Permettre à des développeurs tiers de créer et distribuer leurs propres plugins.

## Architecture

RSource Hub se concentre sur la gestion des plugins et les services communs nécessaires à leur fonctionnement.

Les fonctionnalités supplémentaires sont apportées par les plugins, y compris les outils officiels de l'écosystème RSource.

Cette approche permet de garder le Hub indépendant des outils qu'il héberge et de faire évoluer chaque fonctionnalité séparément.

## Sécurité et confiance

RSource Hub prévoit plusieurs mécanismes destinés à limiter les risques liés aux plugins tiers :

- Un système de permissions permettant de contrôler les accès demandés par les plugins.
- Un indice de confiance basé sur les vérifications et les audits réalisés.
- Une distinction entre les plugins vérifiés et ceux qui ne le sont pas.
- Une gestion des autorisations accordées par l'utilisateur.

Un plugin non vérifié pourra être installé, mais son niveau de confiance sera clairement indiqué.

## Technologies

- [Tauri 2](https://tauri.app/)
- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Rust](https://www.rust-lang.org/)

## Écosystème

- [RSource](https://github.com/Antidino72/RSource)
- [RJavascript](https://github.com/Antidino72/RJavascript)

## État du projet

RSource Hub est actuellement en développement.

L'architecture, l'API des plugins et les fonctionnalités sont susceptibles d'évoluer.

## Licence

Ce projet est distribué sous licence [MIT][LISCENSE].

[MIT](LISCENSE)