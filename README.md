# ULTIMA JFSR

A cosmetic mod for Tekken 8. Hwoarang's **perfect** Just Frame Sky Rocket gets a blue spark trail and its own shout. Perfect means forward, exactly one frame of neutral, then down-forward + 4.

https://github.com/user-attachments/assets/529bd1a1-2405-4ba9-8964-4fb8a87834c0

## Download

Get **`ULTIMA_JFSR.exe`** from the [latest release](https://github.com/Frogsi/ULTIMA_JFSR/releases/latest).

## Install

1. Close Tekken 8.
2. Run `ULTIMA_JFSR.exe`. Windows may warn about an unknown app: click **More info**, then **Run anyway**.
3. Check the settings:
   - **Perfect JFSR only:** off gives every Just Frame Sky Rocket the effect.
   - **Sound:** the custom shout. The play button lets you hear it first.
4. Click **Install**, then start Tekken 8.

The app finds Tekken 8 in your Steam libraries. If it does not, click **Choose the game folder**.

To change a setting later, open the app and flip the switch. To remove the mod, close Tekken 8, open the app and click **Uninstall**.

## How it works

The app installs four things into your Tekken 8 folder:

| File | Where | What |
|---|---|---|
| `xinput1_3.dll` | `Polaris\Binaries\Win64\` | the mod |
| `JFSRNative.ini` | next to the DLL | the settings from the app |
| `HwoJFSR_Boost_P\` | `Polaris\Content\Paks\Mods\` | the blue spark trail |
| `HwoJFSR_Voice_P\` | `Polaris\Content\Paks\Mods\` | the shout |

Tekken 8 loads `xinput1_3.dll` from its own folder before the one in Windows. The mod's DLL passes every controller call on to the Windows DLL, so your controller works as before. It also starts the mod.

On start, the mod checks the game version. On a version it does not know, it stays off. It finds the engine functions it needs by their byte patterns in the game's exe, and hooks one of them, `ProcessEvent`. That gives it one call per frame on the game's own thread.

Each frame it reads four values for both fighters:

- the current move number
- the frame within that move
- the battle frame counter
- the directions and buttons the game read on that frame

It keeps a short history of the inputs. When Hwoarang starts the Just Frame Sky Rocket (move 1834, first frame), the mod looks back through that history. Perfect means: df+4 came after exactly one frame of neutral, and forward came before the neutral. If the JF was perfect, the mod plays the trail on Hwoarang, plays the custom shout and stops the normal one. This works for both sides, so an opponent's perfect JFSR shows on your screen too.

The mod only reads the fight. It changes no move, input or frame data, and nothing the game sends online. It touches no game file. The effect and the sound play only on your PC.

## Built with

- **The mod:** C++17, built with MinGW-w64. [MinHook](https://github.com/TsudaKageyu/minhook) hooks `ProcessEvent`. The effect and sound play through the game's own Niagara and Wwise functions.
- **The effect and the shout:** a Niagara system made in Unreal Engine with the [Polaris](https://github.com/a5tronomy/Polaris) project, packed as mod paks.
- **The app:** [Tauri 2](https://tauri.app) with a Rust back end and a [React](https://react.dev) front end built with [Vite](https://vite.dev). The window runs in Microsoft Edge WebView2, which Windows 10 and 11 already have. The build packs the DLL and the paks into the exe. The font is [Questrial](https://fonts.google.com/specimen/Questrial).
- **Thanks:** the layout of the battle data was first pointed out by the data files of [T8VFX](https://github.com/johvtsu/T8VFX) by johvtsu. This mod uses none of its code.

## Good to know

- Nothing else to install. Windows 10 and 11 already have what the app needs.
- The effect plays only on your PC. The mod reads the fight and changes nothing the game sends.
- If another mod uses `xinput1_3.dll`, remove that mod first. The app tells you.
- A Tekken 8 update can turn the mod off until a new release supports it.
- You use this mod at your own risk.
