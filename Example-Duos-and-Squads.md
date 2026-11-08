# Example: duos and squads

Forced team sizes: every player ends up in a team of the chosen size when the lobby closes. Premade parties are kept, and the remaining solo players are grouped at random. Voice is party-only between the countdown and the drop, so teams plan in private.

| | Duos | Squads |
|---|---|---|
| Team size | exactly 2 | exactly 4 |
| Players | 16–60 | 24–60 |
| Map / mission | ChernarusPlus, `Vanilla.ChernarusPlus` | same |

The command line and `serverDZ.cfg` are the same as in [Classic solo](Example-Classic-Solo).

## Duos

`profiles\Vigrid-Party\party_settings.json` (keys to change):

```json
{
  "enabled": 1,
  "max_party_size": 2,
  "nametag_max_distance": 0.0,
  "ping_enabled": 1
}
```

`profiles\Vigrid-BattleRoyale\lobby_settings.json` (keys to change):

```json
{
  "minimum_players": 16,
  "min_party_size": 2,
  "min_party_remainder": 1,
  "gather_party_for_spawn_selection": 1,
  "enable_spawn_selection_menu": 1
}
```

`profiles\Vigrid-BattleRoyale\voice_settings.json`:

```json
{
  "party_only_voice": 1,
  "show_speaking_players": 1
}
```

`profiles\Vigrid-BattleRoyale\general_settings.json` (keys to change):

```json
{
  "spectate_enabled": 1,
  "hide_players_endgame": 1
}
```

## Squads

The same files, with these values instead:

`party_settings.json`:

```json
{
  "enabled": 1,
  "max_party_size": 4
}
```

`lobby_settings.json`:

```json
{
  "minimum_players": 24,
  "min_party_size": 4,
  "min_party_remainder": 1,
  "gather_party_for_spawn_selection": 1
}
```

## Why these values

- **`min_party_remainder` is `1` because the minimum equals the maximum.** With 4/4, mode `0` would put the leftover players into an already-full team, making a team of 5 or 6. Mode `1` puts them in one short team instead, e.g. 23 players → five squads of 4 and one trio.
- **`minimum_players` is several times `min_party_size`.** The server warns when `min_party_size × 2` is greater than `minimum_players`. More important, a squad match with only two or three teams is over quickly. Grouping never merges the lobby below two teams; with too few players, some stay short-handed and the log says so.
- **Party-only voice** applies only while players are frozen (countdown, spawn selection, preparing the drop). The lobby and the match itself use normal proximity voice.
- **`gather_party_for_spawn_selection`** pulls teammates next to their leader when the map opens, so the team picks one drop point together.
- **`hide_players_endgame`** hides the number of teams left once fewer than 10 players are alive. Late-game teams then don't know how many rivals remain.
- **Spectating** lets a dead player follow their surviving teammates, which is what keeps them watching in team modes.

## Testing a team configuration

Set `auto_group_selftest` to `200` in `lobby_settings.json` and boot once. When the lobby opens, the server simulates 200 grouping passes with random populations and logs the resulting team sizes. That answers "can this configuration strand a player" without a full server. Set it back to `0` afterwards.

## Leaderboard

The leaderboard counts **groups**, so a 60-player squad match is scored as a 15-group field. The default `min_ranked_groups` (4) is fine for both modes. Wins and points go to the group table. See [Leaderboard settings](Leaderboard-Settings).
