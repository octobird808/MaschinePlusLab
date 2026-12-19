# MidiPatch on standalone Maschine+

**VST3 0.5.1 · Controller panel 0.5.3** · NativeOS-MAS 2.4.0, Maschine 3.7.3 (R0), Linux x86_64. This page documents a prototype. The repository does not distribute the plug-in, helper, controller overlay or an installer.

## Which route fits the session?

| Signal path | Result on the test unit |
|---|---|
| External sequencer → DIN input → MidiPatch → DIN output → external synth | The player could record drums in another group without capturing the external sequence or losing focus. Parallel native sound routes were disabled. |
| External sequencer → MidiPatch → USB In → internal sound | The sound played. The player still observed recording and focus changes with REC. This path shares the native USB input. |
| External sequencer → MidiPatch → Internal 1 → internal sound | Live routing worked independently of USB. The four ports were selectable. Repeat the controlled REC test on these dedicated inputs before claiming selective recording. |

The external route works while Maschine's transport is stopped. Switch Route off before changing connections. A second native input path can still trigger a sound or be recorded. Check All, Focus and MIDI Thru as well as explicit channel assignments.

## Controls and example

With MidiPatch already installed, the eight controls in order are Source, In Ch, Pitch, Filter, Target, Out Ch, Velocity and Route. The panel follows the CreativeCave controller approach. The player could switch instances with SELECT while the panel stayed open.

For a separate test project, start with Route off. Set the source to DIN.1, input channel 1, pitch +0, filter Notes, target Internal 1, output channel 1 and velocity As played. On the destination sound select CHANNEL → INPUT → MIDI → Internal 1 and channel 1. Check for parallel paths before enabling Route. The destination is selected by the receiving sound's input. Multiple sounds can listen to it.

- **USB.1** sends to the physical USB output. **USB In** is the shared input called Internal in 0.2.
- **Internal 1–4** provide four independent 16-channel sources shared across instances. Use distinct port/channel pairs when note lifetimes must remain independent.
- **Route** starts off after a normal state restore. Check old Target automation after changing versions or connected devices. A normalized value can select a different item when a list changes.

## Lua and dynamic port selection

In **PLUG-IN → PANEL**, turn encoder 1 for Source and encoder 5 for Target. The graphical panel steps through enabled ports. The native VST3 parameter list and MCP `get_parameters` retain the underlying slots. A port appearing in those lists does not establish that it is enabled.

| Panel selection | Switch under SETTINGS → MIDI |
|---|---|
| Source | Corresponding input |
| Physical target, including DIN.1 and USB.1 | Corresponding output |
| USB In target | USB MAS+ input |
| Internal 1–4 target | Corresponding Internal input |

**Stop the sequencer and switch Route off before changing ports.** None clears the selection. Off indicates a retained assignment whose port is disabled. MidiPatch blocks that path and keeps the assignment. Re-enabling the port can resume transmission if Route is on. Closing a route can send pending note-offs and controller resets. A valid source can still light MIDI IN while the target is disabled.

### 0.5.0 · Reading the global switches

The controller resources `SettingsTabMidi.lua` and `NSAHelper.lua` on Maschine 3.7.3 provided the reference for these calls. The following read-only example uses the zero-based NSA index directly. The helper uses one-based positions.

```lua
local nsa = App:getNSA()
for _, input in ipairs({true, false}) do
    for i = 0, nsa:getMidiDevicesCount(input) - 1 do
        local name = nsa:getMidiDeviceString(i, input)
        local enabled = nsa:getMidiDeviceState(i, input)
        print(input and "input" or "output", i, name, enabled)
    end
end
```

The prototype polls every 12 ticks of `MaschineControllerMH1071:onControllerTimer` (about 240 ms on the test unit). Lua matches the VST3 port catalog by direction and full name, removing the native trailing ` (Output)` label for outputs. Missing or ambiguous matches stay blocked. When the result changes, Lua updates a 272-byte block in a per-process memory-mapped file for the ALSA worker. Neither component changes Maschine's switches. The route runs locally without MCP or a network connection.

**Device check.** Disabling only USB MAS+ input removed the USB source and USB In target from the panel while USB.1 remained available as an output. Disabling the output removed USB.1 too. Re-enabling the switches worked without a reload. For an independent check, compare `name` and `enabled` in both `midi_inputs` and `midi_outputs` from MCP `get_system_settings`. The tested `set_system_settings` schema exposed no individual port switches.

**Scope.** The catalog is built when the module loads. It supports up to 128 external ports per direction by design. We did not test that limit. After a hardware change, unload all instances and reload the module if the catalog is stale. Check automation before enabling Route. Saved external assignments use full ALSA client and port names because numeric addresses can change.

### 0.5.1 · Shorter mio4 labels

