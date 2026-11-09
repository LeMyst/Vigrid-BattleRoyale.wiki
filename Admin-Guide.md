# Admin guide

Who counts as an admin, how to get the Battle Royale panel in Community Online Tools (COT), what each control does, and admin spectate.

## Two kinds of admin rights

| | `admins_steamid64` (the mod's list) | COT roles and permissions |
|---|---|---|
| Where | `profiles\Vigrid-BattleRoyale\general_settings.json` | `profiles\PermissionsFramework\` |
| Grants | Every Battle Royale panel action, admin spectate, exemption from the late-join kick and the lobby leash, joining mid-match | **Seeing** the panel in COT, and the panel actions its permissions cover |
| Can a mission change it? | **No**, it is locked against mission overrides | No |

**For yourself and trusted co-owners, use both:** put your SteamID64 in `admins_steamid64`, and give your COT account the `admin` role. The mod's list alone does not make the panel appear, and COT alone does not give admin spectate or the late-join exemption. **For moderators, COT alone is enough:** a role can grant any subset of the panel's actions ([below](#a-moderator-role)).

### Adding yourself to `admins_steamid64`

```json
{
  "admins_steamid64": ["76561198000000001", "76561198000000002"]
}
```

Edit the profile's `general_settings.json` itself (a mission copy of this key is ignored), then restart. Find a SteamID64 on your Steam profile URL, or in the server's `.ADM` log.

### Getting the panel in COT

COT keeps a file per player in `profiles\PermissionsFramework\Players\<id>.json`, created when they first join. Add `"admin"` to its `Roles` list, with the server stopped:

```json
{
  "Roles": ["everyone", "admin"]
}
```

COT's `admin` role picks up the Battle Royale permissions automatically; the `everyone` role does not. Permission values in COT's files are `0` = inherit, `1` = deny, `2` = allow.

## The Battle Royale panel

Open COT and choose the Battle Royale module. It shows the current match state, the lobby status (players, ready count, waits), a scoreboard, the zone table and a player roster. Every button is re-checked on the server: a refused action is logged as `Rejected unauthorized … (needs <permission> or admins_steamid64)`, at most once per player and action every 30 s, with a count of the ones dropped. The roster is only requested by players allowed to see it.

| Group | Actions | Needs |
|---|---|---|
| **View** | See the panel, the status and the zone table | `BattleRoyale.StateMachine.View` |
| **Match** | Next state (skip ahead), pause, resume, airdrop in the circle or at you | `BattleRoyale.Match.Control` |
| **Lobby** | Hold the lobby (no automatic start) / release it; **Start Match Now** (skips every start check except the two-group minimum) | `BattleRoyale.Lobby.Control` |
| **Player** | The player roster; force one or every player ready; remove a player from the match without disconnecting them (also exempts them from the late-join kick) and add them back; unstuck (ignores the cooldown); teleport to the live circle; cancel a pending late-join kick | `BattleRoyale.Player.Manage` |
| **Announce** | A message to everyone or to one player: up to 200 characters, shown for 3–30 s (10 s by default) | `BattleRoyale.Announce` |
| **Zone** | Lock the next circle now; run a 25-run zone self-test on the live server | `BattleRoyale.Zone.Control` |

Any action is also allowed for anyone in `admins_steamid64`, whatever their COT permissions.

Notes:
- **Airdrops** need DayZ Expansion's missions module; without it both buttons do nothing. **Airdrop in Circle** drops inside the live circle, only during a round (not the lobby, warm-up or final round), and everyone is told. **Airdrop at Me** drops on you for staging, is refused while you have no body (for example while spectating), and only you are told.
- **Removing a player after the match started** records their finishing place; adding them back does not undo that.
- **Next state** in the lobby is a quick way to test alone: it moves on even when the start conditions are not met. With a single player, the match ends as soon as it starts.
- **Next state** is refused during the win screen and the restart, which it would otherwise break (the winner would go unrecorded, or the server would never restart).
- **Add back**, **unstuck** and **teleport to the live circle** refuse a dead or spectating player, and the panel greys those buttons out for them.

### A moderator role

Every role is a `.txt` file in `profiles\PermissionsFramework\Roles\`, and COT loads all of them. To let moderators watch the match, manage players and post announcements, but not skip rounds, start the match or move the zone, create `moderator.txt` with the server stopped:

```
BattleRoyale.StateMachine.View 2
BattleRoyale.Player.Manage 2
BattleRoyale.Announce 2
```

Then add `"moderator"` to each moderator's `Roles` list, as above. Permissions a role does not mention are inherited (`0`), so they stay off. On the next boot COT rewrites the file with every Battle Royale permission listed. The panel's roster needs `Player.Manage`.

ℹ️ Builds before `main` commit `7b22fab` (2026-11-08) registered only View, Match.Control and Lobby.Control with COT, and silently ignored role lines for the other three. On those builds the player, announce and zone actions are effectively limited to `admins_steamid64`.

### Discord / webhooks

Each action group posts to its own COT webhook type: **Match** (zone actions included), **Lobby**, **Player** and **Announce**. Subscribe a channel to them in COT's webhook settings (`profiles\CommunityOnlineTools\Webhooks.json`).

## Admin spectate

A free camera with target cycling and a name/health overlay, for moderating a match.

| Key | Action |
|---|---|
| **F3** | Enter or leave admin spectate. On the death screen: respawn as a non-participant (also the **ADMIN MODE** button) |
| **F5** | Switch between following a player and the free camera |
| **← / →** | Previous / next living player |
| **F6** | Skeleton overlay (drawn with COT, so COT must be loaded) |

Rules:
- Only for players in **`admins_steamid64`**, and only while `admin_spectate_enabled` is on ([General settings](General-Settings)). COT permissions play no part.
- **Only a non-participant can spectate.** An admin who is competing is refused, because a competitor with a free camera is a cheat. An admin who died can respawn as a non-participant with F3; their placement and corpse stay as they were.
- An admin who **joins during a match** is placed at the live circle as a non-participant, ready to spectate. With the [native hooks](Native-Hooks), use `adminbypass` rather than `serverlock` so admins can still get in once the server is locked.
- Admins in admin spectate never count towards the "N watching you" counter shown to players.
- Without the `spectatorbubble` [native hook](Native-Hooks), you only see players within about 1 km of your parked body.

## Useful habits

- **Hold the lobby** for an event: set `manual_start` to `1` in [Lobby settings](Lobby-Settings), or press Hold in the panel, then **Start Match Now** when everyone is in.
- **Warn before a restart**: an announcement to everyone.
- **Read the log** when something looks off: `BRLogLevel = 2;` in `serverDZ.cfg` makes the mod explain its decisions ([Logs & troubleshooting](Logs-and-Troubleshooting)).
