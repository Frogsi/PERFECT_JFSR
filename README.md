# PERFECT JFSR

A blue spark mod for Hwoarang in Tekken 8. When Hwoarang lands a **perfect** Just Frame Sky Rocket, a blue spark trail plays on top of the game's own JF spark. If you want, he also gets the Tekken 7 shout and a layered, louder spark sound.

The trail comes in any color you pick, with nine presets, and in four styles: Default, Electric, Solar and Cosmic. The bursts of a style can have a color of their own. The normal Just Frame Sky Rocket (JFSR) has a spark in its own color, so you see at once which one you hit. Four more moves can have the spark or the full trail: JF Flying Eagle (JFFE), JF Lightning Halberd (JFLH), the instant f,f,f+3 (iWR3) and the instant f,n,d,df+3 (iCD3). Each move has its own color, style and sounds.

Perfect means forward, exactly one frame of neutral, then down-forward + 4. The app is in English, Spanish and Korean.

https://github.com/user-attachments/assets/38245a80-7580-495d-b1db-9409c969335c

https://github.com/user-attachments/assets/fa5b6f3b-6f99-448a-9153-19e2cb2a073b

## Download

Get **`PERFECT_JFSR.exe`** from the [latest release](https://github.com/Frogsi/PERFECT_JFSR/releases/latest).

## Install

1. Close Tekken 8.
2. Run `PERFECT_JFSR.exe`. Windows shows a blue "Windows protected your PC" box: click **More info**, then **Run anyway**. See [Why Windows warns](#why-windows-warns).
3. Pick a language at the top right (English, Spanish or Korean). Then click a move at the top and choose its settings. Each move button shows what is picked, and a video shows how it looks:
   - **Looks like:** JFSR is the spark of a normal JFSR. Perfect is the full trail. iWR3 and iCD3 can also be Off.
   - **Trail:** the color of the move. Pick one of the nine presets, turn the color wheel or type a color code. **Save color** keeps up to 8 colors of your own.
   - **Style:** Default is the trail or the spark alone. Electric adds blue lightning, Solar adds fire, and Cosmic winds golden loops and sparks around the kick. The small wheel gives the style another color, and **Original** brings its own back. **Save color** keeps up to 8 colors for the styles too.
   - **Voice:** the game's shout or the Tekken 7 shout. iWR3 has a Tekken 7 shout of its own. JFFE and JFLH keep the game's voice, because Tekken 7 does not have these moves. The speaker on each button plays the sound first.
   - **Spark:** the game's JF spark sound, or a layered one (Clash, Break, Crackle, Flare, Shimmer) on top of it.
   - **Use on all moves:** the red button below the choices of Trail, Style, Voice and Spark puts that setting on every move, and **Undo** takes it back.
   - **Mix JFSR trails:** shows the color of the normal JFSR below the trail of this move. The video shows it too.
   - **Share template:** **Export** copies the settings of this move or of all moves as a short code. **Import** takes a code from another player and shows its look in the video first. **My templates** keeps up to 8 setups on your PC.
4. Click **Install**. A green banner shows when it is done. The app does not have to stay open: close it and start Tekken 8.

Using a mod manager? Some, like Tekken Resource Hub Mod Manager, switch every new mod folder off. After installing, switch **PERFECT_JFSR_P** on there once. While it is off, the mod plays nothing in game, and the app shows an orange banner. The app also finds the mod when a manager keeps it in a folder of its own.

The app finds Tekken 8 in your Steam libraries. If it does not, click **Choose the game folder**.

The app updates itself when you open it, and then brings the installed mod up to date. After an update it shows once what is new. If you allow it, the app also checks for updates when Windows starts: it runs in the background, updates itself and the mod if there is a new version, and closes itself. It asks you once, and the switch at the bottom right changes it. If you update from v0.3.1 or older, iWR3 and iCD3 start with the look of your normal JFSR. To change a setting later, open the app and click it: it is saved at once and applies the next time Tekken 8 starts. To remove the mod, close Tekken 8, open the app and click **Uninstall**.

## How it works

The app installs three things into your Tekken 8 folder:

| File | Where | What |
|---|---|---|
| `xinput1_3.dll` | `Polaris\Binaries\Win64\` | the mod |
| `JFSRNative.ini` | next to the DLL | the settings from the app |
| `PERFECT_JFSR_P\` | `Polaris\Content\Paks\Mods\` | the trails and sparks in every color and style, the shouts and the spark sounds |

Tekken 8 loads `xinput1_3.dll` from its own folder before the one in Windows. The mod's DLL passes every controller call on to the Windows DLL, so your controller works as before. It also starts the mod.

On start, the mod checks the game version. On a version it does not know, after a Tekken update, it watches the first seconds of the first match. If the fight data looks right, it turns on by itself; if not, it stays off until a new release. It finds the engine functions it needs by their byte patterns in the game's exe, and hooks one of them, `ProcessEvent`. That gives it one call per frame on the game's own thread.

Each frame it reads four values for both fighters:

- the current move number
- the frame within that move
- the battle frame counter
- the directions and buttons the game read on that frame

It keeps a short history of the inputs. When Hwoarang starts the Just Frame Sky Rocket (move 1834, first frame), the mod looks back through that history. Perfect means: df+4 came after exactly one frame of neutral, and forward came before the neutral. If the JF was perfect, the mod plays the trail on Hwoarang. If not, it shows the game's JF spark in the color you picked. With the Tekken 7 voice picked for the move, it also plays that shout and stops the normal one. With a layered spark sound picked, it plays that sound on the spark, on top of the game's own. This works for both sides, so an opponent's perfect JFSR shows on your screen too.

JF Flying Eagle (moves 1611 and 1817) and JF Lightning Halberd (move 1858) have no perfect version, so they need no input check. The mod plays the look you picked when the JF kick starts, on the right foot for Flying Eagle and the left foot for Lightning Halberd. It checks that the first kick of the string ran to its end, so a hit or block reaction that shares the move number does not set it off.

The game gives f,f,f+3 and f,n,d,df+3 no spark, so the mod checks their timing. The iWR3 counts when 3 comes at most 7 frames after the start of the f,f dash, or when it is buffered after a heat dash or a heat engager. The iCD3 counts when 3 comes together with down-forward or right at the start of the crouch dash.

The mod only reads the fight. It changes no move, input or frame data, and nothing the game sends online. It touches no game file. The effect and the sound play only on your PC.

## Built with

- **The mod:** C++17, built with MinGW-w64. [MinHook](https://github.com/TsudaKageyu/minhook) hooks `ProcessEvent`. The effect and sound play through the game's own Niagara and Wwise functions.
- **The effect and the shout:** a Niagara system made in Unreal Engine with the [Polaris](https://github.com/a5tronomy/Polaris) project, packed as mod paks.
- **The app:** updates itself from this repo's releases and checks each download against the SHA-256 that GitHub publishes. Built with [Tauri 2](https://tauri.app) with a Rust back end and a [React](https://react.dev) front end built with [Vite](https://vite.dev). The window runs in Microsoft Edge WebView2, which Windows 10 and 11 already have. The build packs the DLL and the paks into the exe. The fonts are [Nanum Myeongjo](https://fonts.google.com/specimen/Nanum+Myeongjo) and [IBM Plex Sans KR](https://fonts.google.com/specimen/IBM+Plex+Sans+KR).
- **Thanks:** the layout of the battle data was first pointed out by the data files of [T8VFX](https://github.com/johvtsu/T8VFX) by johvtsu. This mod uses none of its code.

## Why Windows warns

Windows SmartScreen warns about every app that is not signed with a paid code-signing certificate and not yet downloaded by many people. PERFECT JFSR is not signed yet, so the box comes up. It does not mean a virus was found: it only means Windows does not know the publisher yet.

To check the app yourself:

- It comes only from this page's [releases](https://github.com/Frogsi/PERFECT_JFSR/releases). Do not run a copy from anywhere else.
- Every release is built from the project's source, and GitHub shows the SHA-256 of each exe. You can also upload the exe to [VirusTotal](https://www.virustotal.com) before you run it.
- It changes only the files listed in [How it works](#how-it-works), and **Uninstall** removes them. If you allow the check when Windows starts, it also adds one startup entry for your Windows account. Turning the switch off or **Uninstall** removes it.

## Good to know

- Nothing else to install. Windows 10 and 11 already have what the app needs.
- The effect plays only on your PC. The mod reads the fight and changes nothing the game sends.
- If another mod uses `xinput1_3.dll`, remove that mod first. The app tells you.
- The trail and sounds sit in one mod folder, `Content\Paks\Mods\PERFECT_JFSR_P`, so a mod manager shows the mod as one entry. If its paks are missing, the mod plays no trail and no custom sound, so it never plays a wrong one.
- After a Tekken 8 update, the mod checks the game data in the first match and turns on by itself if it looks right. If it does not, it stays off until a new release supports the update.
- You use this mod at your own risk.
