# Spawner Notes (WIP)

## Current State
- Implementation = dumb loop:
  - Reads objects from `Spawn` layer (name starts with `spawn_`).
  - Uses `spawn_type` property only.
  - Spawns indefinitely → no limit, no pacing, no triggers.
  - Tanks pile up until FPS dies.

This is **MVP only**, for testing tilemaps and collisions.

---

## Planned Upgrade (Future Self – don’t forget!)
Spawner should evolve into a **data-driven system** with these properties:

| Property     | Type   | Example   | Purpose                           |
|--------------|--------|-----------|-----------------------------------|
| `spawn_type` | string | `turret`  | What unit to spawn                |
| `count`      | int    | `5`       | How many total units to spawn     |
| `intervalMs` | int    | `1000`    | Time between spawns (ms)          |
| `maxAlive`   | int    | `2`       | Cap: max units alive at once      |
| `delayMs`    | int    | `5000`    | Delay before first spawn (ms)     |
| `team`       | string | `red`     | Faction assignment                |
| `trigger`    | string | `onEnter` | Event name to trigger spawning    |
| `pathId`     | string | `rail_1`  | Path assignment (for patrolling)  |

---

## Why Data-Driven?
- Stops infinite spam → pacing is predictable.
- Allows scenario design (waves, timed events, defense missions).
- Reusable across maps → one code path, many configs.
- Closer to Unity-style **ScriptableObject** design (lightweight + lean).

---

## Migration Plan
1. Keep current dummy spawner (for fast testing).
2. Add parser for extra properties (non-breaking).
3. Replace infinite loop with scheduler that respects `count` / `interval` / `maxAlive`.
4. Add event system (`trigger` hooks).
5. Deprecate chevron-tile → use **Point object** with properties only.
