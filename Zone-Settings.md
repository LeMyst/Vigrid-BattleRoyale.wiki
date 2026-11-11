# zone_settings.json

`profiles\Vigrid-BattleRoyale\zone_settings.json` · version 10 · **mission override: yes**

The play area: how many circles, how big, how long each round lasts, how much the outside hurts, where the endgame goes, the hot-zone markers, and whether the circles are drawn on the ground. It is the setting most worth overriding per map, in `mpmissions\<mission>\Vigrid-BattleRoyale\zone_settings.json`.

## How circles and rounds work

A match plays a chain of circles, each inside the previous one. Every round:
1. announces the next circle (the "future" zone, drawn on the map);
2. **locks it at 80 % of the round's length**, after which being outside it hurts;
3. hands over to the next round.

After the last circle's round comes a **final round**. It lasts `static_timers[0]` again, but at its halfway point the play area **closes completely**: everyone is outside the zone and takes full damage until one group is left. Circle positions are generated fresh every match.

### The three arrays are ordered smallest circle first

`static_sizes`, `static_timers` and `min_players` are **parallel lists, smallest circle first**:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| `static_sizes` (radius, m) | 35 | 140 | 562 | 1125 | 2250 | 3375 | 4500 |
| `static_timers` (s) | 155 | 260 | 307 | 495 | 495 | 495 | 495 |
| `min_players` | 10 | 10 | 10 | 11 | 22 | 33 | 44 |

**`num_zones` takes that many entries from the small end.** With the default 6, the match uses indexes 0–5, and the 4500 m entry is never played. Lowering `num_zones` drops the **largest** circles and always keeps the endgame.

Rounds count the other way: **zone 1 is the largest circle played** (index `num_zones − 1`), and the last zone is index 0.

### The starting circle depends on the player count

With `use_dynamic_zones` on (the default), a small match skips the large opening circles. The match opens on the largest circle whose `min_players` is **strictly less** than the number of players. However few players there are, it never skips so many that fewer than `min_zone_num` circles are left.

With the defaults (6 circles, `min_zone_num` 4):

| Players at the start | Opening circle (radius) | Circles played |
|---|---|---|
| 34 or more | 3375 m | 6 |
| 23–33 | 2250 m | 5 |
| 2–22 | 1125 m | 4 (capped by `min_zone_num`) |

Before round 1 comes the warm-up, `round_duration_minutes × 30` seconds (150 s by default; see [General settings](General-Settings)).

## Keys

### Circles and rounds

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `10` | Do not edit |
| `num_zones` | int | `6` | Number of circles. Clamped at boot: to the shortest of the three arrays, to the part of `static_sizes` that strictly increases, to circles that fit the map, and to at least 1. The log says when it clamps; your file keeps its value |
| `static_sizes` | list of floats (m) | see table | Circle **radii**, smallest first. Must strictly increase. Index 0 must be above 0; otherwise 35 m (or half of index 1) is used, with a warning |
| `static_timers` | list of ints (s) | see table | Round lengths, smallest circle first. A round gets up to 120 s extra when its circle lands 600 m or more from the previous one; the opening round never does |
| `min_players` | list of ints | see table | Players needed to **open** on this circle (with `use_dynamic_zones`). Ignored when `derive_zone_ladder` is on |
| `use_dynamic_zones` | bool | `1` | Pick the opening circle from the player count (above). Off: always open on zone 1 |
| `min_zone_num` | int | `4` | Minimum number of circles always played. Clamped to at least 1 |
| `shrink_type` | int | `3` | `3` = rounds last `static_timers`. Any other value (`1`, `2`, `4`) makes every round last `round_duration_minutes` from [general settings](General-Settings). **Circle sizes always come from `static_sizes`**, whatever this says |
| `zone_notification_minutes` | list of ints | `[1, 2]` | Minutes before a lock or a new circle at which players are warned. `[]` = no minute warnings |
| `zone_notification_seconds` | list of ints | `[30, 10]` | The same, in seconds |

### Damage

