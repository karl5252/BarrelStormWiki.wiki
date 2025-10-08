# BARRELSTORM – Tileset Reference

This page documents all relevant tiles and their gameplay properties.  
Tileset source: `tilesets/tilemap_1.png`

---



## Terrain Tiles

| Preview | Name     | Properties                                | Notes                  |
|---------|----------|-------------------------------------------|------------------------|
| <img width="64" height="64" alt="brick" src="https://github.com/user-attachments/assets/34c31286-cd57-41e8-9c8e-d6461efb9580" />| Brick      | `collides: true`<br>`destructible: true` | Breakable wall (bullets destroy) |
| <img width="64" height="64" alt="concrete" src="https://github.com/user-attachments/assets/cdc8e47c-0507-48b8-8d50-d39200a1efa3" /> | Concrete   | `collides: true`                           | Indestructible wall |
| <img width="64" height="64" alt="water" src="https://github.com/user-attachments/assets/bbca2e7b-fd02-4c6c-84fb-a388d8670649" /> | Water      | `type: "water"`                            | Blocks tanks, bullets pass through |
| <img width="64" height="64" alt="ice" src="https://github.com/user-attachments/assets/f9c82c53-a165-496e-b66f-8a6450016a82" /> | Ice        | `type: "ice"`                              | Slippery movement, no blocking |

---

## Spawner Icons

| Preview | Spawner Name   | Default Properties                              | Notes |
|---------|----------------|------------------------------------------------|-------|
| <img width="64" height="64" alt="turret_spawner" src="https://github.com/user-attachments/assets/bdc6e4ce-60a4-4678-b4a1-0a98d24e9036" />   | Turret Spawner   | `spawn_type: turret`<br>`team: red` | Enemy defense point |
| <img width="64" height="64" alt="spawner" src="https://github.com/user-attachments/assets/315e9d98-cfad-4724-a17c-440eaf5f2df1" /> | Berserker Spawner | `spawn_type: berserker`<br>`team: red` | Enemy assault unit |
| <img width="64" height="64" alt="spawner" src="https://github.com/user-attachments/assets/315e9d98-cfad-4724-a17c-440eaf5f2df1" />  | Player Spawner   | `spawn_type: player`<br>`player_id: X`<br>`team: blue` | Starting position |
|<img width="129" height="128" alt="image" src="https://github.com/user-attachments/assets/6c4fba8c-4ee2-4e05-bbfe-62e57ff85239" />| Chassis fabricator|`chassis_type: basic`<br> `timeout:30000`| Spawns chassis of given type, can be used as lure in defensive scenarios |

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
