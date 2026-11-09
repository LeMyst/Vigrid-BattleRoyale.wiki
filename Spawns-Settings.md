# spawns_settings.json

`profiles\Vigrid-BattleRoyale\spawns_settings.json` · version 1 · **mission override: yes**

Where the lobby is, and where players without a spawn-selection pick land at the drop.

⚠️ **The default lobby position is a ChernarusPlus coordinate.** On any other map, put a `spawns_settings.json` with a new `spawn_point` in the mission's `Vigrid-BattleRoyale\` folder, or the lobby lands wherever that coordinate falls, often in the sea. See [Other maps & Expansion](Example-Other-Maps).

## Keys

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `1` | Do not edit |
| `spawn_point` | `[x, y, z]` | `[14829.2, 0, 14572.3]` | **Centre of the lobby.** Every player spawns here before the match. `y` (height) is computed from the terrain, so `0` is fine. Also where the lobby chickens appear. A point off the map or in water is reported at boot as a `[Spawns] lobby spawn_point …` warning |
| `radius` | float (m) | `50` | Lobby leash: a player further than this from `spawn_point` is put back near the centre. Admins are free to roam |
| `spawn_in_villages` | bool | `1` | Automatic spawns pick a town at random, weighted by size (capital ×5, city ×3, village ×1), and skip `avoid_city_spawn`. If no town qualifies, a random safe point is used |
| `spawn_in_first_zone` | bool | `1` | Only with `spawn_in_villages`: only consider towns that overlap the first circle. Off: towns anywhere on the map |
| `extra_spawn_radius` | int (m) | `250` | Margin added to the "town overlaps the first circle" test, so a town just outside it still qualifies |
| `avoid_city_spawn` | list of strings | `Camp_Shkolnik`, `Hill_Zelenayagora`, `Settlement_Kumyrna`, `Ruin_Voron`, `Settlement_Skalisty`, `Settlement_Novoselki`, `Settlement_Dubovo`, `Settlement_Vysotovo` | Map location names never used for automatic spawns (ChernarusPlus names) |

Automatic spawns apply to every player who made no valid pick in spawn selection, or to everyone when spawn selection is off ([Lobby settings](Lobby-Settings#spawn-selection)).

## Choosing a lobby position

Pick a quiet, flat spot away from the play area, such as a field or a clearing in a corner of the map:

1. Walk there with COT on a running server. COT's player list and teleport menu show your position as `x, y, z`.
2. Copy `x` and `z` into `spawn_point` (keep `y` at `0`).
3. Keep the spot at least `radius` metres from water and steep slopes.

Example (`mpmissions\<mission>\Vigrid-BattleRoyale\spawns_settings.json`):

```json
{
  "spawn_point": [14829.2, 0.0, 14572.3],
  "radius": 50.0,
  "spawn_in_villages": 1,
  "spawn_in_first_zone": 1,
  "avoid_city_spawn": ["Settlement_Dubovo", "Settlement_Vysotovo"]
}
```

## Gotchas

- **The random fallback always lands inside the first circle**, even with `spawn_in_first_zone` off. That key only widens the choice of *towns*. The fallback leaves the circle only if it holds no safe ground.
- Location names (`Settlement_…`, `Camp_…`) are the map's own class names. Every map has its own, so an `avoid_city_spawn` written for ChernarusPlus does nothing elsewhere.
- An empty list in a mission file keeps the profile's list; see [Configuration overview](Configuration-Overview#mission-overrides).
