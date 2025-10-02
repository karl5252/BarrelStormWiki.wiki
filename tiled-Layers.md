# Map Layers

- **Terrain** — everything we drive on (collision for tanks and bullets depends on the tile).
- **Water** — water layer; collision only for vehicles, bullets pass through.
- **Forest** — bushes/trees; different Z-index (player can drive “under” it).
- **Rail** *(Object Layer)* — rails for trains. **FUTURE** (not required yet).
- **Spawn** *(Object Layer)* — spawners for enemies/players.

## Z-index (rendering order)
1. Terrain
2. Water
3. Forest (above tanks, so they appear under the foliage)
4. Logic objects (Spawn/Rail) — invisible in runtime
