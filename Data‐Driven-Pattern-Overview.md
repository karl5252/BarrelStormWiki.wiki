# Data-Driven Pattern Overview

## Concept
BARRELSTORM follows a **data-driven design** approach.  
- **Code = interpreter** (mechanism: movement, firing, AI, spawning)  
- **Data = content** (policy: which weapons, which enemies, spawn rules, terrain flags)

This separates *how things work* from *what things do*.

---

## Current Data Sources
- **WeaponConfig** → weapon stats, firing modes, projectile links  
- **Enemy Configs** → chassis, turret, AI profile, stats  
- **Stage Configs** → spawn tables, power-up chances, mission objectives  
- **Tiled Maps** → spawn points, terrain properties (`collides`, `destructible`, `type: water/ice`)  

---

## Why It Matters
- **Iteration Speed**: new weapon/enemy = add/edit config, no code required  
- **Maintainability**: fewer hardcoded classes, more reusable systems  
- **Designer-Friendly**: content can be tuned outside of the engine code  
- **Industry-Proven**: mirrors Unity ScriptableObjects, Unreal DataAssets, Godot Resources  

---

## Example
- Turret doesn’t “know” what a *railgun* is — it reads `firingMode: "charge"` and executes charge logic.  
- Spawner doesn’t have `spawnBerserker()` — it reads `spawn_type: "berserker"` and instantiates accordingly.  

---

## Tradeoffs
**Pros**
- Fast prototyping and balancing  
- Clear separation of mechanism vs policy  
- Extensible with minimal code changes  

**Cons**
- More upfront design effort to make systems flexible  
- Config validation is critical (bad data = weird runtime bugs)  
- Debugging shifts toward data issues  

---

## Next Steps
- Move configs fully into JSON files (not just JS objects).  
- Add schema validation (Zod/ajv) to catch bad data early.  
- Expand spawner system to respect `count`, `interval`, `maxAlive`, and triggers.  

---

> **Rule of thumb:**  
> *If you’re writing code for “what enemy spawns” or “what weapon stats are” — stop. That belongs in data.*
