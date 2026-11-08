# Native hooks (dzhooks)

**Optional.** `dzhooks` is a native hook library for the DayZ dedicated server. Without it the mod builds, loads and plays the same. With it, the mod can:

- **lock the server** the moment a match countdown starts, so nobody joins a running match;
- **lift the ~1 km spectate limit**;
- **show the match phase in the server browser**: `My BR [LOBBY 12]`, `[STARTING 0:10]`, `[IN GAME 7 left]`, `[ENDING]`;
- **refill the loot** for the [in-place reset](In-Place-Reset).

Every one of these is switched on by a flag the hook itself injects into the scripts. With no hook, or with a module missing, that feature simply stays off.

## Getting it

Build the library from the **[serverkit composer](https://lemyst.github.io/dayz-serverkit/composer/)**: pick the modules, download the source package, and build it.

| Platform | Install |
|---|---|
| Windows | Put `XAPOFX1_5.dll` next to `DayZServer_x64.exe` |
| Linux | Start the server with `LD_PRELOAD="$PWD/dzhooks.so" ./DayZServer ...` |

Build from serverkit commit `377ca1c` (2026-11-07) or later. `ce_refill` needs `7c13ada` or later.

⚠️ **Run the package's `check_version.py` after every DayZ update.** The hook is pinned to one server build (1.30.164289 at the time of writing). A stale build **crashes the server**.

## Which modules to pick

| Module | Pick it? | What the mod does with it |
|---|---|---|
| `scriptdefine` | **Required** by every module below | Makes the hook's flags visible to the mod's scripts |
| `serverlock` | **Recommended** | Locks the server when the countdown starts and unlocks it at boot. The lock dies with the process, so a crash cannot leave the next boot locked. On by default |
| `spectatorbubble` | **Recommended** if `spectate_enabled` is on | A spectator's view follows their camera instead of their corpse, so they can watch anyone on the map. Without it, players further than ~1 km from the spectator's corpse are not sent to them. The mod then works around that by carrying the corpse along (gear dropped where they died). On by default |
| `announce` | **Recommended** (community servers) | Puts the match phase after the `hostname` that Steam advertises. Only the browser listing changes |
| `adminbypass` | Instead of `serverlock`, if admins must join mid-match | While locked, only IDs in `whitelist.txt` can connect. **Never together with `serverlock`** |
| `scriptlock` | Instead of `serverlock`, if something else also drives the lock | Locks from the lock file. Refuses everyone, admins included |
| `ce_refill` | **Required** for the [in-place reset](In-Place-Reset) | Refills map loot. Opt-in on the hook side too: `DZHOOK_CE_REFILL=1` |
| `highpriority`, `reservedslots`, `maxplayers`, `reconnectpriority`, `userlistreload`, `lockdrain` | Your choice | Queue and slot policy. The mod does not use them |

## Choosing how to lock

| You want | Use | Environment |
|---|---|---|
| A plain lock at the countdown (most servers) | `serverlock` | nothing to set |
| Admins able to join a running match (e.g. to spectate) | `adminbypass` + the lock file | `DZHOOK_SERVERLOCK=0`, `DZHOOK_ADMINBYPASS=1`, `DZHOOK_ADMINBYPASS_FILE=<profile>\Vigrid-BattleRoyale\server_lock.txt` |
| An external tool or panel that also locks the server | `scriptlock` + the lock file | `DZHOOK_SERVERLOCK=0`, `DZHOOK_LOCKFILE=<profile>\Vigrid-BattleRoyale\server_lock.txt` |

Windows example for `adminbypass`, set before `DayZServer_x64.exe` starts (for example at the top of your restart loop):

```bat
set DZHOOK_SERVERLOCK=0
set DZHOOK_ADMINBYPASS=1
set DZHOOK_ADMINBYPASS_FILE=C:\DayZServer\profiles\Vigrid-BattleRoyale\server_lock.txt
```

Linux example for `scriptlock`:

```bash
env LD_PRELOAD="$PWD/dzhooks.so" DZHOOK_SERVERLOCK=0 DZHOOK_LOCKFILE="$PWD/profiles/Vigrid-BattleRoyale/server_lock.txt" ./DayZServer ...
```

### The lock file

When the `serverlock` module is absent or switched off, the mod writes `profiles\Vigrid-BattleRoyale\server_lock.txt`:
- `1` when the match countdown starts;
- `0` at every boot.

Nothing unlocks at match end, on purpose: the server is about to exit, and the next boot writes `0`. `write_lock_file` in [Server settings](Server-Settings) turns the writes off. Turning it off does **not** clear an existing file.

Point **one** module at the file. With both `scriptlock` and `adminbypass` watching it, `scriptlock` refuses everyone and the bypass is moot.

### `adminbypass` details

- Its bypass list is the engine's own **`whitelist.txt`**, in the server folder next to the exe, not in the profile. The mod cannot write it.
- An entry is the **44-character ID from the `.ADM` log**, not a SteamID64, one per line. An optional `// comment` can follow it.
- Keep `whitelist.txt` in step with `admins_steamid64` by hand.
- Keep `enableWhitelist = 0` in `serverDZ.cfg`. The module turns the whitelist on while locked, and restores your setting on unlock.

⚠️ **Never combine `serverlock` with `adminbypass`.** `serverlock`'s lock is checked before the whitelist, so the admins `adminbypass` exists for are refused. And with `serverlock` present the mod never writes `1` to the file, so `adminbypass` would never lock at all.

## Checking it works

The mod prints its hook activity to the server `script_*.log`, at any log level:

| Line (prefixed `[DayZ-BattleRoyale]`) | Meaning |
|---|---|
| `[NativeLock] ServerUnlock() called` at boot, `[NativeLock] ServerLock() called` at the countdown | `serverlock` is active |
| `[NativeLock] wrote 0 to …` / `wrote 1 to …` | The lock file is in use |
| `[NativeBubble] DZHOOK_SPECTATORBUBBLE set: …` | `spectatorbubble` is active |
| `[NativeBubble] no spectatorbubble hook: corpses are carried …` | It is not, so the spectate range is ~1 km |
| `[NativeAnnounce] DZHOOK_ANNOUNCE set: …`, then `[NativeAnnounce] suffix '…'` | `announce` is active, and each name change |
| `[NativeRefill] DZHOOK_CE_REFILL set: …` | `ce_refill` is active |
| `[InPlace] enabled …` / `[InPlace] requested but OFF …` | Whether the [in-place reset](In-Place-Reset) will run |

The hook writes its own log lines too, e.g. `[serverlock] ServerLock() -> locked`.

To test, start the client through `DayZ_BE.exe` (BattlEye) with `-connect=<ip> -port=<port>`. A test of the lock alone does not need a whole match: write `1` into the lock file by hand and try to join.
