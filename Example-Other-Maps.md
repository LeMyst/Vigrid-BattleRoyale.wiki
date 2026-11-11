# Example: other maps & running alongside Expansion

The mod's built-in defaults are ChernarusPlus values: the lobby position, the town lists and the circle sizes. Every other map needs a few per-map overrides. They go in that map's mission folder, so one profile serves every map you rotate through.

## What changes per map

| What | File | Why |
|---|---|---|
| **Lobby position** (required) | `spawns_settings.json` → `spawn_point`, `radius` | The default coordinate is a ChernarusPlus field. On another map the lobby lands wherever that point falls, often in the sea |
| **Circle sizes** | `zone_settings.json` → `scale_sizes_to_world` (or your own `static_sizes`) | The default sizes are tuned for a 15360 m map |
| **Town types** | `pois_settings.json` → `poi_resolve_types` | Spawns and the final circle need the map's own location types (`Capital` / `City` / `Village` on ChernarusPlus) |
| **Town names to avoid** | `spawns_settings.json` → `avoid_city_spawn`, `zone_settings.json` → `end_avoid_city` | ChernarusPlus names match nothing elsewhere. Harmless, but they don't exclude anything on your map |
| **Surfaces** | `zone_settings.json` → `avoid_surface_types` | The defaults are Namalsk's sea and lake ice. Add any surface a circle must not centre on |
| **Loot table** | the mission's `db\` files | See [Mission files](Mission-Files) |

## The per-map files

Three files in `mpmissions\<mission>\Vigrid-BattleRoyale\`. The lobby coordinate below is a **placeholder**: `[0.0, 0.0, 0.0]` is a map corner, so replace it before starting the server.

`spawns_settings.json`:

```json
{
  "spawn_point": [0.0, 0.0, 0.0],
  "radius": 50.0,
  "spawn_in_villages": 1,
  "spawn_in_first_zone": 1,
  "avoid_city_spawn": ["Settlement_Example"]
}
```

`zone_settings.json`:

```json
{
  "scale_sizes_to_world": 1,
  "reference_world_size": 15360,
  "end_avoid_city": ["Settlement_Example"],
  "zone_selftest_runs": 200
}
```

`pois_settings.json`:

```json
{
  "poi_resolve_types": ["Capital", "City", "Village"],
  "poi_resolve_selftest": 50
}
```

### How to fill them in

1. **Lobby position.** Boot the server once with the mission. Join, walk or fly with COT to a quiet, flat spot away from the towns, and read your position in COT (`x, y, z`). Copy `x` and `z` into `spawn_point`, keeping `y` at `0`. Restart and check that everyone spawns there.
2. **Circle sizes.** `scale_sizes_to_world: 1` keeps the final circle as configured and scales the larger circles to the map's real size, so nothing else is needed. To size them by hand, aim for an opening radius of about `0.22 × world size` ([Zone settings](Zone-Settings#tuning-guide)).
3. **Town types and names.** `poi_resolve_selftest: 50` makes the first boot log the towns it resolved, with their names. If it resolves nothing, the map uses other type names: set `poi_resolve_types` to `[]` (every type) to see them all, then narrow it down, and set `end_village_types` in `zone_settings.json` to the same town types. Names to avoid go in `avoid_city_spawn` and `end_avoid_city`.
4. **Check the circles.** `zone_selftest_runs: 200` makes the boot generate 200 throwaway circle chains and log how many failed and how far the final circle moves. A map with a lot of water or ice may need `zone_min_land_fraction` lowered, or a smaller opening circle. Set both self-tests back to `0` once you are happy.

### Map notes

| Map | BR mission | Notes |
|---|---|---|
| ChernarusPlus | `Vanilla.ChernarusPlus` | The defaults; nothing to change |
| Namalsk | `BattleRoyale.Namalsk` | Needs the Namalsk map mods. The default `avoid_surface_types` already exclude its sea and lake ice |
| Sakhal | (build one from Bohemia's stock Sakhal mission) | 15360 m, the same size as ChernarusPlus, so the default circle sizes fit. Very watery: zone generation varies a lot, so run the self-test |
| Banov | `BattleRoyale.Banov` | Needs the Banov map mod; its mission adds a `types_extra` loot folder |
| TakistanPlus | `Offline.TakistanPlus`, `CommunityOffline.TakistanPlus` | Needs the TakistanPlus mods. The mod skips its weather randomisation on this map |
| Livonia | (build one from Bohemia's stock mission) | 12800 m: about 2800 m for the opening circle, or `scale_sizes_to_world` |

Load the map's own mods **before** `@DayZ-BattleRoyale` in `-mod=`, and add their keys to `keys\`.

## Running alongside DayZ Expansion

DayZ Expansion is optional on the current mod; only DayZ-Expansion-Core is listed as a Workshop requirement ([Installing the server](Installing-the-Server#about-dayz-expansion)). Loading more of it is supported, for airdrops or for its vehicles and items.

**`-mod=` order: Battle Royale after every Expansion mod.**

```
"-mod=@CF;@Dabs Framework;@Community-Online-Tools;@DayZ-Expansion-Licensed;@DayZ-Expansion-Bundle;@DayZ-Expansion-Animations;@DayZ-BattleRoyale"
```

Use the Expansion items you actually want, with each one's own required items, and copy their keys. What you gain and what to switch off:

| Topic | What to do |
|---|---|
| **Airdrops** | Need Expansion's missions module. With it loaded, `airdrop_enabled` in [General settings](General-Settings) gives one drop per round. The BR missions carry `expansion\missions\Airdrop_Random_*.json` |
| **Expansion's safe zone** | Turn it **off**: `"Enabled": 0` in the mission's `expansion\settings\SafeZoneSettings.json`. Otherwise it stacks on the mod's lobby truce and blocks aiming, melee and all damage |
| **Expansion's auto-run** | Also bound to Z, like the mod's auto-run. Set `EnableAutoRun` to `0` in Expansion's general settings, or rebind one |
| **Expansion's kill feed** | Suppressed automatically while the mod's kill feed runs (`suppress_other_killfeeds`) |
| **Expansion's map and markers** | The mod has its own map (M). Expansion's map markers are separate |
| **Vehicles** | The mod's SpawnCarFull addon fills Central Economy vehicles' fuel and fluids, and skips other mods' vehicle spawn setup, Expansion's included ([Optional addons](Optional-Addons)) |
| **Contaminated areas** | The BR missions' `expansion\` folder has `ContaminatedArea_*.json` files for the Expansion missions module. Leave them out if you don't want them |

If something misbehaves only with Expansion loaded, check the order first: `@DayZ-BattleRoyale` must come last.
