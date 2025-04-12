# Documentation Technique - Mars Mechanica

Ce document fournit une description technique détaillée du projet Mars Mechanica, expliquant son architecture, ses composants principaux et son fonctionnement interne.

## Table des matières

1. [Architecture générale](#architecture-générale)
2. [Système de génération de terrain](#système-de-génération-de-terrain)
3. [Système de robots](#système-de-robots)
4. [Système de chunks](#système-de-chunks)
5. [Interface utilisateur et débogage](#interface-utilisateur-et-débogage)

## Architecture générale

Mars Mechanica est construit avec le moteur Bevy, qui implémente une architecture ECS (Entity-Component-System). Cette approche permet une organisation modulaire et efficace du code :

### Structure du projet

```
src/
├── components/       # Définitions des composants et structures de données
├── plugins/         # Plugins qui regroupent des systèmes liés
├── systems/         # Systèmes indépendants
└── main.rs          # Point d'entrée de l'application
```

### Principales ressources

- `WorldSeed` : Graine utilisée pour la génération du terrain
- `WorldMaterials` : Définitions des matériaux du monde
- `WorldEntities` : Définitions des entités du monde
- `ChunkMap` : Carte des chunks générés
- `WorldKnowledge` : Base de connaissances partagée entre les robots

### États du jeu

Le jeu utilise un système d'états pour gérer les différentes phases :

1. `AssetLoading` : Chargement des ressources
2. `SplashScreen` : Écran d'introduction
3. `MainMenu` : Menu principal
4. `SeedInput` : Saisie de la graine de génération
5. `Loading` : Génération du monde
6. `InGame` : Jeu en cours

## Système de génération de terrain

### Concept

Le terrain est généré procéduralement à l'aide de l'algorithme de bruit de Perlin. Le monde est divisé en chunks de taille fixe pour améliorer les performances.

### Processus de génération

1. Initialisation avec une graine (seed)
2. Génération du bruit de Perlin pour la topographie
3. Génération du bruit de Perlin pour les matériaux
4. Création des chunks et blocs
5. Application des règles de bordure

### Structure du terrain

- Le monde est circulaire, avec un bord de roche solide
- L'intérieur contient différents matériaux :
  - Roche (commun)
  - Basalte (assez rare)
  - Olivine (rare)
  - Cristal rouge (très rare)

## Système de robots

### Robot explorateur

**Objectif** : Découvrir le terrain environnant

**Comportement** :
- Se déplace dans le monde en suivant les murs
- Détecte les cellules vides jusqu'à 8 blocs de distance
- Détecte les objets solides uniquement jusqu'à 1 bloc de distance
- Partage ses découvertes dans la base de connaissances commune

**Algorithme de découverte** :
- L'algorithme améliore le réalisme en limitant la détection des objets solides à une distance de 1 bloc
- Les cellules vides peuvent être détectées jusqu'à 8 blocs de distance
- Cette approche empêche les robots de "voir à travers" les montagnes et structures solides

### Robot mineur

**Objectif** : Récolter les ressources précieuses

**Comportement** :
- Analyse la base de connaissances pour trouver des cristaux rouges
- Planifie un chemin vers les ressources découvertes
- Mine les ressources et les collecte
- Retourne à son point de départ avec les ressources

### Algorithme de pathfinding

Les robots utilisent un algorithme de recherche en largeur (BFS) pour trouver leur chemin :
- Recherche complète pour des chemins directs
- Recherche partielle pour des chemins longs ou difficiles d'accès

## Système de chunks

Un chunk est une unité de terrain contenant plusieurs cellules (blocs). Les chunks permettent :
- De n'afficher que les parties visibles du monde
- De limiter les calculs de mise à jour aux zones actives
- D'optimiser les performances pour les grands mondes

Constantes importantes :
- `CHUNK_SIZE` : Taille des chunks (16 blocs par défaut)
- `MAP_SIZE` : Nombre de chunks dans chaque direction (6 par défaut)

## Interface utilisateur et débogage

### Barre de débogage

Affiche en temps réel :
- Position de la souris
- Cellule survolée
- FPS
- Informations sur les robots (position, cellules découvertes)
- Seed du monde

### Toolbox de développement

Permet de contrôler :
- Sélection des types de cellules
- Actions (détruire, placer)
- Types de matériaux
- Visualisation des cellules découvertes

### Visualisation des découvertes

La visualisation des cellules découvertes utilise un code couleur :
- **Vert transparent** : Cellules vides découvertes
- **Orange transparent** : Objets solides découverts

Cette distinction permet de visualiser clairement la différence entre la vision à longue portée pour les espaces vides (8 blocs) et la vision à courte portée pour les objets solides (1 bloc).

## Guide du développeur

### Modification de l'algorithme de découverte

L'algorithme de découverte se trouve dans `plugins/robot.rs` dans la fonction `detect_environment`. Pour modifier la façon dont les robots découvrent le terrain :

1. Ajuster les rayons de détection (`detection_radius` et `solid_detection_radius`)
2. Modifier les conditions d'ajout à la base de connaissances
3. Personnaliser la visualisation dans `plugins/debug_ui.rs`

### Optimisation des performances

Les principales variables qui affectent les performances :

- `CHUNK_SIZE` : La taille des chunks (16 par défaut)
- `MAP_SIZE` : Le nombre de chunks (6 par défaut)
- `detection_radius` : Rayon de détection des robots (8 par défaut)

### Résolution des problèmes courants

#### Le terrain se coupe aux limites des chunks

Ce problème est lié à la façon dont les chunks sont mis à jour. Pour améliorer :

1. Modifier la fonction `find_chunks_to_update` dans `plugins/terrain.rs`
2. Ajouter une marge autour des chunks à mettre à jour

#### Amélioration du système de visualisation des découvertes

Pour améliorer la visualisation des cellules découvertes :

1. Modifier les fonctions `update_discovered_cells_visualization` et `update_new_discovered_cells` dans `plugins/debug_ui.rs`
2. Ajuster les couleurs et l'opacité pour une meilleure lisibilité
3. Ajouter des filtres et des options de visualisation supplémentaires dans la toolbox