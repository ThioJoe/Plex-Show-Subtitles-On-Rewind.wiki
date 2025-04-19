Below is the current default `settings.ini` template file containing default values and descriptions for each setting.

Up to date as of version: `1.4.0`

```ini
# ----------------------- Standard Settings -----------------------

	# The full URL of your local server, including http, IP, and port.
	# If https:// doesn't work, you can use http:// but only do that if it's on a local network.
Server_URL_And_Port=http://127.0.0.1:32400

	# Rewinding further than this many seconds will cancel the displaying of subtitles.
	# Default Value: 60  |  Possible Values: Any positive number (decimals allowed)
Max_Rewind_Seconds=60

	# What to do when the play/pause button is double-clicked.
	# ToggleSubtitles will manually toggle subtitles immediately. If they are toggled on, they will stay on until toggled off.
	# ToggleRewindMonitoring will toggle whether rewinds from triggering subtitles. You can still use the manual toggle double/triple click hotkey if set.
	# Default Value: ToggleSubtitles  |  Possible Values: ToggleSubtitles, ToggleRewindMonitoring, None
DoubleClick_PlayPause_Hotkey_Action=ToggleSubtitles

	# Default Value: ToggleRewindMonitoring  |  Possible Values: ToggleSubtitles, DisableMonitoring, None
TripleClick_PlayPause_Hotkey_Action=ToggleRewindMonitoring

	# (True/False) If true, this app will default to NOT automatically toggle subtitles on rewinds.
	# You can still toggle subtitles using one of the double or triple click hotkeys. You can also re-enable monitoring using a hotkey.
	# Default Value: False
Manual_Mode_Only=False

	# (True/False) If true, this app will remember if you MANUALLY enable subtitles at the TV-show level. It will enable subs when any episode of that show is played.
	# Note 1: The same remembered shows list will apply across all users and devices. Be aware of this if there are multiple users of your server who watch the same shows.
	# Note 2: This only remembers the Enabled subtitle state. For example it cannot override the Always_Enable_Subtitles_Mode setting or Libraries_To_Always_Enable_Subtitles libraries.Default value: False
Remember_Subtitles_For_TVShow_Mode=False

	# A comma separated list of library names where subtitles will be enabled for all shows/movies within it.
	# Not case sensitive, and quotes and leading/trailing spaces wil be trimmed off.
	# Example:   Movies, TV Shows, Whatever Custom Library Name
Libraries_To_Always_Enable_Subtitles=

	# (True/False) If true, instead of monitoring for rewinds, the app simply will always enable subtitles whenever a new playback session starts.
	# Subtitles can still be disabled via the ToggleSubtitles hotkey action, and monitoring can be turned on via the ToggleRewindMonitoring hotkey action.
	# This will also override any other rewind-related monitoring settings. It will also override the Remember_Subtitles_For_TVShow_Mode setting.
	# Default Value: False
Always_Enable_Subtitles_Mode=False

	# The maximum time in milliseconds between each individiual click to be considered for double and triple clicks.
	# Try 500ms or more if you have trouble activating it. Be aware that a higher threshold could cause higher chance of false positives, 
	#      because the periodic 'playing' notifications the Plex server sends (every ~5 seconds) are indisinguishable from notifications sent on play button presses.
	# Default 400  |  Possible Values: Any positive whole number.
Click_Time_Threshold_Milliseconds=400

	# This allows you to define a filter for which subtitle track will be chosen. If left empty it will always choose the first subtitle track.
	# It should be a comma separated list of words or phrases, where it will try to look for any subtitle tracks that have a name that matches ALL the listed phrases.
	# You can also start a word/phrase with a hyphen (-) to require it NOT match that. So you can exclude 'SDH' subtitles by putting '-SDH' (without quotes).
	# Note: Not case sensitive, and any quotes and/or leading/trailing spaces for each item will be trimmed off. It uses the subtitle track displayed in Plex.
	# Example to prefer English non-SDH subtitles:   Subtitle_Preference_Patterns=english,-sdh
Subtitle_Preference_Patterns=

	# (True/False) If true, the app will prefer external subtitles over embedded ones, if there are multiple matches to the above preference patterns, or no matches.
	# The above patterns still take priority though. Meaning if the only subtitle tracks matching your above patterns are embedded, it will use those embedded ones.
	# Default Value: True
Prefer_External_Subtitles=True

# ----------------------- Advanced Settings - (Most people shouldn't need these) -----------------------

	# The log level to use. DebugExtra contains additional 'noisy' less useful data that is mostly ignored anyway.
	# Default: Info  |  Possible values (Least to Most Detailed): Error, Warning, Info, Verbose, Debug, DebugExtra
Log_Level=Info

	# (True/False) Log to a file in addition to the console. This will create a log file in the same directory as the app.
Log_To_File=False

	# (True/False) Skip the authorization step. (Not Recommended to enable, and not supported if functionality doesn't work right)
	# This will only work if you have configured the server to allow connections from specific devices without authorization.
	# Note: Event based polling might not work if this is true. If it doesn't work after going idle, try setting Use_Event_Polling to false.
Skip_Auth=False

	# (True/False) Use event polling instead of timer polling. Only disable this if you have issues with maintaining the plex server connection.
	# Default Value: True
Use_Event_Polling=True

	# How often (in seconds) to check for rewinds during active playback.
	# The lower this value, the faster it will respond to rewinds. However setting it below 1 second is NOT recommended because most players will only update the timestamp every 1s anyway.
	# Default Value: 1.2  |  Possible Values: Any positive number (decimals allowed).
Active_Monitor_Frequency_Seconds=1.2

	# Only applicable when NOT using event polling mode. How often to check for playback status (in seconds) when no media is playing.
	# Default Value: 30  |  Possible Values: Any positive number (decimals allowed)
Idle_Monitor_Frequency=30

	# After you rewind further than Max_Rewind_Seconds, for this many seconds further rewinds will be ignored.
	# This is so if you are rewinding by clicking the back button many times, it doesn't immediately start showing subtitles after you pass the Max Rewind threshold.
	# Default Value: 4  | Possible Values: Positive number or decimal, or 0
Max_Rewind_Cooldown_Seconds=4

	# The maximum time in milliseconds to wait for a response from the server before timing out between checks.
	# Should be shorter than the active frequency (but not required, like for testing). You can also use 'auto' to automatically use 90% of the active frequency.
	# Default Value: auto  |  Possible Values: Any positive whole number, or "auto" (without quotes)
Active_Timeout_Milliseconds=auto

	# (True/False) Allow multiple instances of the app to run at the same time. Not recommended, mostly used for debugging.
	# Default Value: False
Allow_Duplicate_Instance=False

# ----------------------- Experimental & Development Settings  -----------------------
# These are mostly for debugging, probably don't mess with them. Changing these could cause unexpected behavior.

	# (True/False) If true, the polling pass immediately following a notification event will be discarded because it probably has no new info.
	# Default Value: True
Discard_Next_Pass=True

	# (True/False) If true, the app will skip processing messages that have the same playback offset as the last session status check.
	# Default Value: True
Ignore_Pass_If_Same_View_Offset=True

	# (True/False) If true, the app will send commands directly to the device IP instead of going through the server.
	# Default Value: True
Send_Command_Direct_To_Device=True

	# After subtitles are disabled, there is a short delay when the player actually disables them. This accounts for that.
	# Default Value: 3  |  Possible Values: Any positive number (decimals allowed)
Pending_Disabled_Cooldown_Seconds=3

	# (True/False) If true, this app will disable subtitles on the player on app startup and when a new session is detected.
	# Default Value: False
Disable_Subtitles_On_New_Sessions=False

	# Within about 10 seconds of a player app starting a new session, it doesn't seem to respond to subtitle commands correctly, so this delay prevents subs from being activated in that time. Or set to 0 to disable.
	# Default Value: 10  |  Possible Values: Any positive whole number.
Initial_Session_Delay_Seconds=10


```