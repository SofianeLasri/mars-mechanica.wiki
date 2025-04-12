# Bienvenue sur le Wiki de Mars Mechanica

## À propos du projet

Mars Mechanica est une simulation de robots explorateurs et mineurs sur la planète Mars, développée en Rust avec le moteur de jeu Bevy. Ce projet éducatif illustre les principes de programmation orientée ECS (Entity-Component-System), la génération procédurale de terrain, et l'intelligence artificielle basique pour les robots autonomes.

## Documentation

### [Installation](https://github.com/SofianeLasri/mars-mechanica/wiki/Installation)

### [Interface](https://github.com/SofianeLasri/mars-mechanica/wiki/Interface)

### [Documentation Technique](https://github.com/SofianeLasri/mars-mechanica/wiki/Documentation-Technique)
Une explication détaillée de l'architecture du projet, ses systèmes principaux et le fonctionnement interne des algorithmes.

## Fonctionnalités principales

- **Génération procédurale** - Création de terrains martiens avec différents types de matériaux
- **Robots explorateurs** - Découvrent l'environnement avec un système de vision réaliste
- **Robots mineurs** - Exploitent les ressources précieuses comme les cristaux rouges
- **Système de chunks** - Optimisation des performances pour la gestion de grands terrains
- **Interface de débogage** - Outils visuels pour observer et manipuler la simulation

## Démarrage rapide

```bash
# Cloner le dépôt
git clone https://github.com/SofianeLasri/mars-mechanica.git
cd mars-mechanica

# Exécuter le projet
cargo run

# Ou pour de meilleures performances
cargo run --release
```

## Captures d'écran

![Debug view of the discovered cells](https://github.com/user-attachments/assets/6807e964-f6d8-4940-9898-80f5e4826b7f)

![Standard game view](https://github.com/user-attachments/assets/ad877c02-f723-4061-b248-454f22ce20e4)

![Game menu](https://github.com/user-attachments/assets/e9ea32ab-555b-47a2-904f-6dafdc36d2c9)



## Algorithme de découverte amélioré

Une des caractéristiques importantes de Mars Mechanica est son système de vision réaliste pour les robots explorateurs. Contrairement aux approches simplistes :

- Les robots peuvent voir les cellules vides jusqu'à 8 blocs de distance
- Les objets solides ne sont détectables qu'à une distance de 1 bloc
- Cette limitation empêche les robots de "voir à travers" les montagnes et structures

[En savoir plus sur l'algorithme de découverte](https://github.com/SofianeLasri/mars-mechanica/wiki/Documentation-Technique#syst%C3%A8me-de-robots)

## Licence

Ce projet est sous licence Creative Commons BY-NC-SA. Voir le fichier LICENSE pour plus de détails.

---

*Mars Mechanica est un projet scolaire développé dans le cadre du module Rust & WebAssembly.*

_Cette documentation a été générée avec le modèle Claude 3.7._