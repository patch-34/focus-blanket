# Focus Blanket

**English** · [Русский](README_RU.md)

When you know where a cut is, it’s hard to hear it for the first time. Focus Blanket hides the waveforms in REAPER while you listen. Choose a still background, slow rain, rolling waves or a few drifting fireflies.

| Rain | Sea | Fireflies | Static |
| :---: | :---: | :---: | :---: |
| ![Rain](assets/rain.png) | ![Sea](assets/sea.png) | ![Fireflies](assets/fireflies.png) | ![Focus Blanket](assets/ui.png) |
| [Download Lua](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/Focus_Blanket_Rain.lua) | [Download Lua](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/Focus_Blanket_Sea.lua) | [Download Lua](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/Focus_Blanket_Fireflies.lua) | [Download Lua](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/Focus_Blanket.lua) |

[Watch the 30-second demo in REAPER](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/assets/Focus_Blanket_REAPER.mp4) · 0:00 Rain · 0:10 Sea · 0:20 Fireflies

## How to listen

Run a script once to cover the arrange view. Run it again to return to the edit. Each version is a standalone action, so you can install just the one you like and assign it a shortcut.

**Rain, Sea and Fireflies (0.2.0)** move silent media items on a single temporary track. The motion is independent of the audio. Starting another animated action switches scenes. The scripts temporarily dim the arrange background and cursors, hide the grid and restore the previous settings when closed. If playback has advanced, the view follows your listening position at the previous zoom level.

**Static (1.0.0)** is the original script. It covers the project with one neutral item at least 30 seconds long. Turn it off before starting an animation, and vice versa.

> Close Focus Blanket before editing, saving or rendering. The temporary track is part of the project while the script is active.

## Installation

1. Download a Lua file above and place it in the `Scripts` folder under **Options → Show REAPER resource path in explorer/finder**.
2. Go to **Actions → Show action list → New action → Load ReaScript** and select the file.
3. Search for **Focus Blanket** in the action list. Select the version you installed and click **Run**.

The animated scripts are for REAPER 7 and were tested in REAPER 7.86 on Linux. They require no extensions.

### ReaPack · Static only

Import the [patch34 catalog](https://raw.githubusercontent.com/patch-34/patch34-reapack/main/index.xml) via **Extensions → ReaPack → Import repositories…** and install **Focus Blanket** in **Browse packages**. Use the individual downloads above for the three animated versions.

## License

[MIT](LICENSE) · [Aleksei Vorobev / patch34](https://github.com/patch-34)