| Key | Type | Default | Effect |
|---|---|---|---|
| `enable_zone_damage` | bool | `1` | Being outside the locked circle hurts |
| `zone_damage_tick_seconds` | int (s) | `5` | Time between damage ticks. Stepping back inside does not reset the timer instantly; it recovers gradually |
| `zone_damage_delta` | float 0–1 | `0.1` | **Share of max health** removed per tick. In normal rounds it is scaled by `zone number / num_zones`, so early rounds hurt less. The final round deals it in full |

### Where the circles go

| Key | Type | Default | Effect |
|---|---|---|---|
| `end_in_villages` | bool | `1` | The final circle is seeded on a map location of an `end_village_types` type |
| `end_village_types` | list of strings | `Capital`, `City`, `Village` | Map location **types** the final circle may be seeded on (with `end_in_villages`). `[]` = any type. If no usable location on the map has one of these types, the boot log warns and any location is used. Added in version 10: an older file gains the defaults at the next boot |
| `end_avoid_type` | list of strings | `DeerStand`, `FeedShack`, `Marine` | Map location **types** never used as a final-circle seed (with `end_in_villages`) |
| `end_avoid_city` | list of strings | `Camp_Shkolnik`, `Ruin_Voron`, `Settlement_Skalisty` | Map location **names** never used as a seed. ChernarusPlus names; harmless on other maps |
| `restrict_final_zone` | bool | `0` | Keep the final circle inside `final_zone_polygon` |
| `final_zone_polygon` | list of strings | `[]` | Polygon corners as `"x y z"` strings, e.g. `"7500 0 7500"` |
| `restrict_first_zone`, `first_zone_polygon` | | `0`, `[]` | **Deprecated**, only read to migrate old files: a profile file before version 2, or a mission file at version 1 or with no `version`. From version 2 on they are ignored with a warning. They always restricted the *final* circle |
| `zone_min_land_fraction` | float 0–1 | `0.6` | Share of a candidate circle that must be dry land |
| `avoid_surface_types` | list of strings | `nam_seaice`, `nam_lakeice_ext` | Ground surfaces a circle centre (and an airdrop) may not sit on, in addition to water. The defaults are Namalsk's sea and lake ice |
| `allow_zone_size_flex` | bool | `1` | Let a squeezed circle grow slightly for one match rather than take a much worse position. Bounded: 25 % of its span, 400 m |
| `zone_generation_seed` | int | `0` | `0` = random each match (the seed is logged). Any other value replays the same layout, **and also fixes loot, weather and spawns**, because it seeds the server's global random generator. For testing |

### Sizing to the map

| Key | Type | Default | Effect |
|---|---|---|---|
| `scale_sizes_to_world` | bool | `0` | Scale the circles to this map's size: the final circle stays as configured, and every larger radius's distance from it is multiplied by `world size / reference_world_size` |
| `reference_world_size` | int (m) | `15360` | The map size `static_sizes` was tuned for (ChernarusPlus) |

### Derived timers and ladder (advanced)

| Key | Type | Default | Effect |
|---|---|---|---|
| `derive_timers_from_geometry` | bool | `0` | Compute round lengths from the distance players must travel (6 m/s, lock at 80 %, plus 125 s, clamped to 60–900 s) instead of `static_timers`. The opening round is priced as a loot round; the final round keeps `static_timers[0]`. Only with `shrink_type` 3 |
| `derive_zone_ladder` | bool | `0` | Compute `min_players` from each circle's size and building density, and lower `num_zones` to the circles that fit `zone_opening_world_fraction`. Runs a one-time building scan at first boot (about 40 s), cached in the mission's `scan_cache.json` |
| `zone_metres_per_player` | float (m) | `102.3` | Opening radius per player (10–2000) |
| `zone_min_players_floor` | int | `10` | Lowest derived `min_players` |
| `zone_loot_density_weight` | float 0–1 | `1.0` | `0` = size only (reproduces the default `min_players` exactly), `1` = fully weighted by building density. A loot-rich circle asks for **more** players before opening on it |
| `zone_loot_factor_min`, `zone_loot_factor_max` | float | `0.5`, `1.5` | Clamp on the density factor |
| `zone_opening_world_fraction` | float | `0.22` | Largest opening radius as a fraction of the map size |
| `bound_match_duration` | bool | `0` | Move the opening circle so the match lasts about `match_seconds_per_player × players`, within the bounds below |
| `match_seconds_per_player` | float (s) | `45` | |
| `match_min_seconds`, `match_max_seconds` | int (s) | `1080`, `2700` | 18 to 45 minutes |

