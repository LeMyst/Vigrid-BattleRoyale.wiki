# pois_settings.json

`profiles\Vigrid-BattleRoyale\pois_settings.json` · version 4 · **mission override: yes**

Towns and villages ("points of interest") anchor the automatic spawns and the final circle. Their positions come from the map's own location labels, which often sit beside a town rather than on it. At boot, the mod moves each anchor onto the town's actual buildings. This file controls that, and lets you correct a town by hand.

The results are cached in the mission's `Vigrid-BattleRoyale\scan_cache.json`, so only the first boot after a change pays for the scan.

## Keys

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `4` | Do not edit |
| `override_poi_positions` | list | `[]` | Manual positions, which take precedence over everything else. Each entry is `{"poi_name": "<map location name>", "new_position": [x, z]}`. Height comes from the terrain. Malformed entries are skipped with a warning |
| `resolve_poi_from_buildings` | bool | `1` | Move each town's anchor onto its buildings at boot |
| `poi_resolve_types` | list of strings | `Capital`, `City`, `Village` | Which location **types** are resolved. Exact, case-sensitive. **An empty list means every type.** Maps that use other type names need their own list here |
| `poi_scan_radius_m` | float (m) | `350` | Search radius per pass; also caps the measured town size. At least 25 |
| `poi_scan_iterations` | int | `3` | Re-centring passes. Stops early when the anchor moves less than 15 m |
| `poi_min_buildings` | int | `5` | Fewer buildings than this keeps the label's position |
| `poi_max_shift_m` | float (m) | `350` | Rejects a result that moves the anchor further than this |
| `poi_extent_percentile` | float 0–1 | `0.8` | A town's size is the distance that covers this share of its buildings |
| `poi_extent_min_m`, `poi_extent_max_m` | float (m) | `60`, `500` | Clamp on a town's measured size |
| `poi_scan_exclude` | list of strings | `Wreck`, `Misc_Through`, `Toilet_Mobile`, `Wall_Gate`, `Pipe_`, `Misc_Fence` | Building class names containing any of these do not count as town buildings (case-sensitive). Changing it invalidates the cache |
| `poi_resolve_selftest` | int | `0` | Print a table of this many resolved towns to the log at boot. `0` = off |

## Example

Pin one town by hand and widen the resolved types (`mpmissions\<mission>\Vigrid-BattleRoyale\pois_settings.json`):

```json
{
  "override_poi_positions": [
    { "poi_name": "Settlement_Chernogorsk", "new_position": [6650.0, 2550.0] }
  ],
  "poi_resolve_types": ["Capital", "City", "Village", "Local"]
}
```

## Finding a map's location names and types

The names (`Settlement_Chernogorsk`) and types (`Capital`, `City`, `Village`, …) come from the map's `CfgWorlds` → `Names` config. Set `poi_resolve_selftest` to e.g. `50` and boot once: the log lists the resolved towns with their names. ChernarusPlus uses Capital / City / Village / Local / Camp / Hill / Ruin / Marine. A map with different type names resolves nothing until `poi_resolve_types` matches them.
