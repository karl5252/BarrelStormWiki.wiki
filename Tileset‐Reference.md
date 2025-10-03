# BARRELSTORM – Tileset Reference

This page documents all relevant tiles and their gameplay properties.  
Tileset source: `tilesets/tilemap_1.png`

---

## Terrain Tiles

| Preview | Name     | Properties                                | Notes                  |
|---------|----------|-------------------------------------------|------------------------|
| ![Brick](../img/tileset/brick.png)       | Brick      | `collides: true`<br>`destructible: true` | Breakable wall (bullets destroy) |
| ![Concrete](../img/tileset/concrete.png) | Concrete   | `collides: true`                           | Indestructible wall |
| ![Water](../img/tileset/water.png)       | Water      | `type: "water"`                            | Blocks tanks, bullets pass through |
| ![Ice](../img/tileset/ice.png)           | Ice        | `type: "ice"`                              | Slippery movement, no blocking |

---

## Spawner Icons

| Preview | Spawner Name   | Default Properties                              | Notes |
|---------|----------------|------------------------------------------------|-------|
| ![Turret Spawner](../img/tileset/spawner_turret.png)   | Turret Spawner   | `spawn_type: turret`<br>`team: red` | Enemy defense point |
| ![Berserker Spawner](../img/tileset/spawner_berserk.png) | Berserker Spawner | `spawn_type: berserker`<br>`team: red` | Enemy assault unit |
| ![Player Spawner](../img/tileset/spawner_player.png)   | Player Spawner   | `spawn_type: player`<br>`player_id: X`<br>`team: blue` | Starting position |

---

## Layer Placement Rules
- **Terrain** → base ground, walls, roads.  
- **Water** → separate layer, only affects tanks (not bullets).  
- **Forest** → higher Z-index; tanks go *under* the foliage.  
- **Rail** (future) → rails for train events.  
- **Spawn** → object layer containing spawners (`Class=spawn_point`).  

---

## Notes
- All spawners are **Objects → Point** with properties, not tile-objects.  
- Chevron icons are **optional visual hints** (for editing only). Runtime logic relies solely on object properties.  
- Always keep tileset embedded when exporting JSON → Phaser needs only `maps/*.json` + `tilesets/tilemap_1.png`.
