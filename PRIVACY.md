# Privacy

Clipwynd 0.8.1, 30 December 2026. In short: **what you record stays on your PC.** There is no account, no advertising and no tracking, and nothing is sent to us.

## What is kept, and where

Everything is on your own PC, and you can look at it, copy it or delete it at any time.

- **Your videos, clips and screenshots:** in the recordings folder, which you choose in Settings. A hidden folder `.clipwynd` inside it holds the small pictures, the list of your videos and your stats. When the drive with that folder is not connected, new recordings go to `Videos\Clipwynd` until it is back, and Clipwynd says so.
- **Your settings, a log and game pictures:** in `%LOCALAPPDATA%\Clipwynd`. A stream key is stored there encrypted, so that only your Windows account can read it. The log says what the app did, with the names of games, files and folders, the titles of game windows, and your own results in matches. It is only shared if you send it to somebody, so read it through before you do. There is also a second copy of your settings (`settings.json.bak`), and, when they were damaged once, the damaged file (`settings.json.broken`). Versions before 0.8.1 also wrote the names of players in it, so look through an older log before you share it.
- **Copies:** music you add to a clip is copied into `.clipwynd`, so that it still works when you move the song. Files made for sharing, such as a Discord copy, are deleted after a week. What you delete is kept for 14 days, so that you can bring it back, or shorter when your storage limit needs the space.
- **In the folder of a game:** only when you press Turn on for its match detection. Counter-Strike 2 and Dota 2 get one small file, `gamestate_integration_clipwynd.cfg`. In Rocket League one line of its stats settings changes, with a copy of the old file beside it (`.clipwynd-backup`). Settings > Games > Turn off takes this back.
- **Your stats:** only your own numbers. In Rocket League, the names of other players can be in the bookmarks of your own video, such as who scored.

Your voice is recorded only if you switch the microphone on. Switching it off works at once, also in the middle of a recording or a stream. "Everything I hear" also records other people in a voice chat. In many countries you must tell them, or ask them first.

## What goes over the internet

- **Looking for updates:** twice a day Clipwynd reads one small file from GitHub, and downloads the new version when you press Update. As with every website, GitHub then sees your internet address. [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) says what it does with that. You can switch this off in Settings > Hotkeys and app > Updates.
- **Streaming:** only when you press Go live. Your video then goes to the service you chose, such as Twitch or YouTube, over an encrypted connection and under its own rules. If viewers would see your whole screen instead of a game, Clipwynd asks first.
- **Microsoft's part that shows the window (WebView2):** it belongs to Windows, and can send Microsoft data about how it works, following your choice in Windows Settings > Privacy & security > Diagnostics & feedback. Clipwynd has turned off its web address check and its crash reports. [Microsoft explains it here](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy).
- **Links** open in your own browser, only when you click them.

The recording engine comes from OBS Studio. In versions before 0.8.1 two of its parts looked for new lists at obsproject.com when a recording started, which showed that website your internet address and the version of the engine. Since 0.8.1 they no longer do.

Match news from games is read on your own PC and is not sent anywhere.

## Deleting everything

First press Turn off in Settings > Games for the games where you turned match detection on. Uninstalling then removes the program and leaves your videos and settings, so that nothing is lost by accident. To remove the rest, delete your recordings folder and the folder `%LOCALAPPDATA%\Clipwynd`.

## Children

There is no account and nothing is sent to us, so we do not know who uses Clipwynd, children included. GitHub, Twitch, YouTube and other services you use together with it have their own rules, also about age.

## Questions

Ask at https://github.com/Nalashwag11/Clipwynd/issues. That page is public, so do not put anything private in it.
