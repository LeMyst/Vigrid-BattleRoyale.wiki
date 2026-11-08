# Vigrid Battle Royale

A complete battle-royale game mode for DayZ: a lobby with ready-up, a shrinking play area generated fresh every match, squads, a kill feed, spectating, a leaderboard and admin tools. It is a **server-side game mode**: players subscribe to the mod and join a server that runs it.

Originally by Kegan, maintained by Myst. Source: [LeMyst/Vigrid-BattleRoyale](https://github.com/LeMyst/Vigrid-BattleRoyale).

> **Which version does this wiki describe?** The `main` branch of the repository, as of commit `78a5850` (2026-11-08). The Workshop builds are published from it but can lag behind:
>
> | Workshop item | ID | Last updated |
> |---|---|---|
> | [DayZ-BattleRoyale](https://steamcommunity.com/sharedfiles/filedetails/?id=2871877303) (stable) | `2871877303` | 2025-12-07 |
> | [DayZ-BattleRoyale-Test](https://steamcommunity.com/sharedfiles/filedetails/?id=3173161748) (test) | `3173161748` | 2026-11-02 |
>
> A setting this wiki describes may not exist yet in an older build. The server's own settings files are the authority: every key your build knows is written into them at boot (see [Configuration overview](Configuration-Overview)).

## Where to start

**I want to run a server.** Read [Quick start](Quick-Start), then [Installing the server](Installing-the-Server) and [Mission files](Mission-Files). The server needs a **restart loop**, because by default it exits after every match. See [Match lifecycle](Match-Lifecycle).

**I want to tune the matches.** Read [Configuration overview](Configuration-Overview) first: it explains where the files live and how mission overrides work. Then use the per-file references in the sidebar, or start from one of the example setups:

| Example | Players | What it shows |
|---|---|---|
| [Classic solo](Example-Classic-Solo) | 20–60 | The shipped match on ChernarusPlus, every player for themselves |
| [Duos & squads](Example-Duos-and-Squads) | 16–60 | Forced team sizes, party-only voice before the drop |
| [Quick match](Example-Quick-Match) | 4–20 | Four short rounds and a fast lobby, for small groups and testing |
| [Other maps & Expansion](Example-Other-Maps) | any | What has to change for Namalsk, Sakhal, Banov or Takistan, and running alongside DayZ Expansion |

**I'm an admin of a running server.** Read the [Admin guide](Admin-Guide): admin rights, the COT panel, admin spectate.

**I'm a player.** Read the [Player guide](Player-Guide): how a match goes and every key.

**Something is broken.** Read [Logs & troubleshooting](Logs-and-Troubleshooting).

## All pages

**Running a server:** [Quick start](Quick-Start) · [Installing the server](Installing-the-Server) · [Mission files](Mission-Files) · [serverDZ.cfg](ServerDZ-cfg) · [Match lifecycle](Match-Lifecycle) · [In-place reset](In-Place-Reset) · [Native hooks](Native-Hooks) · [Logs & troubleshooting](Logs-and-Troubleshooting)

**Configuration:** [Overview](Configuration-Overview) · [general](General-Settings) · [lobby](Lobby-Settings) · [zone](Zone-Settings) · [voice](Voice-Settings) · [spawns](Spawns-Settings) · [pois](POIs-Settings) · [server](Server-Settings) · [leaderboard](Leaderboard-Settings) · [party](Party-Settings) · [map & kill feed](Addon-Settings) · [Optional addons](Optional-Addons)

**Examples:** [Classic solo](Example-Classic-Solo) · [Duos & squads](Example-Duos-and-Squads) · [Quick match](Example-Quick-Match) · [Other maps & Expansion](Example-Other-Maps)

**Other:** [Admin guide](Admin-Guide) · [Player guide](Player-Guide) · [Building from source](Building-from-Source)

## Community

Questions, bug reports and match nights: [Discord](https://discord.gg/egJWhJAf8b). Bugs and feature requests can also go to [GitHub issues](https://github.com/LeMyst/Vigrid-BattleRoyale/issues).
