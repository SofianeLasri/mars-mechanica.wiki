Ce document fournit une description technique détaillée du projet Mars Mechanica, expliquant son architecture, ses composants principaux et son fonctionnement interne.

## Table des matières

1. [Architecture générale](#architecture-générale)
2. [Système de génération de terrain](#système-de-génération-de-terrain)
3. [Système de robots](#système-de-robots)
4. [Système de chunks](#système-de-chunks)
5. [Interface utilisateur et débogage](#interface-utilisateur-et-débogage)
6. [Création et extension de l'interface de debug](#création-et-extension-de-linterface-de-debug)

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

Exemple de définition d'une ressource :

```rust
#[derive(Resource)]
pub struct WorldSeed(pub u32);

#[derive(Resource, Default)]
pub struct WorldKnowledge {
    pub discovered_cells: HashSet<IVec2>,
    pub discovered_solids: HashMap<IVec2, String>,
    pub discovered_empty: HashSet<IVec2>,
    pub exploration_queue: VecDeque<IVec2>,
}
```

### États du jeu

Le jeu utilise un système d'états pour gérer les différentes phases :

```rust
#[derive(States, Debug, Clone, Copy, Eq, PartialEq, Hash, Default)]
enum GameState {
    #[default]
    AssetLoading,
    SplashScreen,
    MainMenu,
    SeedInput,
    Loading,
    InGame,
}
```

Le système de transition d'états utilise `NextState` pour changer l'état courant :

```rust
// Exemple de transition d'état
fn generate_world(
    // ... autres paramètres
    mut next_state: ResMut<NextState<GameState>>,
) {
    // ... logique de génération de monde
    
    next_state.set(GameState::InGame);
}
```

## Système de génération de terrain

### Concept

Le terrain est généré procéduralement à l'aide de l'algorithme de bruit de Perlin. Le monde est divisé en chunks de taille fixe pour améliorer les performances.

### Processus de génération

Voici un extrait simplifié du code de génération de terrain :

```rust
pub fn generate_world(
    mut commands: Commands,
    world_materials: Res<WorldMaterials>,
    mut chunk_map: ResMut<ChunkMap>,
    mut event_writer: EventWriter<UpdateTerrainEvent>,
    mut next_state: ResMut<NextState<GameState>>,
    world_seed: Option<Res<WorldSeed>>
) {
    let seed_value = if let Some(seed) = world_seed {
        seed.0
    } else {
        let new_seed = random::<u32>();
        commands.insert_resource(WorldSeed(new_seed));
        new_seed
    };

    let terrain_noise = Perlin::new(seed_value);
    let material_noise = Perlin::new(seed_value);

    for chunk_x in -MAP_SIZE / 2..MAP_SIZE / 2 {
        for chunk_y in -MAP_SIZE / 2..MAP_SIZE / 2 {
            generate_chunk(
                &mut commands,
                &mut chunk_map,
                world_materials.as_ref(),
                terrain_noise.clone(),
                material_noise.clone(),
                chunk_x,
                chunk_y,
            );
        }
    }

    event_writer.write(UpdateTerrainEvent {
        region: None,
        chunk_coords: None,
    });
    next_state.set(GameState::InGame);
}
```

Génération d'un chunk individuel :

```rust
fn generate_chunk(
    commands: &mut Commands,
    chunk_map: &mut ChunkMap,
    world_materials: &WorldMaterials,
    terrain_noise: Perlin,
    material_noise: Perlin,
    chunk_x: i32,
    chunk_y: i32,
) {
    chunk_map.chunks.insert((chunk_x, chunk_y), HashSet::new());

    let radius = (MAP_SIZE * CHUNK_SIZE) / 2;
    let radius_sq = radius.pow(2);

    for local_x in 0..CHUNK_SIZE {
        for local_y in 0..CHUNK_SIZE {
            let world_x = chunk_x * CHUNK_SIZE + local_x;
            let world_y = chunk_y * CHUNK_SIZE + local_y;

            let distance_sq = world_x.pow(2) + world_y.pow(2);
            
            // Skip cells outside the circular area
            if distance_sq > radius_sq {
                continue;
            }

            let (coord_x, coord_y) = calc_cell_coordinates(&world_x, &world_y);

            // ... création de l'entité de terrain et de ses objets solides
        }
    }
}
```

### Sélection de matériaux

La sélection des matériaux est basée sur une valeur de bruit aléatoire :

```rust
let material_id = if is_border {
    "rock".to_string() // Les bordures sont toujours en roche
} else {
    // Utiliser le bruit pour les cellules internes
    let noise_value = terrain_noise.get([world_x as f64 * 0.1, world_y as f64 * 0.1]) as f32;
    if noise_value <= 0.0 {
        continue; // Ignorer cette cellule (laisser un "trou")
    }

    let material_value = material_noise.get([world_x as f64 * 0.2, world_y as f64 * 0.2]) as f32;
    if material_value > 0.95 {
        "red_crystal".to_string() // Très rare
    } else if material_value > 0.8 {
        "olivine".to_string() // Rare
    } else if material_value > 0.6 {
        "basalt".to_string() // Assez rare
    } else {
        "rock".to_string() // Commun
    }
};
```

## Système de robots

### Robot explorateur

**Composant du robot explorateur :**

```rust
#[derive(Component)]
pub struct ExplorerRobot {
    pub speed: f32,
    pub target_position: IVec2,
    pub is_moving: bool,
    pub move_timer: f32,
    pub previous_position: Option<IVec2>,
    pub follow_direction: i8, // 1 pour sens horaire, -1 pour anti-horaire
}
```

**Algorithme de découverte amélioré :**

```rust
fn detect_environment(
    robot_query: Query<(&Transform, &ExplorerRobot)>,
    terrain_query: Query<(&Transform, &TerrainCell, Option<&Children>)>,
    solid_query: Query<&SolidObject>,
    mut world_knowledge: ResMut<WorldKnowledge>,
) {
    for (robot_transform, _) in robot_query.iter() {
        let robot_pos = robot_transform.translation;

        let robot_cell_x = (robot_pos.x / CELL_SIZE as f32).round() as i32;
        let robot_cell_y = (robot_pos.y / CELL_SIZE as f32).round() as i32;

        let detection_radius = 8;
        let solid_detection_radius = 1; // Rayon réduit pour les objets solides

        for dx in -detection_radius..=detection_radius {
            for dy in -detection_radius..=detection_radius {
                if dx * dx + dy * dy > detection_radius * detection_radius {
                    continue;
                }

                let cell_x = robot_cell_x + dx;
                let cell_y = robot_cell_y + dy;
                let cell_pos = IVec2::new(cell_x, cell_y);

                // Calculer la distance au carré depuis le robot
                let dist_squared = dx * dx + dy * dy;

                // Toujours ajouter la cellule aux cellules découvertes
                world_knowledge.discovered_cells.insert(cell_pos);

                let terrain_x = cell_x * CELL_SIZE;
                let terrain_y = cell_y * CELL_SIZE;

                for (transform, _, children) in terrain_query.iter() {
                    if (transform.translation.x - terrain_x as f32).abs() < 1.0
                        && (transform.translation.y - terrain_y as f32).abs() < 1.0
                    {
                        if let Some(children) = children {
                            let mut has_solid = false;

                            for child in children.iter() {
                                if let Ok(solid) = solid_query.get(child) {
                                    has_solid = true;
                                    
                                    // N'ajouter l'objet solide que si:
                                    // 1. Il est dans le rayon de détection solide OU
                                    // 2. Il est déjà connu
                                    if dist_squared <= solid_detection_radius * solid_detection_radius || 
                                       world_knowledge.discovered_solids.contains_key(&cell_pos) {
                                        world_knowledge
                                            .discovered_solids
                                            .insert(cell_pos, solid.material_id.clone());
                                    }
                                    break;
                                }
                            }

                            if !has_solid {
                                world_knowledge.discovered_empty.insert(cell_pos);
                            }
                        } else {
                            world_knowledge.discovered_empty.insert(cell_pos);
                        }

                        break;
                    }
                }
            }
        }
    }
}
```

### Algorithme de pathfinding

Le code d'algorithme BFS pour trouver un chemin :

```rust
fn find_path(start: IVec2, goal: IVec2, world_knowledge: &WorldKnowledge) -> Vec<IVec2> {
    if start == goal {
        return Vec::new();
    }

    let mut queue = VecDeque::new();
    let mut visited = HashSet::new();
    let mut came_from = HashMap::new();

    queue.push_back(start);
    visited.insert(start);

    let directions = [
        IVec2::new(1, 0),
        IVec2::new(0, 1),
        IVec2::new(-1, 0),
        IVec2::new(0, -1),
    ];

    while let Some(current) = queue.pop_front() {
        if current == goal {
            break;
        }

        for dir in &directions {
            let next = current + *dir;

            if visited.contains(&next) {
                continue;
            }

            let is_walkable = (next == goal) ||
                world_knowledge.discovered_empty.contains(&next);

            if !is_walkable {
                continue;
            }

            visited.insert(next);
            came_from.insert(next, current);
            queue.push_back(next);
        }
    }

    let mut path = Vec::new();
    let mut current = goal;

    while current != start {
        match came_from.get(&current) {
            Some(&prev) => {
                path.push(current);
                current = prev;
            },
            None => return Vec::new(), // Pas de chemin trouvé
        }
    }

    path.reverse();
    path
}
```

## Système de chunks

Structure des chunks et utilitaires :

```rust
#[derive(Component)]
pub struct TerrainChunk {
    pub chunk_x: i32,
    pub chunk_y: i32,
}

pub struct ChunkUtils;

impl ChunkUtils {
    /// Convertit les coordonnées monde en coordonnées chunk
    pub fn world_to_chunk_coords(x: i32, y: i32) -> (i32, i32) {
        let chunk_x = if x < 0 && x % CHUNK_SIZE != 0 {
            (x / CHUNK_SIZE) - 1
        } else {
            x / CHUNK_SIZE
        };

        let chunk_y = if y < 0 && y % CHUNK_SIZE != 0 {
            (y / CHUNK_SIZE) - 1
        } else {
            y / CHUNK_SIZE
        };

        (chunk_x, chunk_y)
    }

    /// Renvoie tous les chunks voisins (y compris le chunk lui-même)
    pub fn get_neighbor_chunks(chunk_x: i32, chunk_y: i32) -> Vec<(i32, i32)> {
        let mut neighbors = Vec::with_capacity(9);
        for dx in -1..=1 {
            for dy in -1..=1 {
                neighbors.push((chunk_x + dx, chunk_y + dy));
            }
        }
        neighbors
    }
}
```

Exemple d'utilisation pour la mise à jour d'un chunk :

```rust
fn update_chunks(
    mut commands: Commands,
    mut chunk_map: ResMut<ChunkMap>,
    mut event_reader: EventReader<UpdateTerrainEvent>,
) {
    let chunks_to_update = find_chunks_to_update(&mut event_reader, &chunk_map);
    
    for chunk_coords in chunks_to_update {
        // Logique de mise à jour du chunk
        if let Some(entities) = chunk_map.chunks.get(&chunk_coords) {
            for entity in entities {
                // Mettre à jour l'entité
            }
        }
    }
}

fn find_chunks_to_update(
    event_reader: &mut EventReader<UpdateTerrainEvent>,
    chunk_map: &ChunkMap,
) -> HashSet<(i32, i32)> {
    let mut chunks_to_update = HashSet::new();

    for event in event_reader.read() {
        if let Some(chunk_coords) = event.chunk_coords {
            // Ajouter les chunks voisins pour assurer une transition correcte
            for neighbor_chunk in ChunkUtils::get_neighbor_chunks(chunk_coords.0, chunk_coords.1) {
                chunks_to_update.insert(neighbor_chunk);
            }
        } else if let Some(region) = event.region {
            // Calcul des chunks dans la région spécifiée
            let min_x = (region.0.x / (CHUNK_SIZE * CELL_SIZE) as f32).floor() as i32;
            let min_y = (region.0.y / (CHUNK_SIZE * CELL_SIZE) as f32).floor() as i32;
            let max_x = (region.1.x / (CHUNK_SIZE * CELL_SIZE) as f32).ceil() as i32;
            let max_y = (region.1.y / (CHUNK_SIZE * CELL_SIZE) as f32).ceil() as i32;

            for chunk_x in min_x..=max_x {
                for chunk_y in min_y..=max_y {
                    for neighbor_chunk in ChunkUtils::get_neighbor_chunks(chunk_x, chunk_y) {
                        chunks_to_update.insert(neighbor_chunk);
                    }
                }
            }
        } else {
            // Mettre à jour tous les chunks
            for &chunk_coords in chunk_map.chunks.keys() {
                chunks_to_update.insert(chunk_coords);
            }
        }
    }
    chunks_to_update
}
```

## Interface utilisateur et débogage

### Barre de débogage

La barre de débogage est construite à l'initialisation du jeu :

```rust
fn init_debug_bar(
    mut commands: Commands,
    ui_assets: Res<UiAssets>,
    adapter: Res<RenderAdapterInfo>,
    world_seed: Res<WorldSeed>,
) {
    let root_entity = commands
        .spawn((
            Node {
                position_type: PositionType::Absolute,
                bottom: Val::Px(0.0),
                left: Val::Px(0.0),
                width: Val::Percent(100.0),
                flex_direction: FlexDirection::Row,
                column_gap: Val::Px(4.0),
                padding: UiRect::all(Val::Px(8.0)),
                ..default()
            },
            BackgroundColor::from(BLACK),
        ))
        .id();

    commands.entity(root_entity).with_children(|child_spawner| {
        spawn_bar_column(child_spawner, |col_spawner| {
            spawn_bar_text(
                col_spawner,
                &ui_assets,
                "Mouse position: (0.0, 0.0)",
                DebugCameraText,
            );
            spawn_bar_text(
                col_spawner,
                &ui_assets,
                "Hovered cell: None",
                DebugHoverText,
            );
        });

        spawn_bar_column(child_spawner, |col_spawner| {
            spawn_bar_text(
                col_spawner,
                &ui_assets,
                &format!("Seed: {}", world_seed.0),
                WorldSeedText,
            );
            spawn_bar_text(col_spawner, &ui_assets, "Robot: No data", DebugRobotText);
        });

        spawn_bar_column(child_spawner, |col_spawner| {
            spawn_bar_text(col_spawner, &ui_assets, "FPS: --", FpsCounterText);
            spawn_bar_text(
                col_spawner,
                &ui_assets,
                &format!("Adapter: {}", adapter.name),
                GraphicAdapterText,
            );
        });
    });
}
```

### Visualisation des découvertes

Le code pour visualiser les cellules découvertes, distinguant les cellules vides des objets solides :

```rust
fn update_discovered_cells_visualization(
    mut commands: Commands,
    world_knowledge: Res<WorldKnowledge>,
    toolbox_state: Res<ToolboxState>,
    visualizer_query: Query<Entity, With<DiscoveredCellVisualizer>>,
) {
    if !toolbox_state.show_discovered_cells {
        for entity in visualizer_query.iter() {
            commands.entity(entity).despawn();
        }
        return;
    }

    if !visualizer_query.is_empty() {
        return;
    }

    // Couleur verte transparente pour les cellules vides
    let empty_cell_color = Color::srgba(0.0, 1.0, 0.2, 0.2); 
    // Couleur orange transparente pour les objets solides
    let solid_cell_color = Color::srgba(1.0, 0.5, 0.0, 0.2);

    // Afficher toutes les cellules découvertes (vides ou non)
    for cell_pos in &world_knowledge.discovered_cells {
        let world_x = cell_pos.x * CELL_SIZE;
        let world_y = cell_pos.y * CELL_SIZE;
        
        // Vérifier si c'est une cellule avec un objet solide connu
        let is_solid = world_knowledge.discovered_solids.contains_key(cell_pos);
        let cell_color = if is_solid { solid_cell_color } else { empty_cell_color };
        
        commands.spawn((
            Sprite::from_color(cell_color, VEC2_CELL_SIZE),
            Transform::from_xyz(world_x as f32, world_y as f32, 5.0),
            DiscoveredCellVisualizer,
            DiscoveredCellType { is_solid },
        ));
    }
}
```

## Création et extension de l'interface de debug

Cette section explique en détail comment l'interface de debug est construite et comment vous pouvez l'étendre pour ajouter vos propres fonctionnalités.

### Architecture de l'interface de debug

L'interface de debug dans Mars Mechanica se compose de plusieurs éléments :

1. **La barre de debug** : Affiche des informations en temps réel en bas de l'écran
2. **La toolbox** : Panel flottant permettant de contrôler divers aspects du jeu
3. **Les visualiseurs** : Éléments visuels dans le monde de jeu (comme les cellules découvertes)

Toutes ces fonctionnalités sont gérées par le plugin `DebugUiPlugin`.

```rust
pub struct DebugUiPlugin;

impl Plugin for DebugUiPlugin {
    fn build(&self, app: &mut App) {
        app.init_resource::<ToolboxState>()
            .add_systems(
                OnEnter(GameState::InGame),
                (init_debug_bar, init_debug_toolbox),
            )
            .add_systems(
                Update,
                update_fps_counter.run_if(in_state(GameState::InGame)),
            )
            .add_systems(
                FixedUpdate,
                (
                    update_debug_camera_text,
                    update_robot_debug_text,
                    update_discovered_cells_visualization,
                    update_new_discovered_cells,
                )
                    .run_if(in_state(GameState::InGame)),
            )
            .add_systems(
                FixedUpdate,
                (toolbox_toggle_system, update_toolbox_state)
                    .chain()
                    .run_if(in_state(GameState::InGame)),
            );
    }
}
```

### Création d'un élément de debug personnalisé

Pour ajouter un nouvel élément de debug, suivez ces étapes :

1. **Définir un nouveau composant marqueur** pour identifier vos entités

```rust
#[derive(Component)]
pub struct MyCustomDebugElement;
```

2. **Créer un système d'initialisation** qui ajoute votre élément à l'interface

```rust
fn init_my_custom_debug(mut commands: Commands, ui_assets: Res<UiAssets>) {
    // Exemple d'ajout d'un texte à la barre de debug
    let root_entity = commands
        .spawn((
            Node {
                position_type: PositionType::Absolute,
                top: Val::Px(10.0),
                left: Val::Px(10.0),
                padding: UiRect::all(Val::Px(5.0)),
                ..default()
            },
            BackgroundColor::from(Color::rgba(0.0, 0.0, 0.0, 0.7)),
            MyCustomDebugElement,
        ))
        .id();

    commands.entity(root_entity).with_children(|parent| {
        parent.spawn((
            Text::new("Mon élément de debug personnalisé"),
            TextFont {
                font: ui_assets.fonts.last().unwrap().clone(),
                font_size: 14.0,
                ..default()
            },
            TextColor(Color::WHITE),
        ));
    });
}
```

3. **Créer un système de mise à jour** qui actualise l'information affichée

```rust
fn update_my_custom_debug(
    my_query: Query<Entity, With<MyCustomDebugElement>>,
    some_resource: Res<SomeResource>,
    mut writer: TextUiWriter,
) {
    if let Ok(entity) = my_query.single() {
        let text = format!("Valeur: {}", some_resource.value);
        *writer.text(entity, 0) = text;
    }
}
```

4. **Ajouter ces systèmes à votre plugin**

```rust
.add_systems(
    OnEnter(GameState::InGame),
    init_my_custom_debug,
)
.add_systems(
    FixedUpdate,
    update_my_custom_debug.run_if(in_state(GameState::InGame)),
)
```

### Extension de la toolbox de debug

Pour ajouter une nouvelle section à la toolbox :

```rust
fn spawn_my_custom_toolbox_section(
    content_spawner: &mut RelatedSpawnerCommands<ChildOf>,
    ui_assets: &UiAssets
) {
    spawn_toolbox_section(
        content_spawner,
        ui_assets,
        "Ma Section Personnalisée",
        |section_spawner, ui_assets| {
            spawn_toolbox_property(
                section_spawner,
                ui_assets,
                "Option 1",
                "option_1",
                false,
            );
            spawn_toolbox_property(
                section_spawner,
                ui_assets,
                "Option 2",
                "option_2",
                true,
            );
        },
    );
}
```

Puis, modifier la fonction `init_debug_toolbox` pour intégrer votre section :

```rust
fn init_debug_toolbox(mut commands: Commands, ui_assets: Res<UiAssets>) {
    // ... code existant ...
    
    commands
        .entity(toolbox_root)
        .with_children(|child_spawner| {
            // ... sections existantes ...
            
            child_spawner
                .spawn(toolbox_content)
                .with_related::<ChildOf>(|content_spawner| {
                    // ... autres sections ...
                    
                    // Ajout de votre section personnalisée
                    spawn_my_custom_toolbox_section(content_spawner, &ui_assets);
                });
        });
}
```

### Modification de la visualisation des cellules découvertes

Pour personnaliser davantage la visualisation des cellules découvertes :

1. **Ajouter des options dans la ToolboxState**

```rust
#[derive(Resource, Default, Debug)]
pub struct ToolboxState {
    // ... options existantes ...
    
    // Nouvelles options
    pub show_solid_only: bool,
    pub show_discovery_radius: bool,
    pub custom_colors: bool,
}
```

2. **Ajouter les toggles correspondants dans l'interface**

```rust
spawn_toolbox_section(
    content_spawner,
    &ui_assets,
    "Visualisation Avancée",
    |section_spawner, ui_assets| {
        spawn_toolbox_property(
            section_spawner,
            ui_assets,
            "Solides uniquement",
            "show_solid_only",
            false,
        );
        spawn_toolbox_property(
            section_spawner,
            ui_assets,
            "Montrer rayon",
            "show_discovery_radius",
            false,
        );
        spawn_toolbox_property(
            section_spawner,
            ui_assets,
            "Couleurs personnalisées",
            "custom_colors",
            false,
        );
    },
);
```

3. **Mettre à jour la fonction de visualisation**

```rust
fn update_discovered_cells_visualization(
    mut commands: Commands,
    world_knowledge: Res<WorldKnowledge>,
    toolbox_state: Res<ToolboxState>,
    visualizer_query: Query<Entity, With<DiscoveredCellVisualizer>>,
    robot_query: Query<&Transform, With<ExplorerRobot>>,
) {
    // ... code existant ...
    
    // Couleurs personnalisées si l'option est activée
    let (empty_color, solid_color) = if toolbox_state.custom_colors {
        (Color::srgba(0.2, 0.2, 1.0, 0.3), Color::srgba(1.0, 0.2, 0.2, 0.3))
    } else {
        (Color::srgba(0.0, 1.0, 0.2, 0.2), Color::srgba(1.0, 0.5, 0.0, 0.2))
    };
    
    // Afficher le rayon de découverte si l'option est activée
    if toolbox_state.show_discovery_radius && let Ok(robot_transform) = robot_query.single() {
        let robot_cell_x = (robot_transform.translation.x / CELL_SIZE as f32).round() as i32;
        let robot_cell_y = (robot_transform.translation.y / CELL_SIZE as f32).round() as i32;
        
        let detection_radius = 8;
        let solid_detection_radius = 1;
        
        // Visualiser le rayon de détection standard
        commands.spawn((
            Sprite::from_color(Color::srgba(0.0, 1.0, 0.0, 0.1), 
                Vec2::new(detection_radius * 2 * CELL_SIZE as f32, detection_radius * 2 * CELL_SIZE as f32)),
            Transform::from_xyz(robot_cell_x as f32 * CELL_SIZE as f32, 
                                robot_cell_y as f32 * CELL_SIZE as f32, 
                                4.0),
            DiscoveredCellVisualizer,
        ));
        
        // Visualiser le rayon de détection solide
        commands.spawn((
            Sprite::from_color(Color::srgba(1.0, 0.5, 0.0, 0.1), 
                Vec2::new(solid_detection_radius * 2 * CELL_SIZE as f32, solid_detection_radius * 2 * CELL_SIZE as f32)),
            Transform::from_xyz(robot_cell_x as f32 * CELL_SIZE as f32, 
                               robot_cell_y as f32 * CELL_SIZE as f32, 
                               4.5),
            DiscoveredCellVisualizer,
        ));
    }
    
    // Filtrer selon les options
    for cell_pos in &world_knowledge.discovered_cells {
        let is_solid = world_knowledge.discovered_solids.contains_key(cell_pos);
        
        // Si on veut afficher uniquement les solides et que la cellule n'est pas solide, on saute
        if toolbox_state.show_solid_only && !is_solid {
            continue;
        }
        
        // ... reste du code pour créer le visualiseur
    }
}
```

### Système d'affichage de statistiques en temps réel

Voici un exemple complet d'un système qui afficherait des statistiques avancées :

```rust
#[derive(Component)]
pub struct StatsDisplay;

#[derive(Resource, Default)]
pub struct GameStatistics {
    pub discovered_cells_count: usize,
    pub solid_objects_count: usize,
    pub frame_time_ms: f32,
    pub memory_usage_mb: f32,
}

fn init_stats_display(mut commands: Commands, ui_assets: Res<UiAssets>) {
    commands
        .spawn((
            Node {
                position_type: PositionType::Absolute,
                top: Val::Px(50.0),
                right: Val::Px(16.0),
                width: Val::Px(200.0),
                flex_direction: FlexDirection::Column,
                padding: UiRect::all(Val::Px(10.0)),
                ..default()
            },
            BackgroundColor(Color::srgba(0.1, 0.1, 0.1, 0.8)),
            StatsDisplay,
        ))
        .with_children(|parent| {
            parent.spawn((
                Text::new("Statistiques"),
                TextFont {
                    font: ui_assets.fonts[1].clone(),
                    font_size: 16.0,
                    ..default()
                },
                TextColor(Color::WHITE),
            ));
            
            // Ligne pour les cellules découvertes
            parent.spawn((
                Text::new("Cellules découvertes: 0"),
                TextFont {
                    font: ui_assets.fonts[0].clone(),
                    font_size: 14.0,
                    ..default()
                },
                TextColor(Color::WHITE),
            ));
            
            // Ligne pour les objets solides
            parent.spawn((
                Text::new("Objets solides: 0"),
                TextFont {
                    font: ui_assets.fonts[0].clone(),
                    font_size: 14.0,
                    ..default()
                },
                TextColor(Color::WHITE),
            ));
            
            // Ligne pour le temps de frame
            parent.spawn((
                Text::new("Temps de frame: 0 ms"),
                TextFont {
                    font: ui_assets.fonts[0].clone(),
                    font_size: 14.0,
                    ..default()
                },
                TextColor(Color::WHITE),
            ));
            
            // Ligne pour l'utilisation mémoire
            parent.spawn((
                Text::new("Mémoire: 0 MB"),
                TextFont {
                    font: ui_assets.fonts[0].clone(),
                    font_size: 14.0,
                    ..default()
                },
                TextColor(Color::WHITE),
            ));
        });
}

fn update_stats_display(
    mut stats: ResMut<GameStatistics>,
    time: Res<Time>,
    world_knowledge: Res<WorldKnowledge>,
    solid_query: Query<&SolidObject>,
    children_query: Query<&Children, With<StatsDisplay>>,
    mut text_query: Query<&mut Text>,
) {
    // Mettre à jour les statistiques
    stats.discovered_cells_count = world_knowledge.discovered_cells.len();
    stats.solid_objects_count = solid_query.iter().count();
    stats.frame_time_ms = time.delta_secs() * 1000.0;
    
    // Simuler un calcul de la mémoire (dans un vrai cas, utilisez une crate de profilage système)
    stats.memory_usage_mb = (stats.discovered_cells_count * 16 + stats.solid_objects_count * 64) as f32 / (1024.0 * 1024.0);
    
    // Mettre à jour l'affichage
    if let Ok(children) = children_query.single() {
        for (i, &child) in children.iter().enumerate().skip(1) { // Skip the title
            if let Ok(mut text) = text_query.get_mut(child) {
                match i {
                    1 => text.0 = format!("Cellules découvertes: {}", stats.discovered_cells_count),
                    2 => text.0 = format!("Objets solides: {}", stats.solid_objects_count),
                    3 => text.0 = format!("Temps de frame: {:.2} ms", stats.frame_time_ms),
                    4 => text.0 = format!("Mémoire: {:.2} MB", stats.memory_usage_mb),
                    _ => {}
                }
            }
        }
    }
}
```

### Guide du développeur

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

1. Modifier la fonction `find_chunks_to_update` dans `plugins/terrain.rs` pour inclure une marge supplémentaire
2. Ajouter un système de marge autour des chunks à mettre à jour :

```rust
fn find_chunks_to_update(
    event_reader: &mut EventReader<UpdateTerrainEvent>,
    chunk_map: &Res<ChunkMap>,
) -> HashSet<(i32, i32)> {
    let mut chunks_to_update = HashSet::new();
    let margin = 2; // Marge supplémentaire pour éviter les coupures

    for event in event_reader.read() {
        if let Some(chunk_coords) = event.chunk_coords {
            // Ajouter non seulement les voisins immédiats mais aussi une marge supplémentaire
            for dx in -margin..=margin {
                for dy in -margin..=margin {
                    chunks_to_update.insert((chunk_coords.0 + dx, chunk_coords.1 + dy));
                }
            }
        }
        // ... reste du code
    }
    chunks_to_update
}
```

#### Amélioration du système de visualisation des découvertes

Pour ajouter un dégradé de couleur basé sur la distance :

```rust
fn update_discovered_cells_visualization(
    // ... paramètres existants
    robot_query: Query<&Transform, With<ExplorerRobot>>,
) {
    // ... code existant
    
    if let Ok(robot_transform) = robot_query.single() {
        let robot_cell_x = (robot_transform.translation.x / CELL_SIZE as f32).round() as i32;
        let robot_cell_y = (robot_transform.translation.y / CELL_SIZE as f32).round() as i32;
        let robot_pos = IVec2::new(robot_cell_x, robot_cell_y);
        
        for cell_pos in &world_knowledge.discovered_cells {
            // Calculer la distance au robot
            let dx = cell_pos.x - robot_pos.x;
            let dy = cell_pos.y - robot_pos.y;
            let distance = (dx * dx + dy * dy) as f32;
            let max_distance = (detection_radius * detection_radius) as f32;
            
            // Normaliser la distance (0 = proche, 1 = loin)
            let normalized_distance = (distance / max_distance).min(1.0);
            
            // Ajuster l'opacité en fonction de la distance
            let alpha = 0.1 + 0.3 * (1.0 - normalized_distance);
            
            // Générer une couleur basée sur la distance
            let is_solid = world_knowledge.discovered_solids.contains_key(cell_pos);
            let cell_color = if is_solid {
                Color::srgba(1.0, 0.5 * (1.0 - normalized_distance), 0.0, alpha)
            } else {
                Color::srgba(0.0, 1.0 * (1.0 - normalized_distance), 0.2, alpha)
            };
            
            // ... spawn de l'entité de visualisation avec cette couleur
        }
    }
}
```

Cette documentation technique détaillée devrait vous fournir une compréhension approfondie du système de debug dans Mars Mechanica, avec des exemples concrets pour l'étendre et le personnaliser selon vos besoins.