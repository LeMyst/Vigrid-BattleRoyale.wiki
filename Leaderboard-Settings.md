# leaderboard_settings.json

`profiles\Vigrid-BattleRoyale\leaderboard_settings.json` · version 1 · **mission override: no** (on purpose, so a mission cannot change the scoring)

The in-game leaderboard (F4) keeps separate solo and group tables, with matches, wins, kills and points per player. This file sets how points are scored and how long entries are kept. The data itself is in `profiles\Vigrid-BattleRoyale\leaderboard.json`.

## How a match is scored

Let **N** be the number of **groups** at the start of the match, and **rank** a group's finishing place (1 = winner).

```
weight = clamp(field_weight_scale × f(N), field_weight_min, field_weight_max)
credit = placement_floor + (1 − placement_floor) × ((N − rank) / (N − 1)) ^ placement_exponent
points = weight × credit + kill_points × kills
```

So winning a bigger match is worth more, placement credit falls off steeply below the top places, and each kill adds a flat bonus. A match with fewer than `min_ranked_groups` groups awards nothing.

## Keys

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `1` | Do not edit |
| `enable_leaderboard` | bool | `1` | Master switch. Off: nothing is recorded and the board is empty |
| `season` | int | `1` | Change it to start a new season. At the next boot the current ladder is archived to `leaderboard_s<old>.json` and a fresh one starts |
| `min_ranked_groups` | int | `4` | Matches with fewer groups award no points. Fewer than 2 is never ranked |
| `count_unranked_matches` | bool | `0` | Whether unranked matches still count towards a player's match total |
| `field_weight_mode` | int | `1` | f(N): `0` = flat (1), `1` = log2(N), `2` = √(N−1), `3` = N−1 |
| `field_weight_scale` | float | `25` | Multiplier. In log2 mode: the points added each time the field doubles |
| `field_weight_min`, `field_weight_max` | float | `1`, `200` | Clamp on the weight. With mode 3 and the default max, the weight stops growing from 9 groups on |
| `placement_exponent` | float | `2` | `1` = linear in placement. Higher values concentrate the points at the top |
| `placement_floor` | float 0–1 | `0` | Credit for last place |
| `kill_points` | float | `5` | Points per kill, not weighted by the field size |
| `leaderboard_top_rows` | int | `25` | Rows sent to players per table (at most 50) |
| `leaderboard_ttl_days` | int (days) | `90` | Players not seen for longer are dropped, when the file is loaded at boot. `0` = never |
| `leaderboard_max_entries` | int | `5000` | Keep only the best entries by total score, applied at boot. `0` or less = no cap |

## Worked example (defaults)

A 32-group match: the weight is 25 × log2(32) = 125.
- The winner gets 125 × 1 = **125** points, plus 5 per kill.
- A group finishing 8th gets 125 × (24/31)² ≈ **75** points.
- A group finishing 16th gets 125 × (16/31)² ≈ **33** points.

## Resetting

- **New season:** change `season`. The old ladder is archived, not deleted.
- **Wipe everything:** stop the server and delete `leaderboard.json`. It is **not** restored from `leaderboard.json.bak`, so deleting it really empties the ladder.
