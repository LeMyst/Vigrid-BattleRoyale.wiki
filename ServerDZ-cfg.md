# serverDZ.cfg

The mod reads a few keys from the server's `serverDZ.cfg` (the file passed with `-config=`). Every other Battle Royale setting lives in the JSON files described in [Configuration overview](Configuration-Overview).

## Vanilla keys that matter for Battle Royale

| Key | Recommended | Why |
|---|---|---|
| `template` | your BR mission, e.g. `"Vanilla.ChernarusPlus"` | See [Mission files](Mission-Files) |
| `maxPlayers` | your slot count | **The lobby reads it.** A full lobby stops waiting for more players, and the autostart curve is measured against it (see [Lobby settings](Lobby-Settings#starting-the-match)). Leaving it at 0 makes the lobby treat itself as always full |
| `verifySignatures` | `2` | Clients may only load signed, unmodified PBOs. Copy every mod's `.bikey` to `keys\` (see [Installing the server](Installing-the-Server#3-signature-keys)) |
| `enableWhitelist` | `0` | Keep it at 0 if you use the `adminbypass` hook, which turns the whitelist on and off by itself (see [Native hooks](Native-Hooks)) |
| `disable3rdPerson` | your choice | Battle Royale works in both modes |
| `hostname` | your server name | With the `announce` hook, the server browser shows the match phase after it, e.g. `My BR [LOBBY 12]` (see [Native hooks](Native-Hooks)) |

A minimal example:

```
hostname = "My Battle Royale";
password = "";
passwordAdmin = "change-me";
maxPlayers = 60;
verifySignatures = 2;
disable3rdPerson = 0;
enableWhitelist = 0;
BRLogLevel = 3;

class Missions
{
    class DayZ
    {
        template = "Vanilla.ChernarusPlus";
    };
};
```

## Keys added by the mod

All of these are read on the server only. Leave a key out to keep its default.

### Logging

| Key | Values | Default | Effect |
|---|---|---|---|
| `BRLogLevel` | `1`–`4`, or negative | `0` (errors only) | Core mod logging: 1 = warnings, 2 = + info, 3 = + debug, 4 = + trace. **A negative value turns logging off.** A `-br-*` launch parameter overrides it |
| `PartyLogLevel` | same scale | `0` | Party addon |
| `MapLogLevel` | same scale | `0` | Map addon |
| `KillFeedLogLevel` | same scale | `0` | Kill feed addon |
| `SafeZoneLogLevel` | same scale | `0` | Lobby truce (safe zone) addon |
| `AutoRunLogLevel` | same scale | `0` | Auto-run addon |

A retail server logs almost nothing at the default level. `BRLogLevel = 2;` (info) is a good everyday setting. See [Logs & troubleshooting](Logs-and-Troubleshooting).

### Gameplay switches (optional addons)

| Key | Default | Effect |
|---|---|---|
| `BRDisableUnconsciousness` | `0` | `1` = players never go unconscious; they are forced prone instead. At 0, knocked-out players wake after 5 s. Same as the `-br-disable-unconsciousness` launch parameter |
| `BRDisableSpawnWithAmmo` | `0` | `1` = no magazines or ammo spawn next to Central Economy firearms |
| `BRMinSpawnAmmo` | `1` (when 0 or absent) | Minimum number of magazines (or ammo stacks) spawned next to a firearm. A negative value means 0 |
| `BRMaxSpawnAmmo` | `2` (when 0 or absent) | Maximum. Never lower than the minimum |
| `BRDisablePreventWeaponRaise` | `0` | `1` = restores vanilla's behaviour of raising the weapon when you stand against a wall. The value is read once per process and sent to the clients |

These belong to the optional addons described in [Optional addons](Optional-Addons).
