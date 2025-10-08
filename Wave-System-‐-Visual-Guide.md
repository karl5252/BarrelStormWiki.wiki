# Wave System - Visual Guide

## The Problem You Encountered

```
Your Stage2 with waves:
╔════════════════════════════════════════╗
║  🎮 Player                             ║
║                                        ║
║  🔴 Map Enemy (from Tiled)             ║
║  🔴 Map Enemy                          ║
║  🔴 Map Enemy  (these respawn!)        ║
║  🔴 Map Enemy                          ║
║  ... (12 more)                         ║
║                                        ║
║  🎯 Wave Enemy 1 (from spawner)        ║
║  🎯 Wave Enemy 2 (don't respawn)       ║
║  🎯 Wave Enemy 3                       ║
╚════════════════════════════════════════╝

Total: 1 player + 12 map + 3 wave = 16 tanks!
Wave counter: "3 enemies remaining"
Reality: You see 15 enemies! ❌ CONFUSING!
```

## The Solution: Pure Wave Mode

```
Stage2 with pureWaveMode: true
╔════════════════════════════════════════╗
║  🎮 Player                             ║
║                                        ║
║                                        ║
║                                        ║
║  🎯 Wave Enemy 1                       ║
║  🎯 Wave Enemy 2                       ║
║  🎯 Wave Enemy 3                       ║
║                                        ║
║                                        ║
║                                        ║
╚════════════════════════════════════════╝

Total: 1 player + 3 wave = 4 tanks
Wave counter: "3 enemies remaining"
Reality: You see 3 enemies! ✅ CLEAR!
```

---

## Stage Type Comparison

### 🗺️ Map-Based Stage (Stage1 - Tutorial)

```javascript
spawnerConfig: {
    waveSystem: { enabled: false }
}
```

**What spawns:**
```
╔════════════════════════════════════════╗
║  🎮 Player (from Tiled)                ║
║                                        ║
║  🔴 Enemy 1 (from Tiled) ←─┐           ║
║  🔴 Enemy 2                │           ║
║  🔴 Enemy 3                │ Respawn!  ║
║  🔴 Enemy 4                │           ║
║  🏰 Turret 1               │           ║
║  🏰 Turret 2 ──────────────┘           ║
╚════════════════════════════════════════╝
```

**Behavior:**
- ✅ Enemies placed in Tiled map
- ✅ Enemies respawn on death
- ✅ Traditional level design
- ❌ No waves
- ❌ No wave progression

**Best for:** Exploration, story missions, traditional levels

---

### 🏟️ Pure Wave Stage (Stage2+ - Arena)

```javascript
spawnerConfig: {
    waveSystem: {
        enabled: true,
        pureWaveMode: true  // DEFAULT
    }
}
```

**What spawns:**
```
╔════════════════════════════════════════╗
║  🎮 Player (from Tiled)                ║
║                                        ║
║  Wave 1:                               ║
║  🎯 Enemy (from spawner) ← No respawn  ║
║  🎯 Enemy                              ║
║  🎯 Enemy                              ║
║                                        ║
║  Wave 2: (after Wave 1 complete)       ║
║  🎯 Enemy ×5                           ║
║  🏰 Turret ×2                          ║
╚════════════════════════════════════════╝
```

**Behavior:**
- ✅ Only player from map
- ✅ All enemies from waves
- ✅ Clear wave progression
- ✅ No respawning
- ✅ Clean kill tracking

**Best for:** Arena combat, survival, wave defense, score attack

---

### ⚔️ Hybrid Stage (Boss Fight)

```javascript
spawnerConfig: {
    waveSystem: {
        enabled: true,
        pureWaveMode: false  // EXPLICIT
    }
}
```

**What spawns:**
```
╔════════════════════════════════════════╗
║  🎮 Player (from Tiled)                ║
║                                        ║
║  👹 BOSS (from Tiled) ← Respawns!      ║
║                                        ║
║  Wave 1 Adds:                          ║
║  🎯 Minion (from spawner) No respawn   ║
║  🎯 Minion                             ║
║                                        ║
║  Wave 2 Adds: (after Wave 1 complete)  ║
║  🎯 Minion ×4                          ║
╚════════════════════════════════════════╝
```

**Behavior:**
- ⚠️ Map enemies AND wave enemies
- ⚠️ Map enemies respawn, wave enemies don't
- ⚠️ More complex tracking
- ⚠️ Potential confusion

**Best for:** Boss fights with adds, special missions

**Warning:** Use sparingly! Most stages should be pure wave OR pure map.

---

## Timeline Visualization

### Pure Wave Stage Progression

```
Start
  ↓
Player spawns alone
  ↓
[WAVE 1 START] ────────────────────┐
  ↓                                 │
3 enemies spawn                     │
  ↓                                 │
Player fights...                    │
  ↓                                 │
All 3 defeated ────────────────────┘
  ↓
[WAVE 1 COMPLETE!]
  ↓
5 second delay
  ↓
[WAVE 2 START] ────────────────────┐
  ↓                                 │
8 enemies spawn                     │
  ↓                                 │
Player fights...                    │
  ↓                                 │
All 8 defeated ────────────────────┘
  ↓
[WAVE 2 COMPLETE!]
  ↓
Continue...
```

