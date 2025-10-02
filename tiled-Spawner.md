# Spawner Specification

Target: **data-driven** spawner (object + optional chevron icon), easy to debug.

## Object in Tiled
- Layer: **Spawn** (Object Layer)
- Shape: **Point** (or 64x64 rectangle; Point is cleaner)
- **Type:** `spawner`
- **Name:** `spawn_<uniqueName>` (e.g. `spawn_berserk_A1`)

### Required properties
| Key          | Type   | Example       | Description               |
|--------------|--------|---------------|---------------------------|
| `spawn_type` | string | `berserker`   | Enemy/player prefab ID    |
| `count`      | int    | `5`           | Total units to spawn      |
| `intervalMs` | int    | `1200`        | Time between spawns (ms)  |
| `delayMs`    | int    | `0`           | Start delay (ms)          |

### Optional properties
| Key         | Type   | Example      | Description                         |
|-------------|--------|--------------|-------------------------------------|
| `maxAlive`  | int    | `2`          | Max alive at the same time          |
| `team`      | string | `enemy`      | Faction                             |
| `trigger`   | string | `onEnter_A`  | Event that triggers spawning        |
| `pathId`    | string | `rail_alpha` | Patrol/rail path ID (**FUTURE**)    |
| `spreadPx`  | int    | `24`         | Random position spread              |

## Icon (chevron)
- Visual hint in Tiled = a tile with a chevron. **Optional**.
- Stable variant: keep it as a **Point object without `gid`**. (Icon can be temporary for editing only.)

## Runtime (Phaser)
1. Loader reads all objects with `type="spawner"`.
2. Validate required keys → warn and skip if missing.
3. `SpawnManager`:
   - Schedule based on `delayMs` / `intervalMs`
   - Enforce `maxAlive`
   - Subscribe to `trigger` events (if any)

## Quick test
- [ ] `count=3`, `intervalMs=1000`, `maxAlive=1` → spawns one at a time, new one only after the previous dies.
- [ ] With `trigger=onEnter_A` → nothing spawns until triggered.
