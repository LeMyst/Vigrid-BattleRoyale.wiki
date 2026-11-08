# Map & kill feed settings

Two of the bundled addons have a server settings file of their own. Like the others, each file is written with defaults on the first boot and re-saved at every boot, and **neither has a mission override**.

## map_settings.json

`profiles\Vigrid-Map\map_settings.json` · version 2

The map addon adds:
- a full-screen map (**M**), showing the circles, the hot zones and your teammates;
- a single shared marker per player (left-click to place, right-click to clear);
- an optional HUD minimap (**N**);
- a HUD compass (**K**).

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `2` | Do not edit |
| `enabled` | bool | `1` | Allow players to place map markers. The map itself always works |
| `minimap_allowed` | bool | `1` | Allow the HUD minimap. Off: N does nothing |
| `compass_allowed` | bool | `1` | Allow the HUD compass. Off: K does nothing |
| `label_max_length` | int | `32` | Marker labels are cut to this many characters |
| `clear_markers_on_disconnect` | bool | `0` | Remove a player's marker when they disconnect. Off: the marker stays, so a squad keeps its objective when someone drops |

Markers are cleared when a lobby opens.

Each player also has a client-side `Vigrid-Map\map_client.json` in their own game profile. It remembers whether they turned the minimap (off by default) and the compass (on by default) on. A HUD element shows only when the server allows it **and** the player has it on.

Logging: `MapLogLevel` in [serverDZ.cfg](ServerDZ-cfg), or `-map-trace` … `-map-none`.

## killfeed_settings.json

`profiles\KillFeed\killfeed_settings.json` · version 2

The kill feed lists kills in the corner of the screen. Battle Royale turns it on at the start of the match and off at the win screen; deaths to the zone are labelled as such.

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `2` | Do not edit |
| `enabled` | bool | `1` | Master switch. Off: the server sends nothing |
| `show_distance` | bool | `1` | Show the distance on gunshot kills |
| `show_environment_deaths` | bool | `1` | Show deaths with no killer: the zone, falls, starvation, infected, animals |
| `suppress_other_killfeeds` | bool | `1` | Turn off DayZ Expansion's kill feed while this one runs, so a death is not announced twice. In memory only; Expansion's own settings file is not changed |

⚠️ **Other kill-feed mods.** NulledKillfeed is *not* suppressed: remove it, or zero every `"active"` in its own settings. It also uses the `profiles\KillFeed\` folder, so do not delete that folder thinking it only holds this addon's file.

Logging: `KillFeedLogLevel` in [serverDZ.cfg](ServerDZ-cfg), or `-killfeed-trace` … `-killfeed-none`.

## Player-side files

These live in each player's own DayZ profile and are not server settings:

| File | What it remembers |
|---|---|
| `Vigrid-Map\map_client.json` | Minimap and compass on/off |
| `Vigrid-EarPlugs\earplugs_client.json` | The ear-plug level (J) |

See [Optional addons](Optional-Addons) for every addon and the switches that live in `serverDZ.cfg`.