### Map-Based Stage (No Waves)

```
Start
  ↓
All entities spawn
  ↓
┌──────────────────────┐
│ Player fights...     │
│   ↓                  │
│ Enemy defeated       │
│   ↓                  │
│ Enemy respawns ──────┘
│   ↓
│ Repeat forever
│ (or until objective)
└──────────────────────
```

---

## Configuration Cheatsheet

### ✅ DO THIS (Pure Wave)
```javascript
export class MyArenaStage extends BaseStage {
    constructor() {
        super('MyArenaStage', {
            mapKey: 'arena_empty',  // No enemies in map
            spawnerConfig: getSpawnerConfig('stage2')
        });
    }
}
```

### ❌ DON'T DO THIS (Confusion)
```javascript
export class MyStage extends BaseStage {
    constructor() {
        super('MyStage', {
            mapKey: 'level_full_of_enemies',  // 12 enemies!
            spawnerConfig: {
                waveSystem: {
                    enabled: true,
                    // Missing pureWaveMode: true
                    // Result: Only player spawns, map enemies ignored
                    // But map design is confusing!
                }
            }
        });
    }
}
```

### ⚠️ ADVANCED (Hybrid - Use Carefully)
```javascript
export class BossStage extends BaseStage {
    constructor() {
        super('BossStage', {
            mapKey: 'boss_arena',  // Boss in map
            spawnerConfig: {
                waveSystem: {
                    enabled: true,
                    pureWaveMode: false,  // EXPLICIT!
                    waves: [/* minion waves */]
                }
            }
        });
    }
}
```

---

## Map Design Tips

### For Pure Wave Stages

**IMPORTANT: You still need spawn positions in your map!**

The wave system needs to know WHERE to spawn enemies, even though it doesn't spawn them at the start.

**Tiled Map Layout:**
```
✅ DO include:
- Player spawn (1) ← Spawns at start
- Enemy spawn positions (3-5) ← Used by wave spawner, NOT spawned at start
- Terrain features
- Destructible walls
- Cover objects
- Powerup spawn points

❌ DON'T include:
- Too many spawn positions (keep it reasonable)
```

**Example arena_wave.tmx:**
```
Object Layer: Spawn
├─ Object 1: Player Spawn
│  ├─ Class: spawn_point
│  ├─ Properties:
│  │  ├─ team: "blue"
│  │  └─ player_id: 1
│  └─ Position: Center of map
│
├─ Object 2: Enemy Spawn Point 1
│  ├─ Class: spawn_point
│  ├─ Properties:
│  │  ├─ spawn_type: "berserker"
│  │  └─ team: "red"
│  └─ Position: Top-left corner
│
├─ Object 3: Enemy Spawn Point 2
│  ├─ Class: spawn_point
│  ├─ Properties:
│  │  ├─ spawn_type: "berserker"
│  │  └─ team: "red"
│  └─ Position: Top-right corner
│
├─ Object 4: Enemy Spawn Point 3
│  ├─ Class: spawn_point
│  ├─ Properties:
│  │  ├─ spawn_type: "berserker"
│  │  └─ team: "red"
│  └─ Position: Bottom-left corner
│
└─ Object 5: Enemy Spawn Point 4
   ├─ Class: spawn_point
   ├─ Properties:
   │  ├─ spawn_type: "turret"
   │  └─ team: "red"
   └─ Position: Bottom-right corner

Tile Layer: Terrain
├─ Walls around edges
├─ Cover in middle
└─ Destructible elements

Tile Layer: Forest (optional)
└─ Visual variety
```

**What Happens:**
1. **At stage start**: Only player spawns at Object 1
2. **When Wave 1 starts**: Wave enemies spawn at Objects 2-5 (randomly chosen)
3. **When Wave 2 starts**: More enemies spawn at Objects 2-5 again
4. The spawn positions are REUSED for each wave

---

## Decision Flow

```
Creating a new stage?
  ↓
What's the gameplay?
  ↓
  ├─ Exploration / Story → Map-Based
  │   └─ enabled: false
  │
  ├─ Arena / Survival → Pure Wave ⭐ RECOMMENDED
  │   ├─ enabled: true
  │   └─ pureWaveMode: true (default)
  │
  └─ Boss Fight → Consider Hybrid
      ├─ enabled: true
      ├─ pureWaveMode: false
      └─ Add visual indicators
```

---

## Summary

| Mode | Map Enemies | Wave Enemies | Respawning | Complexity |
|------|-------------|--------------|------------|------------|
| **Map-Based** | ✅ Yes | ❌ No | ✅ Yes | 🟢 Simple |
| **Pure Wave** | ❌ No | ✅ Yes | ❌ No | 🟢 Simple |
| **Hybrid** | ✅ Yes | ✅ Yes | ⚠️ Mixed | 🔴 Complex |

**Recommendation:** Use Pure Wave mode for 90% of stages. It's clean, clear, and players understand it immediately.