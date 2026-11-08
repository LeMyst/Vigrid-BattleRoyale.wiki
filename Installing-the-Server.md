# Installing the server

This page covers everything outside the game mode's own settings: the dedicated server, the mods, keys, the command line and the restart loop. For the mission, see [Mission files](Mission-Files). For `serverDZ.cfg`, see [serverDZ.cfg](ServerDZ-cfg).

## 1. The dedicated server

Install the DayZ dedicated server (Steam app **`223350`**) with SteamCMD:

```
steamcmd +force_install_dir C:\DayZServer +login <your_steam_account> +app_update 223350 validate +quit
```

Windows (`DayZServer_x64.exe`) is the main target. The mod has no platform-specific code, and the optional [native hook library](Native-Hooks) exists for both Windows and Linux (`./DayZServer`). Most testing happens on Windows.

**Update the server and the mods together.** After a DayZ update, clients that updated cannot join a server that did not. If you use the [native hooks](Native-Hooks), re-run their `check_version.py` after every update, because a hook built for an older server build crashes the server.

## 2. The mods

| Mod | Workshop ID | Required |
|---|---|---|
| [Community Framework (CF)](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) | `1559212036` | yes |
| [Dabs Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=2545327648) | `2545327648` | yes |
| [Community Online Tools (COT)](https://steamcommunity.com/sharedfiles/filedetails/?id=1564026768) | `1564026768` | yes |
| [DayZ-Expansion-Core](https://steamcommunity.com/workshop/filedetails/?id=2291785308) | `2291785308` | listed as required by both Workshop items (see below) |
| [DayZ-BattleRoyale](https://steamcommunity.com/sharedfiles/filedetails/?id=2871877303) (stable) **or** [DayZ-BattleRoyale-Test](https://steamcommunity.com/sharedfiles/filedetails/?id=3173161748) (test) | `2871877303` / `3173161748` | yes, one of the two |

Download them with SteamCMD. DayZ Workshop content needs a Steam account that owns DayZ; anonymous login does not work.

```
steamcmd +login <your_steam_account> +workshop_download_item 221100 2871877303 +workshop_download_item 221100 1559212036 +workshop_download_item 221100 2545327648 +workshop_download_item 221100 1564026768 +workshop_download_item 221100 2291785308 +quit
```

Each item lands in `steamapps\workshop\content\221100\<id>\`. Copy (or link) each one next to `DayZServer_x64.exe` under an `@` folder name. **The folder name is what goes in `-mod=`**, so pick short names. This wiki uses `@CF`, `@Dabs Framework`, `@Community-Online-Tools`, `@DayZ-Expansion-Core` and `@DayZ-BattleRoyale`.

With a Steam client you can subscribe instead and copy the folders out of `DayZ\!Workshop\`.

### About DayZ Expansion

**The current mod (`main`) does not need DayZ Expansion.** Without it, the server only loses:
- airdrops, which use Expansion's mission module;
- hiding Expansion's news feed in the Esc menu;
- the Expansion version in the version line;
- suppressing Expansion's own kill feed.

Both Workshop items still list **DayZ-Expansion-Core** as a required item. Steam therefore downloads it for every subscriber, and older builds (the stable item dates from 2025-12) may not load without it. **Load Expansion-Core unless you know your build runs without it.** Loading more of Expansion (Missions for airdrops, and so on) is covered in [Other maps & Expansion](Example-Other-Maps#running-alongside-dayz-expansion).

### Load order

**`@DayZ-BattleRoyale` goes last in `-mod=`, after every Expansion mod you load.** The load order is what lets Battle Royale's classes override Expansion's.

```
-mod=@CF;@Dabs Framework;@Community-Online-Tools;@DayZ-Expansion-Core;@DayZ-BattleRoyale
```

**Do not put Battle Royale in `-serverMod=`.** It is one mod that runs on both the client and the server, and the client needs it too. Other server-only mods of yours can go in `-serverMod=` as usual.

## 3. Signature keys

Copy the `.bikey` from each mod's `keys\` folder into the server's own `keys\` folder. Then set `verifySignatures = 2;` in `serverDZ.cfg`, so clients can only load signed, unmodified PBOs.

The mod's build signs every PBO, and a missing signature fails the build. So a "signature check failed" kick on a Workshop install means a missing key on the server, not an unsigned mod.

## 4. Launching

A typical command line, run from the server folder:

```
DayZServer_x64.exe -config=serverDZ.cfg -port=2302 -profiles=profiles -doLogs -adminLog -freezeCheck "-mod=@CF;@Dabs Framework;@Community-Online-Tools;@DayZ-Expansion-Core;@DayZ-BattleRoyale"
```

| Parameter | Why |
|---|---|
| `-profiles=profiles` | Where logs and **all of the mod's settings** go (`profiles\Vigrid-BattleRoyale\`, `profiles\Vigrid-Party\`, …). See [Configuration overview](Configuration-Overview) |
| `-doLogs -adminLog` | Script logs and the `.ADM` admin log, which you will want when something goes wrong |
| `-br-info` (optional) | Makes the mod log its decisions. A retail server logs almost nothing by default. See [Logs & troubleshooting](Logs-and-Troubleshooting) |

On the first boot the mod creates `profiles\Vigrid-BattleRoyale\` and writes every settings file with its defaults. Stop the server, edit them, and start it again.

**Players start the game with the same mods.** The DayZ Launcher picks them up from the server's mod list. BattlEye is on by default on a dedicated server, so players must use the launcher (or `DayZ_BE.exe`), not `DayZ_x64.exe` directly.

## 5. The restart loop

**By default a Battle Royale server plays one match per process.** At the end of a match the restart state waits about 10 seconds, then the server exits on its own. The next match starts with the next boot, which also gives the map fresh loot. Something has to start it again:

**Windows** (`start-server.bat` in the server folder):

```bat
@echo off
cd /d "%~dp0"
:loop
DayZServer_x64.exe -config=serverDZ.cfg -port=2302 -profiles=profiles -doLogs -adminLog -freezeCheck "-mod=@CF;@Dabs Framework;@Community-Online-Tools;@DayZ-Expansion-Core;@DayZ-BattleRoyale"
echo Server exited, restarting in 5 seconds...
timeout /t 5 /nobreak >nul
goto loop
```

**Linux** (systemd, `/etc/systemd/system/dayz-br.service`):

```ini
[Unit]
Description=DayZ Battle Royale server
After=network-online.target

[Service]
User=dayz
WorkingDirectory=/home/dayz/server
ExecStart=/home/dayz/server/DayZServer -config=serverDZ.cfg -port=2302 -profiles=profiles -doLogs -adminLog -freezeCheck "-mod=@CF;@Dabs Framework;@Community-Online-Tools;@DayZ-Expansion-Core;@DayZ-BattleRoyale"
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

The [in-place reset](In-Place-Reset) runs several matches in one process, but it **still needs the loop**. It falls back to an exit whenever a reset cannot run, and it restarts the process on purpose after `in_place_reset_max_matches` matches.

**Settings files are read once per process.** An edit takes effect at the next restart, which by default is the next match.

## 6. Fresh storage every match

A Battle Royale map should start every match clean. The BR missions turn persistence off in `db\economy.xml` (`save="0"` everywhere), so a restart re-rolls the loot and puts vehicles back. See [Mission files](Mission-Files#what-the-br-missions-change). If you build your own mission from a stock one, do the same. Otherwise players rejoin their persisted characters and vehicles stay where the last match left them.

You can also delete the mission's `storage_*` folder between runs. That folder is where DayZ keeps the persistence files.

## Next

- [Mission files](Mission-Files): what a BR mission is and which one to use.
- [serverDZ.cfg](ServerDZ-cfg): the keys the mod reads.
- [Native hooks](Native-Hooks): optional, but recommended for locking the server during a match.
