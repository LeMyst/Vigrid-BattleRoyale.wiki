# party_settings.json

`profiles\Vigrid-Party\party_settings.json` · version 2 · **mission override: no**

The party (squad) system is bundled with the mod. Players form a party from the party menu (**P**), see their teammates' name tags and markers, and can place world pings (**T**). A party counts as **one group**: it wins together, and the match ends when one group is left.

The file sits in its own folder, `Vigrid-Party\`, not in `Vigrid-BattleRoyale\`. It is re-saved at every boot like the others, and values are clamped to the ranges below.

## Keys

| Key | Type | Default | Range | Effect |
|---|---|---|---|---|
| `version` | int | `2` | | Do not edit |
| `enabled` | bool | `1` | | Master switch. Off: party requests are refused, the P / T / Y keys do nothing, and **every player is their own group**, which makes it a solo server. ⚠️ Forced team size (`min_party_size`) is then silently ignored |
| `max_party_size` | int | `4` | 2–16 | Largest party players can build by invitation |
| `invite_ttl_seconds` | int (s) | `60` | 5–600 | How long an invitation stays open |
| `party_ttl_hours` | int (h) | `24` | ≥ 1 | Parties are kept across restarts (in `parties.json`). One unseen for longer is dropped at boot |
| `state_push_interval_ms` | int (ms) | `500` | 100–5000 | How often teammates' positions and status are sent for the HUD, name tags and compass |
| `nametag_max_distance` | float (m) | `0` | ≥ 0 | Hide teammate name tags beyond this distance. `0` = unlimited, with tags fading over 400 m |
| `nametag_min_alpha` | float | `0.35` | 0–1 | Name tag opacity at the far end of the fade |
| `show_hud_panel` | bool | `1` | | Not used by the current version |
| `leader_transfer_on_disconnect` | bool | `1` | | If the leader disconnects, leadership passes to the first online member. Membership survives a disconnect either way |
| `ping_enabled` | bool | `1` | | World pings (T to place, Y to clear) |
| `ping_max_per_player` | int | `3` | 1–10 | Pings per player; the oldest is replaced |
| `ping_ttl_seconds` | int (s) | `30` | 0–3600 | How long a ping lasts. `0` = until cleared |
| `ping_cooldown_ms` | int (ms) | `700` | 0–60000 | Minimum time between two pings |

## Forced team sizes (duos, trios, squads)

Party sizes are a ceiling chosen by players. To **force** a team size, set `min_party_size` in [`lobby_settings.json`](Lobby-Settings#forced-team-size). When the lobby closes, the server tops up undersized parties and groups the remaining solo players at random. The two files work together:

| Goal | `max_party_size` (party) | `min_party_size` (lobby) | `min_party_remainder` (lobby) |
|---|---|---|---|
| Solo only | — (set `enabled` to `0`) | `1` | — |
| Free parties up to 4, solos allowed | `4` | `1` | — |
| Strict duos | `2` | `2` | `1` |
| Strict squads of 4 | `4` | `4` | `1` |
| At least 2, up to 4 | `4` | `2` | `0` |

**Use `min_party_remainder` 1 when the minimum equals the maximum.** Mode 0 puts the leftover players into the smallest team, and when every team is already full that team goes over `max_party_size` (a team of 6 was measured with min 4 / max 4).

Forced grouping never reduces the match below two teams, so with very few players someone may stay short-handed. Members placed automatically are not saved to `parties.json`, so the next match regroups them.

Complete setups: [Duos & squads](Example-Duos-and-Squads).

## Logging

`PartyLogLevel` in [serverDZ.cfg](ServerDZ-cfg), or the launch parameters `-party-trace`, `-party-debug`, `-party-info`, `-party-warn`, `-party-none`.
