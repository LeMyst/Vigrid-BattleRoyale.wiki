# lobby_settings.json

`profiles\Vigrid-BattleRoyale\lobby_settings.json` · version 6 · **mission override: yes**

When a match starts, forced team size, spawn selection, what players carry in the lobby, and the lobby chickens. The lobby's position and radius are in [`spawns_settings.json`](Spawns-Settings).

## Starting the match

Nothing can start before **the lobby has been open for `min_waiting_time` seconds**. On a server that restarts between matches, that is effectively the time since boot. After that, three things can start a match:

| Path | Fires when |
|---|---|
| **Ready-up vote** (`use_ready_up` = 1) | At least `minimum_players` players have finished loading, there are **at least two groups**, and `ready_up_percent` of **all** connected players have pressed **F1**. While the lobby is not full, `min_waiting_time_not_full` must also have passed since the first player joined |
| **Autostart** (`autostart_enabled`, *and* `use_ready_up` = 1) | At least 2 players are ready, and the ready count ≥ `maxPlayers − maxPlayers × (seconds since the first player joined) / autostart_delay`. A full lobby where everyone is ready starts at once, and the requirement falls to zero after `autostart_delay`. **This path checks neither `minimum_players` nor the group count.** It is the safety valve that guarantees a match eventually runs |
| **No vote** (`use_ready_up` ≠ 1) | At least `minimum_players` players have finished loading, there are at least two groups, and the lobby is full or `min_waiting_time_not_full` has passed. Autostart is ignored in this mode |

Once a path fires, the start waits up to 30 s for players who are still on a loading screen, then goes ahead anyway.

`manual_start` = 1 suppresses all three: only an admin's **Start Match Now** in the COT panel starts the match, and even that needs two groups. An admin can also hold or release the lobby at runtime from the panel ([Admin guide](Admin-Guide)).

`maxPlayers` comes from [`serverDZ.cfg`](ServerDZ-cfg).

## Keys

### Start conditions

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `6` | Do not edit |
| `minimum_players` | int | `10` | Players (finished loading) needed before the vote or the no-vote path can start a match. Autostart ignores it |
| `use_ready_up` | int | `1` | `1` = ready-up vote with F1. Any other value disables the vote **and autostart** |
| `ready_up_percent` | float 0–1 | `0.8` | Share of **all** connected players, including those still loading, that must be ready |
| `min_waiting_time` | float (s) | `300` | Minimum time the lobby stays open before a match can start. Counted from when the lobby opened |
| `time_to_start_match_seconds` | int (s) | `30` | Length of the countdown once the match is decided. The server locks when it begins |
| `min_waiting_time_not_full` | float (s) | `0` | While the lobby is not full, the match may not start until this long after the **first player joined**. `0` = off. Not applied to autostart. Stops a handful of early players from voting a 60-slot server into a match before it fills |
| `autostart_enabled` | bool | `1` | The autostart curve described above. Needs `use_ready_up` = 1 |
| `autostart_delay` | float (s) | `750` | Time, from the first player joining, until the autostart requirement reaches zero |
| `manual_start` | bool | `0` | `1` = the lobby waits for an admin. The boot value of the admin hold |

### Forced team size

These work with the [Party addon](Party-Settings), which must be enabled.

| Key | Type | Default | Effect |
|---|---|---|---|
| `min_party_size` | int | `1` | `1` = off; everyone who did not form a party plays solo. `2` or more: when the lobby closes, parties smaller than this are topped up, then the remaining solo players are grouped at random (which also picks each new party's leader). Existing parties at the right size are never touched. Clamped to 1–16. It never reduces the match below two teams, so someone may stay short-handed (the log says so) |
| `min_party_remainder` | int | `0` | What to do with the few players left over: `0` = add them to the smallest team, which **can exceed `max_party_size`**; `1` = they form one short-handed team; `2` = they play solo. **Use `1` when `min_party_size` equals `max_party_size`** |
| `auto_group_selftest` | int | `0` | Diagnostic: when the lobby opens, simulate this many grouping passes (up to 1000) and log the team sizes. Needs `min_party_size` ≥ 2. Worth one boot after changing team sizes |

The server log warns when `min_party_size × 2` is greater than `minimum_players`: such a lobby can start a match that is one or two teams short.

### Lobby comfort

| Key | Type | Default | Effect |
|---|---|---|---|
| `debug_heal_tick_seconds` | int (s) | `5` | How often lobby players are fully healed |
| `player_lobby_items` | list of strings | `TShirt_DBR`, `Jeans_Black`, `Sneakers_Black`, `Apple`, `Zucchini`, `Apple` | Given to every player who spawns in the lobby (late joiners too) |
| `player_lobby_items_shortcut` | list of ints | `[4]` | Quickbar bindings: **list position = quickbar slot, value = index into `player_lobby_items`**. `[4]` puts the zucchini on slot 1 |
| `lobby_chickens_enabled` | bool | `1` | A few chickens wander the lobby while it fills. They are killable; the lobby truce only stops player-on-player damage |
| `lobby_chicken_interval_min_seconds` | int (s) | `120` | Shortest wait between batches (at least 10). The first batch spawns as the lobby opens |
| `lobby_chicken_interval_max_seconds` | int (s) | `240` | Longest wait (at least the minimum) |
| `lobby_chicken_min_per_batch` | int | `1` | At least 1 |
| `lobby_chicken_max_per_batch` | int | `2` | At most 20 |
| `lobby_chicken_max_alive` | int | `1` | A batch is skipped while **more** than this many of the mod's chickens are alive in the lobby |

### Spawn selection

| Key | Type | Default | Effect |
|---|---|---|---|
| `enable_spawn_selection_menu` | bool | `1` | After the countdown, show a map where each player picks their drop point. Off: everyone gets an automatic spawn ([Spawns settings](Spawns-Settings)) |
| `gather_party_for_spawn_selection` | bool | `1` | Pull party members next to their leader when the map opens, so the party drops together |
| `spawn_selection_duration` | int (s) | `30` | How long the map is shown |
| `spawn_selection_extra_time` | int (s) | `2` | Extra time before the drop |
| `spawn_selection_radius` | float (m) | `50` | Players spawn at a random safe point within this radius of their pick |
| `show_spawn_heatmap` | bool | `1` | Show everyone's picks as a live heat map |

Players who do not pick get an automatic spawn.

## Gotchas

- **Autostart does nothing with `use_ready_up` = 0.** Autostart is evaluated inside the vote check.
- **Autostart counts *ready* players**, not connected ones. Nobody pressing F1 means no autostart.
- **`maxPlayers` = 0 in `serverDZ.cfg`** makes the lobby consider itself always full.
- **A solo player alone in the lobby never starts a match.** Every path needs at least two players, and the vote needs two groups. Testing needs two players who are not in the same party.
- **Autostart can start a match with a single group.** If the only two ready players are in one party, the match ends as soon as it starts. Forced team sizes (`min_party_size`) never merge the lobby below two teams.
