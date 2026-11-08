# Building from source

For contributors, or for operators who want to change something the settings cannot, such as removing an [optional addon](Optional-Addons). Server operators normally use the Workshop items ([Installing the server](Installing-the-Server)).

The full developer documentation is in the repository's [`CLAUDE.md`](https://github.com/LeMyst/Vigrid-BattleRoyale/blob/main/CLAUDE.md) and [`Docs/`](https://github.com/LeMyst/Vigrid-BattleRoyale/tree/main/Docs). This page is the short version.

## Requirements

- Windows.
- **DayZ Tools** (Steam), with the **`P:\` work drive** mounted.
- DayZ and the DayZ server installed.
- Python 3, for the static checks.

## One-time setup

1. Clone [LeMyst/Vigrid-BattleRoyale](https://github.com/LeMyst/Vigrid-BattleRoyale) into a folder named **`Vigrid-BattleRoyale`**.
2. Copy `Workbench\user_sample.cfg` to `Workbench\user.cfg` and fill in at least:
   - your work drive, build output folder, signing key folder and key name;
   - the game and server folders, and the missions;
   - the profile folders.

   `user.cfg` is not tracked by git, and its values override `Workbench\project.cfg`.
3. From `Workbench\Batchfiles\`, run `SetupMod.bat`. It links `P:\Vigrid-BattleRoyale\` to your checkout, and copies the offline test mission into the game's `Missions\` folder. Re-run it after a DayZ update.

All batch files must be run with `Workbench\Batchfiles` as the current directory.

## Build

| Command | What it does |
|---|---|
| `Deploy.bat` | Binarise, pack and sign every PBO into `<ModBuildDirectory>\@Vigrid-BattleRoyale\` (2–5 min). The result is in `Workbench\Logs\Build.log`, with a `Build.success` or `Build.failure` marker |
| `Deploy.bat rebuildAll` | Wipe the output and rebuild everything |
| `Check.bat` | The static check suite (`python Tools/check.py`). Needs neither `user.cfg` nor `P:`; CI runs it on every pull request |

Each top-level folder with a `config.cpp` becomes one PBO. To remove an optional addon, rename its `config.cpp` to `config.cpp.disabled`, rebuild, and **delete the old `.pbo` and `.bisign` from the output by hand**: an incremental build does not always remove them.

The build copies your public key (`.bikey`) into the mod's `keys\` folder. Servers running your build need that key, and players need your build. A self-built mod is a different mod from the Workshop one.

## Test

| Command | What it does |
|---|---|
| `LaunchOffline.bat` | Single player, client-side features only (HUD, menus, map). No server code runs offline |
| `LaunchLocalMP.bat 2` | A local server plus 2 clients |
| `Release.bat LaunchServer.bat` | The same, with the **retail** server exe and without the diagnostic flags |

⚠️ The local launchers use `DayZDiag_x64.exe` with `-newErrorsAreWarnings=1`, which turns fatal addon and config errors into silent warnings. A change to a `config.cpp`, `requiredAddons` or a `#ifdef` guard has to be checked with `Release.bat` before it ships.

Read the `.RPT` and `script_*.log` in the profile folders after a run.

## Contributing

Open an issue or a pull request on [GitHub](https://github.com/LeMyst/Vigrid-BattleRoyale), or discuss it on [Discord](https://discord.gg/egJWhJAf8b). Keep `python Tools/check.py -W` green: CI runs exactly that.
