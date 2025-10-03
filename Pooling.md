# Object Pooling

## Current Approach
For now, BARRELSTORM relies on **Phaser's built-in Physics Groups** as a lightweight pooling mechanism.  
- Example: bullets, explosions, spawn effects.  
- Objects are created once and re-used by enabling/disabling them.  
- Phaser handles group recycling automatically with `get()` / `killAndHide()` patterns.

This works well for small to medium object counts without custom logic.

---

## Why Pooling?
- **Performance**: avoids costly `new Sprite()` allocations mid-combat.  
- **GC Pressure**: less garbage collection = fewer frame drops.  
- **Consistency**: keeps object lifecycle predictable (`create → reuse → reset → disable`).

---

## Future Options
If performance requirements grow, we may switch to **custom pooling**:
- Dedicated `PoolManager` for fine-grained control over allocation.  
- Support for **multi-type pools** (different bullet classes, particle emitters, enemy units).  
- Better memory profiling / debugging (track pool sizes, reuse ratios).  
- Option to prewarm pools for specific waves (e.g., 100 projectiles ready for boss fight).  

---

## Tradeoffs
- **Phaser Groups**:  
  - ✅ Simple, integrated, good enough for early dev  
  - ❌ Limited flexibility if objects need complex reset logic  

- **Custom Pools**:  
  - ✅ Full control, better performance under extreme load  
  - ❌ More boilerplate and maintenance  

---

## Next Steps
- Continue with Phaser Groups while prototyping.  
- Re-evaluate if:
  - Frame drops appear when >1000 pooled objects are active, or  
  - Custom spawn logic (like enemy AI pooling) demands more control.  

---

> **Rule of thumb:**  
> *Use Phaser pools until they hurt. Build your own only when the profiler tells you to.*
