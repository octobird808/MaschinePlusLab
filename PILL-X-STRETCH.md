# PILL-X-STRETCH 0.4.0 Beta · OctobirdFX

**An independent Maschine+ port of [PaulXStretch](https://sonosaurus.com/paulxstretch/).** Nasca Octavian Paul created PaulStretch, Xenakios developed PaulXStretch, and Jesse Chappell of Sonosaurus continued its development. Thank you to all three for making this instrument for sound design possible.

Capture a stereo phrase, select a region and turn a few seconds into a long evolving texture. Freeze a moment or layer eight pitch ratios. The port brings the PaulXStretch DSP to a custom Linux VST3 with a Maschine+ control surface.

![SPAN panel preview with example waveform and playhead](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v0.4.0-beta/waveform.png)

*Rendered preview with example values.*

[Download the beta ZIP](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v0.4.0-beta/PILL-X-STRETCH-0.4.0-beta-MaschinePlus.zip)

SHA-256 `38e959e2f558a74d8ea5be882aa3594968321e20787b07275801d69070e6cfde`

## Install the effect

Test setup: standalone Maschine+, NativeOS 2.4.0, Maschine 3.7.3, x86-64, Custom VSTs enabled. This is a community beta. Test on a backed-up card and a separate project. Keep a resampled copy of important takes.

1. Save your work, back up the card and close the plug-in. With the card mounted on your computer, copy only the **PILL-X-STRETCH.vst3** folder from **Native Instruments/VST** to the matching folder on your SD card. Move an older copy to a backup outside the scan folder first. Preserve unrelated files.
2. Safely eject the card. On Maschine+, enable Custom VSTs and rescan. Look for **OctobirdFX → PILL-X-STRETCH** among the effects. Insert it after a sound source. Start with low monitoring volume.
3. Without the optional panel, use the standard parameter pages. Page 10 holds Capture, Play, Restart, Freeze and Monitor. Toggle Capture on, play a short phrase and toggle it off. Play is on by default.

## Optional SPAN panel

The illustrated interface requires a compatible [CreativeCave](https://photogeen.github.io/creativecave-plugins/) panel setup for Maschine 3.7.3. The ZIP includes our panel additions and artwork. You supply the existing PanelPage files. The generator runs offline with Python 3.9+ on your computer. It writes to a new folder and leaves its input unchanged.

1. Start with a working CreativeCave panel for 3.7.3, such as the DEXED setup. Back up your entire current Custom/3.7.3 folder. Use a local copy as input.
2. From the extracted package folder run the command below. Replace the first path with the folder containing Scripts and stylesheets. The output folder must not already exist.

```sh
python3 Panel/generate.py "/path/to/Maschine Resources/Custom/3.7.3" "./PILL-panel-output"
```

3. If the generator reports an incompatible layout, stop and use the standard pages. Otherwise inspect the output. Merge the generated files into the matching paths on the card. Preserve the rest of the folder. The two shared files are PanelPage.lua and PanelPage.txt. The new artwork folder is PillSpan04.
4. Save your work before reloading Custom Resources. Open PLUG-IN → PANEL. Use REC and STOP to capture, PLAY to pause or resume and RESTART to return to the start marker. MONITOR controls input monitoring during recording. PREV and NEXT move between nine pages. CPU shows Maschine audio-engine load. The waveform uses a process-local temporary peak buffer and may fall back to knobs for indistinguishable instances.

## Beta notes

- A new take replaces the previous take. Set Max Sec before recording. Stop capture before saving. The plug-in embeds stereo audio in the VST3 state, adding about 42 MB for 120 seconds at 44.1 kHz. Check recall on your own setup before relying on it. Older builds cannot read the new state.
- Start and End select the region. FFT changes settle for 125 ms. Large FFT sizes and demanding effects can still cause CPU spikes.
- Enable Mix On on page 4 before using the voice levels and ratios on pages 5–6. Enable Free EQ on page 7 for page 8. The desktop file browser, WAV recorder and freehand curve editor are outside this port.
- The development build passed an isolated VST3 save and restore test on Maschine+ and an initial user test. The downloadable build was rebuilt without debug symbols. The optional generator was tested offline against a compatible 3.7.3 layout. Compatibility with every custom setup is unverified.
- To roll back, close the effect, move its bundle outside VST and restore your backed-up bundle and custom resources. Preserve later changes to other panels. Rescan and reload after saving your work.

## Source and credits

The port uses [PaulXStretch 1.6.0 at b6175e9](https://github.com/essej/paulxstretch/tree/b6175e904a445809b45b3a5ee8e18501055cd2ef). See NOTICES.md and Licenses in the ZIP. Source includes the adapter, DSP, PFFFT and Steinberg interfaces. With Zig 0.13.0, Bash and Python 3 on PATH, run `bash Source/build.sh`. Output is in Source/build. Panel/release.swift renders the artwork with Swift and AppKit on macOS. Run `swift Panel/release.swift ./art` to regenerate the graphics. No NI or CreativeCave base resources are bundled.

Independent project. Please report the version, sample rate, steps to reproduce and what you heard at [MaschinePlusLab](https://github.com/octobird808/MaschinePlusLab/issues). Leave out private files and recordings.
