# general_settings.json

`profiles\Vigrid-BattleRoyale\general_settings.json` · version 6 · **mission override: yes, except `admins_steamid64`**

General match settings: admins, the match loadout, warm-up length, spectating and airdrops. How files load and merge: [Configuration overview](Configuration-Overview).

## Keys

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `6` | File format version. Do not edit |
| `admins_steamid64` | list of strings | `["123456789123456789"]` (a dummy) | **SteamID64s of the server's admins.** Admins are exempt from the late-join kick and from the lobby leash, are placed at the live circle when they join mid-match, may use admin spectate, and may use every button of the COT panel. **Cannot be set from a mission file.** See [Admin guide](Admin-Guide) |
| `round_duration_minutes` | int (minutes) | `5` | **With the default `shrink_type` (3), this sets only the warm-up**: the time between the drop and the first round, which is `round_duration_minutes × 60 / 2` seconds (150 s by default). Round lengths then come from `static_timers` in [zone settings](Zone-Settings). With any other `shrink_type`, every round lasts this long. Also the final round's length if `static_timers` is empty |
| `time_until_teleport_unlock` | int (s) | `10` | How long players stay frozen after the drop, with a "starting in…" countdown |
| `late_join_kick_seconds` | int (s) | `15` | How long a player who connected after the countdown has to read the notice before being disconnected. Counted from when their game finished loading. `0` or less disables the kick (they stay in the lobby). Values from 1 to 4 are raised to 5. Admins are exempt |
| `hide_players_endgame` | bool | `0` | Despite the name: hides the **team count** (shown as `???`) once fewer than 10 players are alive. Only applies with parties enabled. The player count stays visible |
| `show_first_zone_at_start` | bool | `1` | Show the first circle on the map when players are released after the drop |
| `artillery_sound` | bool | `1` | Play an artillery sound when a round announces the next circle |
| `spectate_enabled` | bool | `0` | Dead players can stay and spectate: the camera follows a living teammate, then the killer. Off: the death screen shows the placement and returns the player to the main menu after 15 s. Works best with the `spectatorbubble` [native hook](Native-Hooks) |
| `admin_spectate_enabled` | bool | `1` | Kill switch for admin spectate (free camera, target cycling, overlay). Independent of `spectate_enabled`. Admins must still be in `admins_steamid64` and must not be competing in the match |
| `show_spectator_count` | bool | `1` | Show living players how many people are spectating them. Admins in admin spectate are never counted. Has no effect without `spectate_enabled` |
| `airdrop_enabled` | bool | `1` | One airdrop per round. **Requires DayZ Expansion's missions module**; without it nothing drops |
| `airdrop_ignore_last_zones` | int | `3` | No airdrops in this many final rounds. With 6 circles and 3, rounds 1–3 get one |
| `player_starting_clothes` | list of strings | `TrackSuitJacket_Red`, `TrackSuitPants_Red`, `JoggingShoes_Red` | Clothing put on every player at the drop (item class names) |
| `player_starting_items` | list of strings | `HuntingKnife`, `BandageDressing`, `Compass`, `Battery9V`, `Battery9V` | Items put into the **first** starting clothing item that has room. If none of the clothes has cargo space, the items are skipped |
| `player_starting_items_shortcut` | list of ints | `[0]` | Quickbar bindings. **The position in this list is the quickbar slot; the value is an index into `player_starting_items`.** `[0]` puts the hunting knife (item 0) on slot 1. `[0, 1]` would put the knife on slot 1 and the bandage on slot 2 |

## Example

A different drop loadout (in a mission file or the profile):

```json
{
  "player_starting_clothes": ["Hoodie_Black", "Jeans_Black", "AthleticShoes_Black"],
  "player_starting_items": ["StoneKnife", "BandageDressing", "BandageDressing", "Apple"],
  "player_starting_items_shortcut": [0, 1]
}
```

## Gotchas

- **The warm-up is `round_duration_minutes`**, not the round length, unless you changed `shrink_type`. The first round starts after `round_duration_minutes × 30` seconds.
- **The admin list is the one thing a mission cannot change.** A mission pack with its own `general_settings.json` cannot grant itself admins: whatever it says, the profile's list wins.
- **Being in `admins_steamid64` does not show the COT panel.** That needs a COT role. See [Admin guide](Admin-Guide).
- The old voice keys of this file moved to [`voice_settings.json`](Voice-Settings). Leftover voice keys here are ignored.
