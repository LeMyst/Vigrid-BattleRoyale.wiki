# Quick start

The shortest path to a joinable Battle Royale server on ChernarusPlus. Each step links to the page with the details.

1. **Install the DayZ dedicated server** (Steam app `223350`) with SteamCMD. → [Installing the server](Installing-the-Server#1-the-dedicated-server)
2. **Download the mods** and copy them next to `DayZServer_x64.exe`:
   - Battle Royale: [stable `2871877303`](https://steamcommunity.com/sharedfiles/filedetails/?id=2871877303) or [test `3173161748`](https://steamcommunity.com/sharedfiles/filedetails/?id=3173161748)
   - the items it requires: [CF](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036), [Dabs Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2545327648), [Community Online Tools](https://steamcommunity.com/sharedfiles/filedetails/?id=1564026768), [DayZ-Expansion-Core](https://steamcommunity.com/workshop/filedetails/?id=2291785308)

   → [Installing the server](Installing-the-Server#2-the-mods)
3. **Copy every mod's `keys\*.bikey`** into the server's `keys\` folder. → [Installing the server](Installing-the-Server#3-signature-keys)
4. **Install a BR mission.** Copy `Vanilla.ChernarusPlus` from [BR-MissionFiles](https://github.com/LeMyst/BR-MissionFiles) into `mpmissions\`. → [Mission files](Mission-Files)
5. **Point `serverDZ.cfg` at it** (`template = "Vanilla.ChernarusPlus";`) and set `maxPlayers`. → [serverDZ.cfg](ServerDZ-cfg)
6. **Start the server once** with the mods in this order, so it writes the default settings files:

   ```
   DayZServer_x64.exe -config=serverDZ.cfg -port=2302 -profiles=profiles -doLogs -adminLog -freezeCheck "-mod=@CF;@Dabs Framework;@Community-Online-Tools;@DayZ-Expansion-Core;@DayZ-BattleRoyale"
   ```

   → [Installing the server](Installing-the-Server#4-launching)
7. **Stop it and make yourself an admin.** In `profiles\Vigrid-BattleRoyale\general_settings.json`, replace the dummy ID in `admins_steamid64` with your SteamID64. → [Admin guide](Admin-Guide)
8. **Wrap the launch in a restart loop.** By default the server process exits at the end of every match, and the next match starts with the next boot. → [Installing the server](Installing-the-Server#5-the-restart-loop)
9. **Join and play.** At least **two groups** must be in the lobby, and by default **10 players** (`minimum_players`). The match then starts when enough players press **F1**, or when the autostart timer runs out. → [Match lifecycle](Match-Lifecycle)

To test alone or with a few friends, lower the lobby gates first: see [Quick match](Example-Quick-Match).

## Next steps

- Tune the match: [Configuration overview](Configuration-Overview) and the [example setups](Home#where-to-start).
- Lock the server once a match starts, show the match phase in the server browser, and lift the spectate range limit: [Native hooks](Native-Hooks).
- Run several matches without restarting the process: [In-place reset](In-Place-Reset).
