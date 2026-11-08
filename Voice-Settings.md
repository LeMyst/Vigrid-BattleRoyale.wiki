# voice_settings.json

`profiles\Vigrid-BattleRoyale\voice_settings.json` · version 1 · **mission override: yes**

Voice chat policy before the drop, and the on-screen list of who is speaking.

| Key | Type | Default | Effect |
|---|---|---|---|
| `version` | int | `1` | Do not edit |
| `party_only_voice` | bool | `1` | While players are frozen (countdown, spawn selection, preparing the drop), each player hears only their own party, and solo players hear nobody. The lobby stays open voice, and open voice returns when the match starts. Stops teams from planning their drop in public |
| `show_speaking_players` | bool | `1` | Show a list of players currently speaking near you |
| `speaking_list_during_match` | bool | `1` | Keep that list visible after the match starts. Off: lobby only |
| `voice_radius_whisper` | float (m) | `7` | How far a whispering player appears in the speaking list |
| `voice_radius_talk` | float (m) | `25` | The same for normal speech |
| `voice_radius_shout` | float (m) | `45` | The same for shouting |

**The three radii only decide who appears in the speaking list. They do not change what players actually hear**, which is DayZ's own proximity voice. They are ignored while party-only voice is active.

Party-only voice needs the [Party addon](Party-Settings) to know who is in which party. With parties disabled, every player is alone and hears nobody while frozen.
