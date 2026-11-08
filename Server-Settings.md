# server_settings.json

`profiles\Vigrid-BattleRoyale\server_settings.json` · version 6 · **mission override: no**

Server infrastructure: the Vigrid API, the autolock webhook, the lock file, Steam name lookup and the in-place reset. Nothing here is mission content, so a mission folder cannot override it. Some keys are credentials; keep this file private.

## Keys

### Vigrid API

For servers on the Vigrid network (matchmaking from the main menu, match tracking). Leave it off on your own server.

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `6` | Do not edit |
| `enable_vigrid_api` | bool | `0` | Report match lifecycle events to the Vigrid API (`https://api.vigrid.ovh/`) |
| `server_password` | string | `"changeme"` | Sent when creating a match. Must equal `password` in `serverDZ.cfg` |
| `webhook_jwt_token` | string | `"changeme"` | Bearer token for the API |
| `force_match_uuid` | bool | `0` | If the API returns no match id, exit the server (the restart loop retries) |
| `warning_no_uuid` | bool | `1` | Warn players when the API is on but no match id was received |

### Locking the server

| Key | Type | Default | Effect |
|---|---|---|---|
| `use_autolock` | bool | `0` | When the countdown starts, send `POST <autolock_url>autolock/<autolock_ip>/<autolock_port>` with the body `{"rcon_password": "…"}` (3 tries). The service behind that URL is expected to lock the server over RCon. Fires only when all four fields below are set. **There is no unlock call**, so it cannot be combined with the [in-place reset](In-Place-Reset) |
| `autolock_url` | string | `"https://api.vigrid.ovh/"` | Base URL, **with a trailing slash** |
| `autolock_ip` | string | `""` | The server's RCon IP |
| `autolock_port` | int | `2305` | The server's RCon port |
| `autolock_rcon_password` | string | `""` | The RCon password |
| `write_lock_file` | bool | `1` | Write `server_lock.txt` (`1` at the countdown, `0` at boot) for the `scriptlock` / `adminbypass` [native hooks](Native-Hooks). Harmless without them. Does not affect the `serverlock` hook. Turning it off does not clear an existing file |

The usual way to lock is the `serverlock` native hook, which needs no setting here. See [Native hooks](Native-Hooks#choosing-how-to-lock).

### Steam names

Players who never set a name in the launcher join as "Survivor". With this on, the mod looks up their Steam name and uses it on its own displays (party HUD, name tags, kill feed, leaderboard, win screen). Vanilla chat is not affected; the engine does not allow renaming a player.

| Key | Type | Default | Effect |
|---|---|---|---|
| `enable_steam_name_lookup` | bool | `0` | Turn the lookup on |
| `steam_web_api_key` | string | `""` | **Required** for the lookup. Get one at <https://steamcommunity.com/dev/apikey>. Never written to the logs |
| `placeholder_player_names` | list of strings | `Survivor`, `Player` | Names that count as "never picked one". Case-insensitive; an empty name always counts |
| `cache_steam_names` | bool | `1` | Keep resolved names in `steam_names.json` across restarts |
| `steam_name_cache_max_age_hours` | int (h) | `168` | After this, a cached name is still used at once but refreshed in the background. `0` or less = never expires |

### In-place reset

| Key | Type | Default | Effect |
|---|---|---|---|
| `in_place_reset` | bool | `0` | Start the next match in the same process |
| `in_place_reset_kick_all` | bool | `0` | Disconnect everyone at match end instead of keeping them |
| `in_place_reset_keep_dead_players` | bool | `0` | Keep dead players connected until the next match |
| `in_place_reset_max_matches` | int | `10` | Restart the process anyway after this many matches. `0` = never |
| `in_place_reset_drain_seconds` | int (s) | `200` | Time between expiring the old loot and refilling |

Requirements and details: [In-place reset](In-Place-Reset).

## Example

A community server using the Steam name lookup:

```json
{
  "enable_vigrid_api": 0,
  "use_autolock": 0,
  "write_lock_file": 1,
  "enable_steam_name_lookup": 1,
  "steam_web_api_key": "YOUR_STEAM_WEB_API_KEY",
  "cache_steam_names": 1
}
```

This is a partial file. Since there is no mission override, edit the profile file itself and keep the keys you do not change.
