# Enemy Units – BARRELSTORM

Status key:  
- [x] Implemented / playable  
- [ ] Concept / in progress  

---

## Tanks

- [ ] **Scout Tank**  
  Fastest unit, instant rotation.  
  - **Damage:** Light  
  - **Reload:** Very high (spam fire)  
  - **HP:** Low  
  - **Weapon:** Small projectile orbs  
  - **Role:** Harassment / hit-and-run  

- [ ] **Heavy Tank**  
  Slowest tank, gradual turning (inertia-based).  
  - **Damage:** Heavy  
  - **Reload:** Low speed  
  - **HP:** High  
  - **Special:** Ignores ice sliding  
  - **Weapon:** Large projectile orbs  
  - **Role:** Frontline bruiser  

- [ ] **Plasma Tank**  
  Charging specialist.  
  - **Damage:** Devastating charged beam  
  - **Reload:** Requires stationary charge (lowest fire rate)  
  - **HP:** Medium  
  - **Special:** Weak rapid-fire beam vs scouts, vulnerable during charging  
  - **Weapon:** White-hot plasma beam  
  - **Role:** Area denial / burst DPS  

- [ ] **Laser Tank**  
  Precision shooter.  
  - **Damage:** High  
  - **Reload:** Instant-hit, lowest reload time (beam)  
  - **HP:** Low  
  - **Weapon:** Colored laser beam (player-colored)  
  - **Role:** Glass cannon sniper  

- [ ] **MRL Tank** (Multiple Rocket Launcher)  
  Mid-speed artillery.  
  - **Damage:** Superb (rockets/artillery)  
  - **Reload:** Longest reload time  
  - **HP:** Low  
  - **Weapon:** 3×2 spread rocket system  
  - **Special:** Click = close range rockets, Hold = long range artillery  
  - **Ammo Types:** HE, anti-armor, anti-structure, smoke  
  - **Role:** Area bombardment  

- [ ] **Builder Tank**  
  Utility / support unit.  
  - **Damage:** Melee only (dozer blade)  
  - **Reload:** Medium  
  - **HP:** Medium-low  
  - **Special:** Places temporary turrets with medium cannon  
  - **Role:** Terrain conversion / fortifications  

- [ ] **Minelayer Tank**  
  Tactical control.  
  - **Damage:** Mines (explosive, triggered by enemy contact)  
  - **Reload:** Medium  
  - **HP:** Low  
  - **Role:** Area denial / ambush  

---

## Turrets

- [x] **Basic Turret**  
  - **Movement:** None  
  - **Damage:** Medium  
  - **Reload:** High  
  - **HP:** High  
  - **Special:** Fires in 4–8 directions  
  - **Role:** Static defense  

- [ ] **Rail Tank (Tower)**  
  - **Movement:** Medium (restricted to train tracks)  
  - **Damage:** High  
  - **Reload:** Medium/Low  
  - **HP:** Medium  
  - **AI:** Similar to basic turret  
  - **Role:** Mobile defense / regional control  

---

## Summary Table

| Tank Type   | Speed   | Damage  | Reload | HP        | Special                        |
|-------------|---------|---------|--------|-----------|--------------------------------|
| Scout       | Fast    | Light   | High   | Low       | Hit & run                      |
| Heavy       | Slow    | Heavy   | Low    | High      | Inertia turn, ignores ice      |
| Plasma      | Slow    | Superb  | Lowest | Medium    | Charge beam, vulnerable charge |
| Laser       | Fast    | Super   | Lowest | Low       | Instant hit laser              |
| MRL         | Medium  | Superb  | Low    | Low       | Variable rockets, 3×2 spread   |
| Builder     | Medium  | Melee   | Medium | Med-Low   | Places turrets, terrain edit   |
| Minelayer   | Medium  | Mines   | Medium | Low       | Area denial (minefields)       |
| Basic Turret| None    | Medium  | High   | High      | Static defense                 |
| Rail Turret | Medium  | High    | Med/Lo | Medium    | Moves on rails, turret AI      |
