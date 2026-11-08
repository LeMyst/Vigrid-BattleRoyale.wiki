# Example: quick match

A short match for a small group (about 4–20 players), or for testing a server with friends. The lobby fills fast and starts fast, there are four short rounds in tight circles, and players drop automatically.

| | |
|---|---|
| Map / mission | ChernarusPlus, `Vanilla.ChernarusPlus` |
| Players | 4–20 (`maxPlayers` 20) |
| Match length | ~16 min, plus the final fight |

`serverDZ.cfg`: as in [Classic solo](Example-Classic-Solo), with `maxPlayers = 20;`.

## Settings

These all support mission overrides, so a quick-match variant of a mission can carry them alone. Put them in `mpmissions\Vanilla.ChernarusPlus\Vigrid-BattleRoyale\`:

`lobby_settings.json`:

```json
{
  "minimum_players": 4,
  "use_ready_up": 1,
  "ready_up_percent": 0.75,
  "min_waiting_time": 60.0,
  "min_waiting_time_not_full": 0.0,
  "time_to_start_match_seconds": 15,
  "autostart_enabled": 1,
  "autostart_delay": 300.0,
  "enable_spawn_selection_menu": 0,
  "lobby_chickens_enabled": 0
}
```

`zone_settings.json`:

```json
{
  "num_zones": 4,
  "min_zone_num": 4,
  "use_dynamic_zones": 0,
  "static_sizes": [40, 150, 450, 1000],
  "static_timers": [120, 180, 240, 300],
  "min_players": [2, 2, 2, 2],
  "zone_damage_tick_seconds": 4,
  "zone_damage_delta": 0.15,
  "zone_notification_minutes": [1],
  "zone_notification_seconds": [30, 10]
}
```

`general_settings.json`:

```json
{
  "round_duration_minutes": 3,
  "time_until_teleport_unlock": 5,
  "spectate_enabled": 1
}
```

`spawns_settings.json`: spread the automatic drops across the first circle's towns:

```json
{
  "spawn_in_villages": 1,
  "spawn_in_first_zone": 1
}
```

## How it plays

- **Lobby.** A match can start one minute after the lobby opens. Three of four players pressing F1 starts it at once; autostart forces it within 5 minutes of the first join. The countdown is 15 s.
- **No spawn selection.** Everyone is placed automatically in a town that overlaps the first circle.
- **Match.** A 90 s warm-up (`round_duration_minutes` 3 → 90 s), then four rounds of 300, 240, 180 and 120 s on circles of 1000, 450, 150 and 40 m radius. Then the final round: 60 s later (half of `static_timers[0]`) the circle closes completely and the zone hurts everywhere. About 16 minutes before the zone closes. Zone damage is a little harsher than default.
- **`use_dynamic_zones` is off**, so the match always opens on the 1000 m circle whatever the turnout, and `min_players` is unused.

## Testing alone or with one friend

A match always needs **two groups**, and two separate players are enough. To exercise the server alone, open COT's Battle Royale panel and press **Next state** in the lobby ([Admin guide](Admin-Guide)). With a single player, the match ends the moment it starts, but every phase up to the drop runs.

To check that a zone configuration can never get stuck on a map, set `zone_selftest_runs` to `200` and boot once ([Zone settings](Zone-Settings#diagnostics)).

## Going back to normal

Delete the override files from the mission folder (or switch back to a mission without them) and restart. The profile files were never changed.