### Hot zones (map markers)

Purely cosmetic: circles drawn on the map, the minimap and the spawn-selection map, to point players at high-loot areas. They do not affect loot, damage or the play area.

| Key | Type | Default | Effect |
|---|---|---|---|
| `hot_zone_centers` | list of strings | `[]` | Centres as `"x y z"` strings (`y` is ignored) |
| `hot_zone_radii` | list of floats (m) | `[]` | One radius per centre. Entries with a radius ≤ 0, an unreadable centre, or a centre off the map are dropped |
| `hot_zone_margin_m` | float (m) | `0` | A hot zone is shown only if it reaches within this distance of the opening circle. Shown from spawn selection onward, never in the lobby |

### Circles on the ground

Each client draws the circles on the terrain itself, so nothing extra goes over the network: a blue band for the circle in play and a white band for the next one, the same colours as the map. Only the part within 250 m of the player's camera is drawn, so spectators see it too.

| Key | Type | Default | Effect |
|---|---|---|---|
| `show_ground_rings` | bool | `1` | `0` turns the bands off; the map and the HUD still show the circles. Sent to each player when they connect, so a change needs a server restart. Added in version 9: an older file gains it, switched on, at the next boot |

### Diagnostics

| Key | Type | Default | Effect |
|---|---|---|---|
| `zone_selftest_runs` | int | `0` | At boot, generate this many throwaway circle chains and log how many failed, how much backtracking each needed and how widely the final circle moves. About 5–9 ms per run. **`200` answers "can this configuration get stuck on this map?" in one boot** |
| `zone_ladder_selftest_players` | int | `0` | At boot, walk player counts 1…N and log the opening circle, circle count and estimated match length for each |

## Tuning guide

- **Size the opening circle to the map: aim for `r_max ≈ 0.22 × world size`.** Past 0.25 the opening circle has so little room that its centre lands in the same place every match, and the server warns. ChernarusPlus and Sakhal are 15360 m, so 3375 m is right; Livonia (12800 m) wants about 2800 m. `scale_sizes_to_world: 1` does this automatically.
- **Misconfiguration is clamped, not fatal.** A bad `num_zones` or array boots with a warning and a smaller ladder. Read the server log after changing this file, then run `zone_selftest_runs: 200` once.
- **Total travel does not depend on the number of circles**, only on the largest and smallest radius. More circles change the pacing, not how far the zone can move.

Two alternative curves, to copy in whole (all three arrays together):

**A — smoothed, 6 circles, about 35 min.** The shipped curve drops from 562 m to 140 m in one round. This moves the sharpest step to the last round, where the travel is short.

```json
{
  "num_zones": 6,
  "static_sizes": [40, 150, 450, 1050, 2200, 3375, 4500],
  "static_timers": [120, 150, 260, 495, 510, 420, 495],
  "min_players": [10, 10, 10, 11, 22, 33, 44]
}
```

**B — PUBG-like, 8 circles, about 32 min.** A steady ~0.6 shrink ratio: more, shorter rounds and more rotations.

```json
{
  "num_zones": 8,
  "static_sizes": [60, 170, 320, 540, 880, 1400, 2200, 3375],
  "static_timers": [90, 90, 90, 150, 225, 345, 505, 360],
  "min_players": [10, 10, 10, 10, 14, 22, 33, 44]
}
```

Hot zones example:

```json
{
  "hot_zone_centers": ["4800 0 9800", "12000 0 12600"],
  "hot_zone_radii": [400, 300],
  "hot_zone_margin_m": 0
}
```

## Gotchas

- **The arrays are smallest first.** Writing them largest first produces a non-increasing `static_sizes`, which clamps the match to a single circle.
- **`round_duration_minutes` is not the round length** with `shrink_type` 3. Round lengths are `static_timers`.
- **Change all three arrays together.** A shorter array silently lowers `num_zones`.
- **A fixed `zone_generation_seed` also fixes loot and weather**, since it seeds the server's global random generator. Leave it at `0` in production.
