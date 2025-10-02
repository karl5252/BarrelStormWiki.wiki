# Patterns in BARRELSTORM

## Philosophy
I’m following a **data-driven approach**, inspired by Unity’s **ScriptableObjects**.  
Instead of hardcoding tank/enemy/mission logic in classes, I define their data in JSON or map properties (Tiled), and the runtime interprets it.

This keeps the implementation:
- **Lightweight** — minimal boilerplate code, configs drive behavior.
- **Lean** — easy to extend (just add data, no new code).
- **Decoupled** — systems read from definitions instead of each other.
- **Debuggable** — I can inspect data files directly without digging in compiled code.

---

## Benefits in context of BARRELSTORM
- Tanks = defined as *chassis/turret/propulsion modules* (data first, behaviors generic).
- Enemies = spawner config + AI params (intervals, patterns, health).
- Missions = JSON descriptors (win conditions, timers, objectives).
- Balance tweaks = change numbers in data, no redeploy of logic.

---

## Example: Enemy Definition (JSON)
```json
{
  "id": "tank_light",
  "health": 50,
  "speed": 2.0,
  "ai": "patrol",
  "weapons": ["cannon_light"],
  "drops": { "gold": 10, "medals": 0 }
}
