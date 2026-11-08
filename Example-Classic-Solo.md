# Example: classic solo

The standard public match on ChernarusPlus: every player for themselves, the shipped circle ladder, a ready-up lobby with autostart, spectating on.

| | |
|---|---|
| Map / mission | ChernarusPlus, `Vanilla.ChernarusPlus` from [BR-MissionFiles](https://github.com/LeMyst/BR-MissionFiles) |
| Players | 20–60 (`maxPlayers` 60) |
| Teams | Solo only |
| Match length | ~25–40 min, depending on the player count |

## Command line

```
DayZServer_x64.exe -config=serverDZ.cfg -port=2302 -profiles=profiles -doLogs -adminLog -freezeCheck "-mod=@CF;@Dabs Framework;@Community-Online-Tools;@DayZ-Expansion-Core;@DayZ-BattleRoyale"
```

Wrapped in a restart loop ([Installing the server](Installing-the-Server#5-the-restart-loop)).

## serverDZ.cfg

```
hostname = "Classic Solo BR";
maxPlayers = 60;
verifySignatures = 2;
disable3rdPerson = 0;
BRLogLevel = 2;

class Missions
{
    class DayZ
    {
        template = "Vanilla.ChernarusPlus";
    };
};
```

## Settings

Most of this setup is the shipped defaults. Only the files below change. Shared policy goes in the **profile** (`profiles\…`); the mission folder is left for per-map values.

`profiles\Vigrid-Party\party_settings.json`: turn parties off, so every player is their own group. Edit the generated file and change only this key:

```json
{
  "enabled": 0
}
```

`profiles\Vigrid-BattleRoyale\general_settings.json` (keys to change):

```json
{
  "admins_steamid64": ["76561198000000001"],
  "spectate_enabled": 1,
  "show_spectator_count": 1,
  "airdrop_enabled": 0
}
```

`profiles\Vigrid-BattleRoyale\lobby_settings.json` (keys to change):

```json
{
  "minimum_players": 20,
  "use_ready_up": 1,
  "ready_up_percent": 0.8,
  "min_waiting_time": 300.0,
  "min_waiting_time_not_full": 180.0,
  "autostart_enabled": 1,
  "autostart_delay": 900.0,
  "enable_spawn_selection_menu": 1
}
```

`profiles\Vigrid-BattleRoyale\voice_settings.json`: voice stays open throughout, since there are no parties:

```json
{
  "party_only_voice": 0
}
```

`mpmissions\Vanilla.ChernarusPlus\Vigrid-BattleRoyale\zone_settings.json`: the shipped ladder, written out so it is pinned for this map:

```json
{
  "num_zones": 6,
  "min_zone_num": 4,
  "use_dynamic_zones": 1,
  "static_sizes": [35, 140, 562, 1125, 2250, 3375, 4500],
  "static_timers": [155, 260, 307, 495, 495, 495, 495],
  "min_players": [10, 10, 10, 11, 22, 33, 44]
}
```

## How it plays

- **Lobby.** Nothing starts in the first 5 minutes. After that, a vote of 80 % of the players starts the match once at least 20 have loaded. While the server is not full, the vote also waits until 3 minutes after the first player joined. Autostart guarantees a match within 15 minutes of the first join, provided at least two players are ready.
- **Circles.** The opening circle scales with the turnout: 3375 m with 34+ players, 2250 m with 23–33, 1125 m below that.
- **Recommended extras.** Install the `serverlock`, `announce` and `spectatorbubble` [native hooks](Native-Hooks). With spectating on, the bubble hook lets dead players follow anyone on the map.
- **Airdrops** are off here because they need DayZ Expansion's missions module. With it loaded, set `airdrop_enabled` back to `1`.

## Variations

- **Solo with optional parties:** leave `enabled` at `1` in `party_settings.json`. Players can then form parties of up to `max_party_size`, and everyone else stays solo.
- **Smoother endgame:** use curve A from [Zone settings](Zone-Settings#tuning-guide).
