# PERFECT JFSR

A blue spark mod for Hwoarang in Tekken 8. When Hwoarang lands a **perfect** Just Frame Sky Rocket, a blue spark trail plays on top of the game's own JF spark. If you want, he also gets the Tekken 7 shout and a layered, louder spark sound.

The trail comes in seven colors and three styles: Classic, Electric and Flare. The normal Just Frame Sky Rocket has its own color, so you see at once which one you hit. JF Flying Eagle and JF Lightning Halberd can look like either of the two.

Perfect means forward, exactly one frame of neutral, then down-forward + 4. The app is in English, Spanish and Korean.

https://github.com/user-attachments/assets/49c2410d-92e2-4adc-a2de-3051f46ae142

## Download

Get **`PERFECT_JFSR.exe`** from the [latest release](https://github.com/Frogsi/PERFECT_JFSR/releases/latest).

## Install

1. Close Tekken 8.
2. Run `PERFECT_JFSR.exe`. Windows shows a blue "Windows protected your PC" box: click **More info**, then **Run anyway**. See [Why Windows warns](#why-windows-warns).
3. Pick a language at the top right (English, Spanish or Korean), then check the settings:
   - **Trail:** one color for the perfect JFSR and one for the normal JFSR. A click on a color plays its video. **Mix JFSR trails** shows the normal color below the perfect trail.
   - **Style:** Classic is the trail alone. Electric adds blue crackling bursts, and Flare adds fiery ones. **Style on every JFSR** gives the normal JFSR a small version.
   - **Voice:** the game's shout or the Tekken 7 shout. It plays only on a perfect JFSR. The speaker on each button plays it first.
   - **Spark:** the game's JF spark sound, or a layered one (Clash, Burst, Break, Crackle, Shimmer) on top of it. The four buttons below pick the moves that play it.
   - **Perfect JF Skyrocket:** off gives every Just Frame Sky Rocket the trail, style and sound of a perfect one.
   - **JF Flying Eagle, JF Lightning Halberd:** on, they look like a perfect JFSR. Off, they look like a normal one.
4. Click **Install**. A green banner shows when it is done. The app does not have to stay open: close it and start Tekken 8.

Using a mod manager? Some, like Tekken Resource Hub Mod Manager, switch every new mod folder off. After installing, switch **PERFECT_JFSR_P** on there once. While it is off, the mod plays nothing in game, and the app shows an orange banner. The app also finds the mod when a manager keeps it in a folder of its own.

The app finds Tekken 8 in your Steam libraries. If it does not, click **Choose the game folder**.

The app updates itself when you open it, and then brings the installed mod up to date. After an update it shows once what is new. To change a setting later, open the app and flip the switch: it is saved at once and applies the next time Tekken 8 starts. To remove the mod, close Tekken 8, open the app and click **Uninstall**.

## How it works

The app installs three things into your Tekken 8 folder:

| File | Where | What |
|---|---|---|
| `xinput1_3.dll` | `Polaris\Binaries\Win64\` | the mod |
| `JFSRNative.ini` | next to the DLL | the settings from the app |
| `PERFECT_JFSR_P\` | `Polaris\Content\Paks\Mods\` | the trails and sparks in every color and style, the shout and the spark sounds |

Tekken 8 loads `xinput1_3.dll` from its own folder before the one in Windows. The mod's DLL passes every controller call on to the Windows DLL, so your controller works as before. It also starts the mod.

On start, the mod checks the game version. On a version it does not know, after a Tekken update, it watches the first seconds of the first match. If the fight data looks right, it turns on by itself; if not, it stays off until a new release. It finds the engine functions it needs by their byte patterns in the game's exe, and hooks one of them, `ProcessEvent`. That gives it one call per frame on the game's own thread.

Each frame it reads four values for both fighters:

- the current move number
- the frame within that move
- the battle frame counter
- the directions and buttons the game read on that frame

It keeps a short history of the inputs. When Hwoarang starts the Just Frame Sky Rocket (move 1834, first frame), the mod looks back through that history. Perfect means: df+4 came after exactly one frame of neutral, and forward came before the neutral. If the JF was perfect, the mod plays the trail on Hwoarang. If not, it shows the game's JF spark in the color you picked. With the Tekken 7 voice it also plays that shout and stops the normal one. With a layered spark sound picked, it plays that sound on the spark, on top of the game's own. This works for both sides, so an opponent's perfect JFSR shows on your screen too.

JF Flying Eagle (moves 1611 and 1817) and JF Lightning Halberd (move 1858) have no perfect version, so they need no input check. With their switch on, the mod plays the trail when the JF kick starts, on the right foot for Flying Eagle and the left foot for Lightning Halberd. With it off, they show the spark in the color of the normal JFSR. It checks that the first kick of the string ran to its end, so a hit or block reaction that shares the move number does not set it off. The voice stays on the JF Sky Rocket.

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
- It changes only the files listed in [How it works](#how-it-works), and **Uninstall** removes them.

## Good to know

- Nothing else to install. Windows 10 and 11 already have what the app needs.
- The effect plays only on your PC. The mod reads the fight and changes nothing the game sends.
- If another mod uses `xinput1_3.dll`, remove that mod first. The app tells you.
- The trail and sounds sit in one mod folder, `Content\Paks\Mods\PERFECT_JFSR_P`, so a mod manager shows the mod as one entry. If its paks are missing, the mod plays no trail and no custom sound, so it never plays a wrong one.
- After a Tekken 8 update, the mod checks the game data in the first match and turns on by itself if it looks right. If it does not, it stays off until a new release supports the update.
- You use this mod at your own risk.
