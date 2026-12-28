# Maschine+ Lab

Independent field notes for musicians and AI assistants working with Native Instruments Maschine+ in standalone mode. [Deutsch](DE.md)

## MidiPatch 1.1.0 · OctobirdFX

Keep an external sequencer playing a synth while you record drums in another Group. With native Maschine+ routing, incoming notes can end up in the take or shift focus to another Sound. MidiPatch routes external MIDI independently of recording. **Rec Arm** hands the route back to Maschine+ when you want to record it. For internal pads, **Pause on Rec** temporarily silences the route during recording.

[**Download MidiPatch 1.1.0 for Maschine+ (ZIP)**](https://github.com/octobird808/MaschinePlusLab/releases/download/midipatch-v1.1.0/MidiPatch-1.1.0-MaschinePlus.zip) · [Installation and routing guide](MidiPatch-Guide.md)

![MidiPatch on Maschine+ showing the eight encoders and a Hydrasynth target on channel 9](MidiPatch-panel.png)

## LVX Control 1.0.0 · OctobirdFX

Control the Meris LVX from standalone Maschine+ as an instrument or a stereo effect. Follow preset changes on the pedal, edit the modulation sequencer and set up six expression lanes from the hardware panel.

[**Download LVX Control 1.0.0 (ZIP)**](https://github.com/octobird808/MaschinePlusLab/releases/download/lvx-control-v1.0.0/LVX-Control-1.0.0-MaschinePlus.zip) · [Installation](LVX-Control.md) · [LVX SysEx reference](LVX-SYSEX.md) · [Parameter tables](LVX-PARAMETERS.md) · [CSV](LVX-PARAMETERS.csv)

## PILL-X-STRETCH 1.0.0 · OctobirdFX

**OctobirdFX ported [PaulXStretch](https://sonosaurus.com/paulxstretch/) to standalone Maschine+.** Nasca Octavian Paul created PaulStretch, Xenakios developed PaulXStretch and Jesse Chappell of [Sonosaurus](https://github.com/essej/paulxstretch) continued its development.

Record a stereo phrase, select a region in the waveform and stretch a few seconds into a slowly evolving texture. Stop recording before saving to keep the take with your project.

[**Download 1.0.0 for Maschine+ (ZIP)**](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v1.0.0/PILL-X-STRETCH-1.0.0-MaschinePlus.zip) · [Installation and beta upgrade](PILL-X-STRETCH.md)

Find **Default** under **User → Effects → PILL-X-STRETCH** using **Pitch → Granular** or **Spectral → Stretch**. The download includes SPLIT artwork, the eight-page SPAN panel generator and source code.

![SPLIT logo, waveform and Effects browser artwork](https://github.com/octobird808/MaschinePlusLab/releases/download/pill-x-stretch-v1.0.0/SPLIT.png)

*Rendered preview. The panel requires a compatible CreativeCave 3.7.3 setup. Custom browser artwork requires separate access to the internal user profile.*

## Lab milestones

**First milestone** — TAL-NoiseMaker appeared in **User → Instruments → NoiseMaker** with artwork and playable presets. The hardware displayed waveform names, modulation destinations and switch states. The most useful diagnostic was to check scanning, loading, preset recall and artwork separately.

[Earlier MidiPatch experiments](MIDIPATCH.md) document the DIN tests, virtual inputs and port selection. See the [1.1.0 guide](MidiPatch-Guide.md) for current behavior.

| What are you trying to do? | Start here |
|---|---|
| Diagnose a silent or missing Linux instrument | [NoiseMaker case study](NOISEMAKER.md) |
| Design eight-knob pages with section headings | [Our NKS mapping](mapping.json) |
| Compare discrete parameter names and choices | [Display lookup table](labels.json) |
| Investigate MIDI recording independently of monitoring | [MCP observations and test matrix](MIDI.md) |
| Diagnose missing MIDI ports or dark activity LEDs | [MidiPatch field notes](MIDIPATCH.md) |
| Give an AI assistant context | [Agent instructions](AGENTS.md) |

## Ask an assistant

Paste the repository URL followed by this prompt into an assistant with repository access.

> Read README.md and AGENTS.md, then open the linked files for my task. Identify which findings match my hardware and software versions. Separate measured results from hypotheses. Give me the smallest read-only diagnostic first. Tell me what observation would change your conclusion. Do not modify my device or project.

## Test environment

One Maschine+ running NativeOS-MAS 2.4.0, Maschine 3.7.3 (R0), Linux x86_64, Advanced Features enabled. NoiseMaker tests used TAL-NoiseMaker 5.0.6 Linux VST3. Results apply to that combination. A desktop installation or another build may behave differently.

MidiPatch, LVX Control and PILL-X-STRETCH are available under Releases. Obtain third-party instruments and presets from their publishers. Keep an untouched copy of every original. This project is independent of Native Instruments, TAL and Ocean Swift.

## Contributing observations

Include hardware, software versions, format, the smallest steps that reproduce the observation, expected and actual results, and how you restored the previous state. Remove credentials, hostnames, session IDs, serial numbers and personal paths before posting.
