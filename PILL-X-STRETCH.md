# PILL-X-STRETCH 1.0.0 · OctobirdFX

**An independent Maschine+ port of [PaulXStretch](https://sonosaurus.com/paulxstretch/).** Nasca Octavian Paul created PaulStretch, Xenakios developed PaulXStretch and Jesse Chappell of [Sonosaurus](https://github.com/essej/paulxstretch) continued its development. OctobirdFX adapted the DSP and built the capture engine, VST3 integration and SPAN panel.

Record stereo audio directly on standalone Maschine+, choose a region in the waveform and turn a short phrase into a slowly evolving texture. Freeze a moment, layer eight pitch ratios or shape the spectrum with the eight-point EQ.

![SPLIT panel and Effects artwork](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v1.0.0/SPLIT.png)

*Rendered example with illustrative values and a browser artwork layout.* [Deutsche Installation](PILL-X-STRETCH-DE.md)

[Download the 1.0.0 release ZIP](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v1.0.0/PILL-X-STRETCH-1.0.0-MaschinePlus.zip)

SHA-256 `9e24c665bb10924d30e5d94239e4f24acb52bec665634df46640161b58627bc7`

## 1. Install the effect and Default preset

The target is Maschine+ running NativeOS 2.4.0 and Maschine 3.7.3 with Custom VSTs enabled. Use the named MaschinePlus ZIP from Releases. Back up the SD card and any projects before upgrading. Keep a separate copy of important takes.

1. Save your work, shut down safely and mount the SD card on your computer. Merge the two items below into the matching locations on the card. Preserve other files. Move an old bundle outside the VST scan folder before copying.
   - `Native Instruments/VST/PILL-X-STRETCH.vst3/` — copy the entire bundle.
   - `Native Instruments/User Content/PILL-X-STRETCH/Default.nksfx` — the single preset, with an empty audio buffer.
2. Install the optional panel below now if desired. When upgrading an existing SPAN panel, update the panel and plug-in together. The old nine-page layout does not match 1.0.
3. Safely eject the card, start Maschine+ and rescan **Custom VSTs** under Settings → Advanced. Check that OctobirdFX appears with PILL-X-STRETCH. Rescan **User Content** in the library and wait for indexing to finish.
4. Insert an effect after a sound source. Open **Browser → User → Effects → PILL-X-STRETCH → Default**. The vendor is **OctobirdFX**. Both **Pitch → Granular** and **Spectral → Stretch** lead to the same preset. Loading Default replaces the current take, so save first.

## 2. Effects browser artwork

The preset creates the User Effects entry. Its custom SPLIT graphics are a separate optional step requiring existing authorized file access to the device's internal user profile. The SD installation works without the artwork.

Copy the complete folder `Browser/image/octobirdfx/pill-x-stretch/` from the ZIP into the following location on the device, preserving the lowercase vendor and product folders.

```text
/home/ni-maschine/.config/Native Instruments/NI Resources/image/octobirdfx/pill-x-stretch/
```

Back up any existing product folder first. Place all six PNGs and `pill-x-stretch.meta` directly inside it, readable by ni-maschine. Preserve all unrelated folders. Reopen the product in the browser. If a generic icon remains, check the exact path and case, then save and restart when convenient. No database or factory registration edits are needed.

## 3. Optional eight-page SPAN panel

Use a working [CreativeCave](https://photogeen.github.io/creativecave-plugins/) setup for Maschine 3.7.3 such as DEXED. Back up the whole `Native Instruments/Maschine Resources/Custom/3.7.3` folder. On your computer, use Python 3.9+ from the extracted ZIP directory. Supply the actual path to a local copy of that 3.7.3 folder and a new output directory outside it.

```sh
python3 Panel/generate.py "/path/to/Custom/3.7.3" "./PILL-panel"
```

The generator accepts the compatible base layout or the unmodified public 0.4.0 panel. If it rejects a modified integration, preserve your changes and start from your clean pre-beta backup. Review the differences before merging. Copy the generated PanelPage.lua, PanelPage.txt and PillSpan05 folder into their matching SD locations, preserving the directory structure. The two PanelPage files are shared across products. Keep unrelated customizations. Open PLUG-IN → PANEL after startup.

| Page | Controls |
| --- | --- |
| 01 | Source and Time, waveform, region, crossfade, stretch, FFT and freeze |
| 02 | Output, stereo meter, compression and binaural beats |
| 03 | Harmonics, tonal balance and spread |
| 04 | Pitch, frequency shift and filter |
| 05–06 | Eight mixer levels and ratios with paired readouts |
| 07–08 | EQ transform, randomization and curve |

Use the physical arrows beside the displays to change pages. BACK, REC, PLAY and MONITOR stay on the left. The right buttons follow the current page. Dimmed controls can still be adjusted. Without SPAN, use native parameter pages. Pages 9–11 hold the switches. Space 1–7 are inactive layout placeholders.

## First recording and upgrades

Set Max Sec before recording. Start at low volume. Press REC, play a phrase, then press STOP. PLAY toggles playback. MONITOR passes the input during capture. Stop capture before saving the project to embed the stereo take. A 120-second take adds about 42 MB at 44.1 kHz. A new recording replaces the previous take.

1.0 keeps the existing VST3 identity and state layout. Direct playback and its Rate control have been removed. Check saved automation and projects on copies. If multiple instances have identical settings, the waveform can fall back to knobs and the meter can be unavailable. Large FFT sizes can increase CPU load. Desktop file browsing and WAV export are outside this port.

To roll back, close the effect, restore your saved bundle and panel together, remove the new preset and restore the previous artwork folder if applicable. Rescan Custom VSTs and User Content.

## Verification and source

The development build, panel and browser entry were used on hardware. The 1.0.0 build without debug symbols passed three isolated NI scans and a VST3 host test on Maschine+ covering capture, stereo playback, state recall and unload. Its parameter order and empty state match the tested preset. The panel generator was checked offline against a compatible base and the public beta. Other custom layouts are unverified.

The ZIP includes the matching source, NOTICES.md and Licenses. It uses [PaulXStretch 1.6.0 at b6175e9](https://github.com/essej/paulxstretch/tree/b6175e904a445809b45b3a5ee8e18501055cd2ef). With Zig 0.13.0, Bash and Python 3 available, run `bash Source/build.sh`. Output is in Source/build. To regenerate artwork on macOS, run `swift Panel/release.swift ./art`. The CreativeCave base files are supplied by the user.

[Report an issue](https://github.com/octobird808/MaschinePlusLab/issues) with versions and steps to reproduce. Omit private recordings, device identifiers and credentials.
