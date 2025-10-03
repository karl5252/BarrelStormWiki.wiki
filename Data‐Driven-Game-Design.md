# ADR-0002: Data-Driven Game Design

**Date:** 2025-10-03  
**Status:** Accepted  
**Owner:** Karol (“future me, don’t backslide”)

## Context
BARRELSTORM already treats most “content” as data:
- **WeaponConfig** – stats, firing modes, damage values
- **Stage configs** – spawn tables, power-up odds, map settings
- **Enemy configs** – chassis, turret, AI behavior
- **Tiled maps** – spawn points, terrain flags (`collides`, `destructible`), `type: water/ice`

The code acts as an **interpreter**:
- `TankTurret` doesn’t know “railgun” – it reads `firingMode: "charge"` and executes charge logic.
- Spawner has no `spawnBerserker()` – it consumes spawn tables and instantiates prefabs.

This mirrors pro engines (Unity **ScriptableObjects**, Unreal **DataAssets**, Godot **Resources**): engine = mechanism, configs = policy.

## Decision
Adopt a **data-driven architecture**:
- Treat the engine as a **runtime that interprets config** (JSON/JS objects now, JSON files later).
- All new content (weapons, enemies, missions, spawn behaviors) is introduced by **adding/editing data**, not writing new classes.
- Systems expose **generic parameters** and pull behavior from data.

### Minimal interface contract
- **Weapons**: `{ id, damage, cooldownMs, firingMode, projectileId, spread, aoeRadius }`
- **Enemies**: `{ id, chassisId, turretId, aiId, hp, speed, loot }`
- **Spawner** (object layer in Tiled): `{ spawn_type, count, intervalMs, delayMs, maxAlive?, team?, trigger?, pathId?, spreadPx? }`
- **Tiles** (tileset properties): `collides: bool`, `destructible: bool`, `type: "water"|"ice"|…`

## Rationale
- **Iteration speed**: new weapon/enemy = 10 lines of data, not a new class.
- **Separation of concerns**: **mechanism** (how) vs **policy** (what).
- **Designer-friendly**: Tiled + configs drive content without code changes.
- **Consistency**: one spawner, many behaviors via config.

## Consequences
**Pros**
- Faster prototyping & balance passes
- Fewer code paths to maintain
- Easier A/B experiments (swap configs)

**Cons / Risks**
- Up-front complexity in making systems generic
- Config validation becomes critical (bad data = weird bugs)
- Debugging shifts from “why code?” to “why data?”

## Scope
Applies to gameplay content: weapons, enemies, missions, spawn logic, pickups, tiles/terrain effects.  
Not forcing data-driven for low-level engine concerns (render loop, physics step, networking core).

## Examples

### Weapon (JSON sketch)
```json
{
  "id": "railgun_mk1",
  "firingMode": "charge",
  "chargeTimeMs": 700,
  "damage": 120,
  "cooldownMs": 900,
  "projectileId": "slug_heavy",
  "pierce": 2
}
```
Enemy assembled from components
```json
{
  "id": "berserker",
  "chassisId": "light_tracks",
  "turretId": "autocannon",
  "aiId": "rush_player",
  "hp": 80,
  "speed": 2.3
}
```
Spawner (Tiled object properties)
```ini
type=spawner
spawn_type=berserker
count=5
intervalMs=1200
maxAlive=2
delayMs=0
team=red
trigger=onEnter_A
```

## Migration Plan
1. **Keep MVP** spawner (dumb loop) for now.
2. Add a **config loader + schema validation** (e.g., Zod/ajv) for weapon/enemy/spawn data.
3. Replace infinite spawns with a **scheduler ** respecting `count/interval/maxAlive`.
4. Add **trigger bus** so spawners can subscribe to map events (`onEnter_X, onTimer_Y`).
5. Move in-code objects → external JSON (hot-reload later).

## Validation & Tooling
* Schema checks at startup; fail fast with readable errors.
* Dev overlay: press key to dump active config for selected unit.
* Golden tests: load sample configs, assert derived stats and scheduler timing.

## Alternatives Considered
* Hardcoded classes per enemy/weapon: fast initially, but explodes in maintenance and slows iteration.
* Scriptable behavior via embedded JS/DSL: powerful, but overkill right now; revisit if data isn’t enough.

## Decision Record / Exit Criteria
This ADR stands unless:
* Data layer starts duplicating complex logic better expressed as code, or
* Performance profiling shows config indirection as a proven bottleneck (then precompute/cache).

TL;DR: Engine = mechanism. Config = policy. We ship faster by changing data, not code.