# Optional addons

Besides the game mode, the mod ships a set of small independent addons. Each is its own PBO inside the mod folder (`extra_*.pbo`, `party.pbo`). **All of the ones listed below are built and loaded by default.**

## Can I turn one off?

**Not by deleting its PBO from a Workshop install.** An addon is excluded at build time: its `config.cpp` is renamed to `config.cpp.disabled` and the mod is rebuilt, for both the server and the clients. Removing a PBO from the server alone:
- breaks player synchronisation for SafeZone and PreventWeaponRaise, which register state on both sides;
- leaves clients sending requests nobody answers for Party, Map, KillFeed and AutoRun.

What a Workshop operator *can* change is listed in the **Switch** column: a settings file, a `serverDZ.cfg` key, or nothing. To remove an addon, build the mod yourself ([Building from source](Building-from-Source)) or ask on Discord.

## The addons

| Addon | What it does | Runs on | Switch |
|---|---|---|---|
| **Party** | Parties/squads, the party menu (P), name tags, world pings (T/Y) | both | [`party_settings.json`](Party-Settings) |
| **Map** | Full-screen map (M), markers, HUD minimap (N) and compass (K), zone circles | both | [`map_settings.json`](Addon-Settings#map_settingsjson) |
| **MapSatellite** | Satellite imagery on the map instead of the topographic one | client config | none; build-time only |
| **KillFeed** | The kill feed | both | [`killfeed_settings.json`](Addon-Settings#killfeed_settingsjson) |
| **SafeZone** | The lobby truce: no player-on-player damage and no firing. Battle Royale turns it on in the lobby and off when players are released after the drop | both | none (driven by the game mode) |
| **AutoRun** | Auto-run on **Z** (Shift+Z starts at a sprint). Cancelled by movement keys, stance changes, vehicles, ladders, climbing, swimming | both | the key is rebindable |
| **EarPlugs** | **J** cycles off → light (×0.40) → heavy (×0.12) game volume, with a muffle effect. Voice volume is untouched | client | per player |
| **LimitUnconsciousTime** | Knocked-out players wake after 5 s | server | `BRDisableUnconsciousness = 1` (never unconscious, forced prone instead) |
| **PreventPlayerModifiers** | No hunger, thirst, cold, flu, pneumonia, wound infection, broken legs or shivering. Cholera, salmonella, contamination and some others remain | both | none |
| **PreventWeaponRaise** | The weapon is not forced up when standing against a wall | both | `BRDisablePreventWeaponRaise = 1` restores vanilla |
| **SpawnWithAmmoAndMagazine** | Every Central Economy firearm spawns with 1–2 magazines (or ammo) next to it | server | `BRDisableSpawnWithAmmo`, `BRMinSpawnAmmo`, `BRMaxSpawnAmmo` |
| **SpawnWeaponChambered** | Weapons spawn with a round chambered and a magazine where possible | server | none |
| **DefaultFullAuto** | Weapons spawn on full-auto when they have it | server | none |
| **SpawnWithBattery** | Items that take a battery spawn with one | server | none |
| **SpawnCarFull** | Vehicles spawn with 30–100 % fuel, full coolant and oil. Other mods' vehicle spawn setup, Expansion's included, is skipped | server | none |
| **RandomMenuGear** | Dresses the main-menu character in random gear. Cosmetic only | client | none |
| **ChangeFeedbackURL** | Points the main menu's feedback link at this project | client | none |
| **Vehicle3PPDefaultFix** | Fixes the default camera of the third-party Vehicle3PP mod. Does nothing without it | both | none |

The `serverDZ.cfg` keys are described in [serverDZ.cfg](ServerDZ-cfg#gameplay-switches-optional-addons).

## Conflicts with other mods

| Conflict | Fix |
|---|---|
| **DayZ Expansion's safe zone** stacks on top of the lobby truce | Set `"Enabled": 0` in Expansion's `SafeZoneSettings.json` |
| **DayZ Expansion's auto-run** also fires on Z | Rebind one of them, or turn off Expansion's auto-run (`EnableAutoRun` 0 in its settings) |
| **COT's sidebar** toggles on Y, which is also "clear my pings" | Admins can rebind either in Options → Controls |
| **NulledKillfeed** is not suppressed by the kill feed | Remove it, or turn its feeds off in its own settings |
| **Other vehicle-spawn mods** lose their setup to SpawnCarFull | Known limitation |
