# Logs & troubleshooting

## Where the logs are

All in the server's profile folder (`-profiles=`):

| File | What's in it |
|---|---|
| `script_<date>.log` | **The mod's own log lines**, script errors, and the hook lines. Start here |
| `DayZServer_x64_<date>.RPT` | The engine log: addon loading, mission start, economy, crashes |
| `<name>.ADM` (with `-adminLog`) | Connections, kills, chat, with each player's 44-character ID |
| `crash_<date>.log` | Script exceptions with a stack trace |

The mod's lines look like `14:03:12 [DayZ-BattleRoyale][INFO] …`.

## Turning up the log level

**A retail server logs almost nothing by default.** Only errors are logged, unless you raise the level.

| Way | Example | Notes |
|---|---|---|
| `serverDZ.cfg` | `BRLogLevel = 2;` | `1` warn, `2` info, `3` debug, `4` trace; negative = off |
| Launch parameter | `-br-info` | `-br-warn`, `-br-info`, `-br-debug`, `-br-trace`, `-br-none`. Overrides `BRLogLevel`. Use only one: when several are given, the most verbose wins, but `-br-none` wins over all of them |
| Per addon | `PartyLogLevel = 2;` or `-party-info` | Same scale for `Party`, `Map`, `KillFeed`, `SafeZone`, `AutoRun` (and `-earplugs-*` on clients). For these, `-<addon>-none` wins over the others |

`BRLogLevel = 2;` (info) is a good everyday setting. Use `3` or `4` while chasing a problem.

Some lines are always printed, whatever the level: the hook lines (`[NativeLock]`, `[NativeBubble]`, `[NativeAnnounce]`, `[NativeRefill]`) and the in-place reset lines (`[InPlace]`).

## Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| **The server dies at startup, and the `.RPT` stops right after its header** (no addon list, no script log) | An addon dependency failure: a mod in `-mod=` requires another mod that is not loaded. The error only shows in a modal window or the console, so a server run as a service shows nothing | Check that every mod's required items are loaded, and that `@DayZ-BattleRoyale` is last. Start the server by hand once to see the message |
| `Can't compile "World" script module` / `Undefined …` in the RPT | A mod version mismatch: a mod built for another DayZ version, or one that depends on a mod that isn't loaded | Update all mods; check the required items of each. **Fix the first error in the log.** The rest is usually a cascade |
| **Clients are kicked for signatures** | A `.bikey` is missing from the server's `keys\` | Copy every mod's `keys\*.bikey` ([Installing the server](Installing-the-Server#3-signature-keys)) |
| **Clients are kicked 10–20 s after joining** | BattlEye: the client was started without it | Start through the DayZ Launcher or `DayZ_BE.exe` |
| **The match never starts** | Fewer than `minimum_players` (10) have loaded; **only one group** (a single player, or everyone in one party); `min_waiting_time` (300 s) has not passed since the lobby opened; nobody pressed F1; `manual_start` is on | See [Lobby settings](Lobby-Settings#starting-the-match). To test alone, use COT's **Next state**, or the [Quick match](Example-Quick-Match) values with two players |
| **Everyone spawns in the sea** (or somewhere odd) on a map other than ChernarusPlus | The lobby position is still the ChernarusPlus default | Put a `spawns_settings.json` with your map's `spawn_point` in the mission's `Vigrid-BattleRoyale\` folder ([Spawns settings](Spawns-Settings)) |
| **A settings file is ignored, defaults are used** | It has a JSON syntax error. The server logs `COULD NOT PARSE <file>` and leaves the file as it is (`zone_settings.json` and `pois_settings.json` are still rewritten with defaults). An unreadable `leaderboard.json` / `last_match.json` is copied to `<name>.<seconds>.corrupt` before the store starts empty | Fix it with a JSON validator, keep a backup. See [Configuration overview](Configuration-Overview#how-the-files-load) |
| **My settings change did nothing** | Files are read once per process; or a mission file overrides the key; or you edited a mission copy of `server_settings.json` / `leaderboard_settings.json`, which are never read from the mission; or the value was clamped (look for a warning in the log) | Restart; check the mission's `Vigrid-BattleRoyale\` folder |
| **A mission's admin list is ignored** | By design: `admins_steamid64` cannot be set from a mission | Edit the profile's `general_settings.json` |
| **The COT Battle Royale panel is missing** | Your COT account lacks `BattleRoyale.StateMachine.View`; being in `admins_steamid64` is not enough | Give yourself the `admin` role ([Admin guide](Admin-Guide#getting-the-panel-in-cot)) |
| **Players who join mid-match are kicked** | By design: late joiners are not part of the match and are disconnected after `late_join_kick_seconds` | Lock the server at the countdown ([Native hooks](Native-Hooks)) so they cannot join at all |
| **No airdrops** | Airdrops need DayZ Expansion's missions module | Load it ([Other maps & Expansion](Example-Other-Maps#running-alongside-dayz-expansion)) or set `airdrop_enabled` to 0 |
| **Spectators see name tags but no players** | Targets further than ~1 km from the spectator's body are not sent to them | Install the `spectatorbubble` [native hook](Native-Hooks) |
| **Players can't fire or hurt each other in the lobby** | The lobby truce | Intended; it lifts when players are released after the drop |
| **Two safe zones / damage blocked in odd places** | DayZ Expansion's safe zone is also active | Set `"Enabled": 0` in Expansion's `SafeZoneSettings.json` |
| **Z starts two auto-runs** | DayZ Expansion's auto-run is also bound to Z | Turn off Expansion's auto-run or rebind one of them |
| **Y also opens COT's sidebar** | Both COT and the party "clear pings" key use Y | Rebind one in Options → Controls |
| **The same circles every match** | `zone_generation_seed` is not 0 | Set it to `0` |
| **The server freezes ~1 s a few times in the lobby** | The in-place reset's loot refill | Expected, once per refill step |
| **The server crashes after a DayZ update** (with dzhooks) | The hook was built for the previous server version | Rebuild it and run `check_version.py` ([Native hooks](Native-Hooks)) |

## Asking for help

Bring the server's `script_*.log` and `.RPT` from the failing run, with `BRLogLevel = 4;` if you can reproduce it, plus your mod list and the settings files you changed. [Discord](https://discord.gg/egJWhJAf8b) or [GitHub issues](https://github.com/LeMyst/Vigrid-BattleRoyale/issues).
