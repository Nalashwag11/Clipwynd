# Is Clipwynd safe to use with online games?

**Short answer:** Clipwynd is built to stay outside your games, and we found no game company rule against recording this way. But no recorder can promise zero risk. Only the game companies decide what their anti-cheat accepts, and they can change it any day.

Checked on 24 December 2026 by reading Clipwynd's code and the game companies' public pages. ARC Raiders, WARDOGS, Cyberpunk 2077 and Minecraft were added on 29 December 2026, and more games the same day.

## What Clipwynd does near a game

- **Films from outside.** It uses a normal Windows feature that records a window (Windows Graphics Capture). Nothing is put into the game.
- **Looks at which window is in front.** It asks Windows for the window's title and size and the program's file name, to know which game is open.
- **Shows small messages.** This is an ordinary window on top. It is not drawn inside the game, and it does not hide from recordings.
- **Listens for its hotkeys.** Windows tells Clipwynd when one is pressed. Some games block that for every other program. So while a game is open and in front, Clipwynd also asks Windows whether the few keys you chose are down (`GetAsyncKeyState`), the way OBS does. It asks about no other key, stores nothing, and uses no keyboard hook.
- **Looks for updates.** It reads one small file with the newest version number from GitHub and sends nothing about you. You decide when to update, and it refuses while a game is open.
- **Reads match news the game itself offers,** on your own PC only:
  - Rocket League: Psyonix's [Stats API](https://www.rocketleague.com/en/developer/stats-api). "Turn on" changes one line in the settings file of that API, after making a backup, and "Turn off" puts it back.
  - Counter-Strike 2: Valve's [Game State Integration](https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration). "Turn on" adds one small settings file, and "Turn off" removes it.
  - Dota 2: the same system from Valve. "Turn on" adds one small settings file, "Turn off" removes it, and you add one launch option in Steam yourself.
  - League of Legends: Riot's Live Client Data. Nothing is changed. The kind of game, and whether everybody else is a bot, are read only to leave practice games out. Your own champion's name is shown with your own match, after it was recorded. Nothing about other players' champions is shown.

## What it does not do

It does not read or change a game's memory, change game program files, press keys or move the mouse for you, install drivers, need administrator rights, or show you anything during a match that the game does not show.

Earlier versions had a setting for black videos that loaded recording code into a game. It is gone since 0.3.0, and the files it needed are no longer part of the app.

## What it turns off by itself

In the games below, Clipwynd leaves something out because of what the game companies say. It tells you when the game starts, through Windows' own notification. Settings > Games > Careful shows why, with a link, and lets you switch it back on. Recording goes on, from outside.

| Game | Messages over the game | Extra check for hotkeys |
| --- | --- | --- |
| THE FINALS, ARC Raiders, Marvel Rivals, Escape from Tarkov, Call of Duty, Apex Legends | off | off |
| Battlefield 6, Destiny 2, Helldivers 2, Grand Theft Auto V, Warframe, Overwatch, World of Warcraft, Diablo IV | off | on |

A game you add yourself with **Add a game** gets the same care when it is one of these.

A game that is not in this table was not approved by anybody. It means we found nothing that speaks against Clipwynd there, or found nothing at all.

## Game by game

Two different questions: may you record and share the video, and is an app like this one accepted? **No company here names Clipwynd or gives recorders a general yes.** We also found none that forbids them. "Not stated" means we looked and found nothing official.

