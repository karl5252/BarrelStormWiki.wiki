# Physics and Projectile System Refactor:
Extracted projectile creation logic into a new ProjectileManager class, which handles pooling, configuration, and delegates physics setup to PhysicsManager. (game/src/game/ProjectileManager.js)
Added physics-only configuration and effect methods to PhysicsManager, such as configureProjectilePhysics, applyIcePhysics, and applyPushback, and removed projectile creation logic from this class. (game/src/game/PhysicsManager.js) [[1]](https://github.com/karl5252/BarrelStorm/pull/5/files#diff-b97ae6f8ad34f3c1213172c5a13aa211643131008b38c9683b593446f408d143L1-L10) [[2]](https://github.com/karl5252/BarrelStorm/pull/5/files#diff-b97ae6f8ad34f3c1213172c5a13aa211643131008b38c9683b593446f408d143L30-L242)

# Weapon System Improvements:
Introduced a new WEAPON_CONFIG object to centralize weapon stats and properties, making it easy to add or modify weapons and their effects. (game/src/game/config/WeaponConfig.js)
Added hotkey support for weapon switching and turret swapping to PlayerTank, allowing players to change weapons using number keys and providing visual feedback on turret swaps. (game/src/game/entities/PlayerTank.js)

# Codebase Maintenance:
Cleaned up and clarified comments and naming in PhysicsManager and Tank classes for better maintainability and readability. (game/src/game/PhysicsManager.js, game/src/game/entities/Tank.js) [[1]](https://github.com/karl5252/BarrelStorm/pull/5/files#diff-b97ae6f8ad34f3c1213172c5a13aa211643131008b38c9683b593446f408d143L19-R16) [[2]](https://github.com/karl5252/BarrelStorm/pull/5/files#diff-6c3e91cbfa450098a246dd6b387c80896aff4c300cbb83db03ea3f0cb6249a97L1-R2)
Build Script Simplification:

Updated package.json scripts to remove unnecessary relative paths to binaries, simplifying development and build commands. (game/package.json)## 