We checked 16 names per direction with a Linux VST host and MCP. For names beginning with `mio4 `, the display drops that prefix and the number appended by MidiPatch. Digits belonging to the original name survive, including GR-1, EC4 and USB 2. Native settings and saved identities keep their original names.

### Panel 0.5.3 · Keeping the pointer and label together

An early direct parameter write coincided with an application crash. The cause remains unconfirmed. The revised panel uses `NI.DATA.ParameterAccess.addParameterWheelDelta`. Panel 0.5.2 briefly held the last label during a transition, but Off could still appear. Encoder traces showed that turns smaller than a displayed step could move the native value. The measured fine increment was 0.005 on this unit.

Panel 0.5.3 tracks a cursor in the enabled list, accumulates movement and resets the accumulated delta on reversal. The timer checks the actual parameter value and continues toward the intended slot between turns. The panel updates the confirmed name and pointer together, using the enabled position for the 64-frame dial. Only the first position represents None. This change required no further VST3 update.

**Hardware check with Route off.** On the mio4, three disabled slots separated EC4 and Octopad. The player confirmed clean travel in both directions on Source and Target with no intermediate Off or None. Source stopped at MiniMidi, the last enabled input in this setup. This exercise checked selection and display only. Recording and focus on the four dedicated inputs remain open questions.

## Earlier routing and LED tests

### 0.1.1 · External routing

The initial VST3 event-output experiment did not establish a working path to another pad. MidiPatch instead uses the Linux ALSA sequencer on a worker thread. The DIN input and output shared one ALSA address. The prototype accepted this pair only with two explicit, different channels. It rejected All, Same and equal channels for that pair. This guard cannot detect a loop through other devices.

In a notes-only DIN 1 → DIN 2 test, the sender counted 60 note-ons, 60 note-offs and zero send errors. The player confirmed audible playback. The later no-focus-change observation was a separate hands-on test.

### 0.2 · First internal route

A single note sent to Maschine's own USB input endpoint on channel 16 raised the JN-106 linear meter from about 0.0013 to 0.106. A subsequent VST3 test and a live DIN test confirmed the route. ALSA addresses varied across sessions. The implementation checked the client and port identity.

### 0.3 · Four shared inputs without a restart

Early probes checked only ALSA connections and the sound source menu. That missed globally disabled inputs. After a controlled application restart all four appeared in global settings. Enabling each added it to the sound menu. A later test showed the separate process could also expose them while Maschine was running.

On this unit, ports opened inside Maschine's own process appeared in ALSA but were absent from global MIDI settings. A small helper running separately opened the four clients and passed their descriptors over a local socket to the plug-in. Two instances on pads 15 and 16 shared exactly four sources. No kernel module installation or persistent service was needed. The helper exits on module unload. The player also confirmed that loading the plug-in after a reboot recreated the ports.

| Read-only check | What it establishes |
|---|---|
| ALSA client and subscription listing | The ports exist and which endpoints are connected. |
| MCP `get_system_settings` → `midi_inputs` | Which sources Maschine lists globally and whether each is enabled. |
| MCP `get_sound_routing` with `include_options=true` | Which sources are selectable for this sound and which is assigned. |
| MCP `get_parameters` and the sound output meter | Which route is configured and whether the target produces a signal during a controlled test. |

Check these separately before considering a restart. If a port exists globally but is disabled, look under SETTINGS → MIDI → Input. A missing entry in the sound menu alone cannot establish that the driver is missing.

### 0.4.1 · Diagnosing dark LEDs on a working route

MIDI IN flashes mint for incoming channel messages matching In Ch, before message filtering and even with Route off. MIDI OUT flashes orange when ALSA accepts a forwarded event. It cannot confirm delivery or audio. Clock, Active Sensing and SysEx do not light the indicators. The labels stay dim. Identically configured instances share the visible activity indication.

The isolated test in 0.4.0 passed with exact parameter values. Hardware encoder positions exposed a mismatch. For DIN.1, the host reported 0.281 across two steps. The plug-in selected index 1 and represented it as 0.5. Comparing those normalized values left both LEDs dark. Version 0.4.1 compares the discrete index `floor(value * steps + 0.5)` using the current source and target list sizes. A real DIN sequencer and hardware display captures confirmed both lights with the original encoder positions.

| Test input | MIDI IN | MIDI OUT |
|---|---|---|
| Wrong channel or clock | Dark | Dark |
| Matching note with Route off | Flash | Dark |
| Matching CC with Notes filter | Flash | Dark |
| Matching note successfully forwarded | Flash | Flash |

The worker shares transient activity flags and control settings in RAM. The panel polls about every 40 ms and each pulse lasts about 105 ms. The plug-in and panel reader must agree on the status format.

[Recording and focus measurements](MIDI.md) · [Project overview](README.md)
