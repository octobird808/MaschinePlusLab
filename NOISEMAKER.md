# TAL-NoiseMaker on standalone Maschine+

[Overview](README.md) · [NI Lab guide](https://docs.native-instruments.com/online-guides/maschine-plus-manual/en/maschine-plus-lab) · [Ocean Swift NKS pack](https://oceanswift.net/product/tal-noise-maker-factory-presets-nks/)

## Diagnose one layer at a time

| Symptom | Observation on the test unit | Next check |
|---|---|---|
| Plug-in listed, no usable controls or sound | The scan passed but the journal reported “Create VST3 module failed”. | Check actual instantiation and the loaded module name before debugging MIDI. |
| Module loads with generic pages | Our custom pages were stored in the preset. | Compare direct plug-in loading with loading the mapped preset. |
| Sound available under Sounds only | A Maschine sound and an instrument preset were indexed separately. | Check file type and the embedded VST3 state. |
| Instrument tile has a plug icon | The product became visible before its artwork. | Check exact bank name, resource names and cache state independently. |
| Parameter shows a fraction | Renaming a knob changed its caption. The value string came from the plug-in. | Compare the raw value with the displayed string. |

### 1. Module loading

The SD scan location was `Native Instruments/VST/TAL-NoiseMaker.vst3`. The target was Linux x86_64 even though the development Mac was ARM64. On a development machine with ELF tools, inspect a local copy with `readelf -h` and `readelf -d` to check architecture and dependencies.

The original build referenced `libatomic.so.1`. A private-library experiment passed scanning but failed to instantiate. A separate copy without the unused dependency loaded successfully on this unit. This is a build-specific observation. Removing a required dependency can break a plug-in. Prefer a compatible vendor build. No system libraries were installed.

### 2. Instrument presets

We used a working .mxsnd sound as the source for each of five original patches. An early mapping-only file had no usable synth snapshot. The successful .nksf files combined four chunks in a RIFF/NIKS container.

| Chunk | What we checked |
|---|---|
| NISI | Unique UUID, name, vendor, deviceType `INST`, bankchain, types and characters |
| NICA | The original [ni8 mapping](mapping.json) including section headings |
| PLID | VST3 identifier and vendor matching the loaded instrument |
| PCHK | Complete VST3 state with the same class ID, a valid List offset and the expected TAL state |

For our files, the VST3 state began with `VST3`, little-endian version 1 and the 32-character class ID. We checked the declared state length, checked the List pointer at byte 40 relative to the start of the state, and compared the extracted payload byte for byte after repacking. This describes one observed layout. Do not infer universal NKS requirements from it.

The successful SD directory was `Native Instruments/User Content/NoiseMaker/`. Our bankchain was `["NoiseMaker", "Maschine+ Lab", "<sub-bank>"]`. For example, Pad Synth 01 used sub-bank Pad and type Synth Pad → Basic. The other templates were Mono Lead 01, Poly Lead 01, Noise FX01 and Pluck 01. We grouped the Ocean Swift files under the same first bank component while retaining their mappings. The local build contained 261 unique presets in total. The four-voice limit was a project preference.

**Recall check** — Load one instrument preset in a disposable project. Check its product, play a note, reopen the saved test copy and compare the sound and knob pages. A successful scan by itself cannot establish recall. The JSON files here are reference data and cannot be loaded as presets.

### 3. Artwork

The final setup included both `/ni/data/Maschine 3/PAResources/image/NoiseMaker/` and the Maschine user's `NI Resources/image/noisemaker/`. Resource names included `MST_artwork.png`, `MST_logo.png` and `MST_plugin.png`. The working display was observed after several changes and a restart. Which location was necessary remains unresolved. A controlled test would change one location at a time with the same bank name and refresh procedure. These internal paths are observations only. Avoid registry, database or system changes based on this result.

### 4. Value strings

A version-specific local adaptation of the VST3 display formatter limited decimals to three and returned labels for discrete choices. See [labels.json](labels.json) for the ordered strings. LFO 1 and 2 have different targets. Portamento includes Auto. Ring modulation amount stays numeric. The JSON alone cannot change a plug-in. Check actual transition thresholds before applying any lookup table to another build.

| Check | Result |
|---|---|
| Standalone formatter test using synthetic parameter titles | 113 expected strings returned at representative values |
| Reload in Maschine after a clean unload and rescan | No plug-in errors |
| Before/after comparison on one Ocean Swift preset | All 81 populated controls across 11 pages retained names, sections and numeric values |
| Host readback | LP 24dB, Pulse, Square, PW, Pan and Off appeared |
| Physical display screenshot | Delay Sync and both delay multipliers displayed Off |

The formatter test checks the table implementation. It does not independently verify every DSP transition or every preset. The 81-control test used a different layout from the original mapping included here.

## Recovery

Keep the previous working bundle outside the scan directory and back up presets separately. Save unsaved work to a new project copy. With explicit permission, unload the test instance, restore the previous bundle, rescan, and reopen the saved copy. Verify the module, sound and parameter pages. A plug-in update can replace local display changes.
