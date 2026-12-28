# MidiPatch 1.1.0 · OctobirdFX

Keep an external sequencer playing a synth while you record drums in another Group. With native Maschine+ routing, incoming notes can end up in the take or shift focus to another Sound. MidiPatch routes external MIDI independently of recording. **Rec Arm** hands the route back to Maschine+ when you want to record it. For internal pads, **Pause on Rec** temporarily silences the route during recording.

[**Download MidiPatch 1.1.0 for Maschine+ (ZIP)**](https://github.com/octobird808/MaschinePlusLab/releases/download/midipatch-v1.1.0/MidiPatch-1.1.0-MaschinePlus.zip)

![MidiPatch on Maschine+ showing the eight encoders and a Hydrasynth target on channel 9](MidiPatch-panel.png)

## Install on standalone Maschine+

Tested on one Maschine+ running NativeOS-MAS 2.4.0 and Maschine 3.7.3 R0, Linux x86_64. Requires Custom VSTs and a compatible [CreativeCave](https://photogeen.github.io/creativecave-plugins/) panel setup. The ZIP includes the plug-in, port helper, default instrument and Sound, artwork and a panel generator. Bring your own CreativeCave files.

1. Back up the SD card, custom resources and projects. Power down Maschine+ and mount the card on a computer.
2. From the extracted folder, run the following command with Python 3.9 or later. Use a copy of your current custom folder without earlier MidiPatch changes. Pick a new output directory outside that folder.

   ```sh
   python3 Panel/generate.py "/path/to/Custom/3.7.3" "./MidiPatch-overlay"
   ```

3. Review the generated changes. Merge the output into `Native Instruments/Maschine Resources/Custom/3.7.3` on the card. Keep unrelated resources. If the generator reports an incompatible file, stop and check the base version. The controller handles recording, mute and port status even outside the panel.
4. Merge the included `Native Instruments/VST` and `Native Instruments/User Content` folders into their counterparts on the card. Keep the VST3 bundle intact, including MidiPatchPorts. Optional browser art goes under `NI Resources/image/octobirdfx/midipatch` in the device user profile, following the ZIP's Browser folder layout.
5. Eject the card, start Maschine+, enable Custom VSTs under Settings → Advanced and rescan plug-ins and User Content. Choose **User → Instruments → OctobirdFX → MidiPatch → Default** under **Midi**. The Sound preset is tagged **Midi → Tools**. If it cannot resolve the old MaschinePlusLab vendor reference, load the instrument preset on an empty Sound instead.

## Try a route

- **External synth.** Start in a test project. Enable the required ports in Settings → MIDI. Turn Route off before editing. Choose Source, input channel, Target and output channel. Disable parallel native routes for the same source to avoid duplicate notes and unintended recording. Switch Route on. The hosting pad takes the route name. Muting the pad suspends the plug-in route. Saved active routes can resume on project load.
- **Record only the pad.** Enable Pad Input and leave Rec Arm off. Set the hosting Sound's native MIDI input to None if the panel says Check In. Pad and pattern notes can play the target alongside the external sequence. The external stream stays out of the hosting Sound's take.
- **Record the external source.** Stop transport and press Rec Arm on an external route. Native indicates that Maschine+ now handles the Sound's MIDI input and output. Check MIDI Thru for monitoring. Stop transport and disarm to return to plug-in routing.
- **Play an internal Sound.** With Route off, press Internal, select Group and Pad, then press Assign and confirm the suggested port and channel. Use a free destination. MidiPatch shares four virtual inputs across instances, each with 16 channels. Enable Route and Pause on Rec before recording another Group. The internal part goes silent during REC. Without this option, native recording and focus behavior can still apply.

One route per instance. Mint indicates incoming MIDI before filtering. Orange confirms delivery to ALSA, not reception by the instrument. Assign and Rec Arm modify native Sound routing and write diagnostic text files in the SD card's Native Instruments folder. Avoid MIDI feedback loops.

## Verification and rollback

The external routing test kept the drum Group in focus and excluded the external sequence with parallel native paths disabled. Pause on Rec, pad assignment, mute, Rec Arm and Pad Input were tested on the development unit. The public overlay was generated and regression-tested locally. Fresh installation and the tagged Sound on a second device remain unverified.

To roll back, disarm native routes, restore backed-up custom resources and project routing, remove only the added MidiPatch files and rescan.
