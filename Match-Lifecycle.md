# Match lifecycle

What a server does from boot to the end of a match, from the operator's point of view. The names in brackets are the files and keys that control each step.

## The phases

| # | Phase | What happens | Ends when |
|---|---|---|---|
| 1 | **Lobby** | Players spawn at the lobby point with the lobby items. They are healed every few seconds, cannot hurt each other (the lobby truce) and are pulled back if they wander off. They ready up with **F1** | The start conditions below are met |
| 2 | **Countdown** | Joining is closed: [the server locks](#locking-the-server), and the roster is frozen. Forced team sizes are applied ([Party settings](Party-Settings)) | `time_to_start_match_seconds` (30 s) runs out |
| 3 | **Spawn selection** *(optional)* | A map opens and each player picks where to drop. Party members are pulled next to their leader. Other players' picks can show as a heat map | `spawn_selection_duration` + `spawn_selection_extra_time` |
| 4 | **Prepare** | Every player gets the match loadout (`player_starting_clothes` / `player_starting_items`) and is teleported to their pick, or to an automatic spawn ([Spawns settings](Spawns-Settings)) | Everyone has been placed |
| 5 | **Warm-up** | Players stay frozen for `time_until_teleport_unlock` (10 s), then are released to loot. The first circle is shown on the map (`show_first_zone_at_start`) | `round_duration_minutes × 60 / 2` seconds (150 s by default) |
| 6 | **Rounds** × N | One round per circle (`num_zones`, fewer for a small turnout). Each round announces its circle and locks it at 80 % of the round; from then on the zone outside hurts. Optional airdrop per round | `static_timers` per round ([Zone settings](Zone-Settings)) |
| 7 | **Final round** | The last circle stays in play for half of `static_timers[0]`, then **closes completely**: the whole map is outside the zone and takes full zone damage | One group left |
| 8 | **Win** | The win screen for the last group standing; the kill feed stops | 15 s |
| 9 | **Restart** | The leaderboard and `last_match.json` are saved. Then **the server exits after 10 s**, or runs an [in-place reset](In-Place-Reset) if enabled | — |

**A match ends as soon as one group is left**, in any phase from the warm-up on. Without parties every player is their own group. A surviving party has already won; its members are never asked to fight each other.

**One match per process.** By default the server exits at the end of every match, and your restart loop starts the next one ([Installing the server](Installing-the-Server#5-the-restart-loop)). The restart is also what re-rolls the loot. With the [in-place reset](In-Place-Reset) the same process runs several matches.

## Starting the match

The full rules are in [Lobby settings](Lobby-Settings#starting-the-match). In short:

- **Nothing starts before `min_waiting_time`** (300 s) after the lobby opened.
- **The ready-up vote** (default): the match starts once at least `minimum_players` (10) have loaded, there are at least two groups, and `ready_up_percent` (80 %) of the players have pressed **F1**.
- **Autostart** (default, part of the vote system): the number of ready players needed starts at `maxPlayers` and falls to zero over `autostart_delay` (750 s) after the first player joined. A full, ready lobby starts at once and a thin one eventually; autostart needs two ready players and two groups, but not `minimum_players`.
- **Without the vote** (`use_ready_up` 0): the match starts as soon as `minimum_players` have loaded and there are two groups.
- **Brakes:** `min_waiting_time_not_full` makes a lobby that is not full wait longer; `manual_start` hands the start to an admin ([Admin guide](Admin-Guide)).

Once a start fires, it waits up to 30 s for players still on a loading screen.

## Players joining late

A player who connects during the lobby or the countdown joins the match normally. From spawn selection onward, a new connection is not part of the match: the player spawns in the lobby, sees a notice, and is disconnected `late_join_kick_seconds` (15 s) after their game has finished loading. Players listed in `admins_steamid64` are exempt. An admin joining mid-match is placed at the live circle as a non-participant, ready to spectate ([Admin guide](Admin-Guide)).

A player who **disconnects** during the match is out of it.

## Locking the server

When the countdown starts (phase 2), the mod tries to stop new players joining:

| Mechanism | Needs | Notes |
|---|---|---|
| The `serverlock` hook | [dzhooks](Native-Hooks) | The recommended way. Locks at the countdown, unlocks at boot |
| `server_lock.txt` + the `scriptlock` / `adminbypass` hooks | [dzhooks](Native-Hooks) | `adminbypass` lets whitelisted admins in mid-match |
| `use_autolock` | An HTTP endpoint that locks the server over RCon | No unlock call; incompatible with the in-place reset. See [Server settings](Server-Settings) |
| Vigrid API | `enable_vigrid_api` | Vigrid's own servers only |

Without any lock, late joiners still get in, then are kicked after `late_join_kick_seconds`.

## What players see between matches

At the end of a match, a player who is still connected is disconnected when the server exits and reconnects through the launcher. With the [in-place reset](In-Place-Reset) they stay connected and get a fresh body in the next lobby.

Dead players see a death screen with their placement. With `spectate_enabled` they follow a teammate or their killer; otherwise they are returned to the main menu after 15 s ([General settings](General-Settings)).