| Game | Recording and sharing videos | Apps like this one |
| --- | --- | --- |
| Counter-Strike 2 | [Yes, Valve encourages it](https://store.steampowered.com/video_policy). Do not charge people to watch | Match news is official. [Trusted mode](https://help.steampowered.com/en/faqs/view/09A0-4879-4353-EF95) blocks software that loads into the game, which Clipwynd does not do. Recorders: not stated |
| Dota 2 | Yes, the same Valve policy | Match news is official. Recorders: not stated |
| Rocket League | [Yes, as fan content](https://legal.epicgames.com/en-US/epicgames/fan-art-policy). Ads on videos are fine | Match news is official ([Stats API](https://www.rocketleague.com/en/developer/stats-api)). Recorders: not stated |
| Fortnite | Yes, the same Epic policy | Not stated |
| League of Legends | [Yes](https://www.riotgames.com/en/legal), free to watch | Apps using the [in-game data should keep working](https://www.riotgames.com/en/DevRel/vanguard-faq), but [must be registered](https://developer.riotgames.com/policies/general). There is no list of approved apps |
| VALORANT | Yes, the same Riot policy | [Reading game memory is blocked](https://support.riotgames.com/en-us/riot/performance/game-memory-access-removed-for-third-party-apps), which Clipwynd does not do. Recorders: not stated |
| Overwatch | [Yes](https://www.blizzard.com/en-us/legal/2068564f-f427-4c1c-8664-c107c90b34d5/blizzard-video-policy), free to watch | Not stated. The [licence](https://www.blizzard.com/en-us/legal/fba4d00f-c7e4-4883-b8b9-1b4500a402ea/blizzard-end-user-license-agreement) bans tools that give an advantage or collect data from the game |
| Rainbow Six Siege | [Yes](https://www.ubisoft.com/legal/documents/videopolicy/en-US) | Not stated by Ubisoft. BattlEye says it [only bans actual cheats](https://www.battleye.com/support/faq/), and that normal overlays are generally fine |
| Grand Theft Auto V | [Yes, for fans, not for money](https://support.rockstargames.com/articles/7bNaeoMFTV0iUDGhStTXvz/policy-on-posting-copyrighted-rockstar-games-material). No videos of only cutscenes or the ending | Recorders: not stated. Rockstar warns that [overlays can cause technical problems](https://support.rockstargames.com/articles/1nenwhZlVrJY6CTFeSS2Fx/grand-theft-auto-online-battleye-faq) |
| Escape from Tarkov | No official video policy found. The [licence](https://www.escapefromtarkov.com/legals/license_agreement) (4.2.2, version of 30 October 2026) asks for permission to publish game footage. The company does run [campaigns with streamers](https://www.escapefromtarkov.com/news/id/311) | Not stated. The licence (4.3.4) bans outside software that captures or collects information shown or stored by the game, which is worded broadly enough to cover any recorder. BattlEye, its anti-cheat, says it [only bans actual cheats](https://www.battleye.com/support/faq/) |
| Rust | [Yes](https://github.com/Facepunch/Legal), also with ads | Not stated |
| Apex Legends | No clear policy page found. EA offers [material for streamers](https://www.ea.com/games/apex-legends/apex-legends/creator-resources-hub) | Not stated. The [agreement](https://www.ea.com/legal/user-agreement) bans programs that collect information from the game, which is worded broadly |
| Call of Duty | No official policy found | Not stated. The [terms](https://www.activision.com/legal/terms-of-use) ban unauthorised programs that collect information from the game, which is worded broadly. The anti-cheat [watches software that interacts with the game](https://www.callofduty.com/ricochet) |
| PUBG | No official policy found | Not stated. The [rules](https://pubg.com/en/clause/rules_of_conduct) ban unauthorised programs that make play unfair |
| ROB RUN | The [terms](https://store.steampowered.com/eula/4262460_eula_0) mention videos of your gameplay, and give the company the right to use them | Not stated. "Unauthorised software" is banned in a sentence about unfair advantage |
| THE FINALS | No general policy found | **Be the most careful here.** Embark says outside software that interacts with the game [can set off the anti-cheat, even by accident](https://id.embark.games/the-finals/support/faq/200-ban-enforcement-policy), and strongly recommends turning off overlays that are not needed |
| ARC Raiders | No general policy found | **As careful as with THE FINALS:** it is from the same company, Embark. Recorders: not stated |
| WARDOGS | [Yes, for personal streaming, recording and sharing](https://store.steampowered.com/eula/1867240_eula_0) | Not stated. The same terms ban cheats, automation and "any other unauthorised third-party software", which is worded broadly |
| Cyberpunk 2077 | [Yes, as fan content](https://cdprojektred.com/fan-content/), not for money except through partner programs such as YouTube's | Not stated |
| Minecraft | [Yes](https://www.minecraft.net/en-us/usage-guidelines) | Not stated. Servers can have rules of their own |
| Marvel Rivals | Not looked up | NetEase [bans a stats overlay (Blitz) and keyboard scripts](https://marvelrivals.com/guide/20250226/41348_1214569.html), and urges players to avoid add-ons and overlays. Recorders: not named |
| Battlefield 6 | Not looked up | EA [bans some kinds of overlay](https://www.ea.com/games/battlefield/battlefield-6/news/battlefield-6-anticheat-update-season-4), such as moving crosshairs, and macros. Recorders: not named |
| Destiny 2 | Not looked up | Bungie says [overlays generally do not work, and filming the window or screen does](https://help.bungie.net/hc/articles/360049199891). It says nobody is banned for common recording programs. Not checked on the page itself |
| Helldivers 2 | Not looked up | The company told players to [close overlays](https://steamcommunity.com/app/553850/discussions/2/4206994023681304166/) when the anti-cheat does not start. Recorders: not stated |
| Warframe | The company [makes no music claims](https://www.warframe.com/en/music-policy) against videos | [Any other software is at your own risk](https://support.warframe.com/hc/en-us/articles/360030014351-Third-Party-Software-and-You). Not checked on the page itself |
| World of Warcraft, Diablo IV | Yes, the same Blizzard policy as Overwatch | Blizzard says [overlays can cause crashes](https://support.blizzard.com/article/31366). The licence is the same as for Overwatch |
| Path of Exile 2 | [Yes, also with ads](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy) | Its [rules for tools](https://www.pathofexile.com/developer/docs/index) are about reading the screen for information and pressing keys, which Clipwynd does not do. Recorders: not stated |
| Delta Force | Not looked up | Its [anti-cheat page](https://www.playdeltaforce.com/en/m/anti-cheat.html) does not mention overlays or recorders |
| Sea of Thieves, Dead by Daylight, War Thunder, Hunt: Showdown | Not looked up | No rule about recorders found |

**The other games in the list were not looked up one by one.** Clipwynd records them in the same way, only from outside. That a game is in the list means that Clipwynd knows its name, not that its company has approved anything. Look at the rules of a game before you play it in ranked matches or tournaments with any recorder.

## To be extra careful

1. In any game that complains about overlays, turn off Settings > Hotkeys and app > Messages over the game. The sounds still tell you that a clip was saved. In the games above it is off already.
2. If a game or its anti-cheat warns about Clipwynd, close Clipwynd and [tell us](https://github.com/Nalashwag11/Clipwynd/issues).
3. For tournaments, ask the organiser first.
4. For Escape from Tarkov, ask its support whether a program that only records the game window is fine, and ask before earning money from videos.
