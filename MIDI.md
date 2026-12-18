# Can one sound stay audible while only another records?

**Open question.** In the 117 MCP tools examined on Maschine 3.7.3 (R0), we found no direct per-sound record arm independent of monitoring. This says what was exposed in this session. The internal engine may have other capabilities.

## Observed interface

The tested server accepted JSON-RPC 2.0 over Streamable HTTP at `http://<device>:3019/mcp`. A GET to the server root returned 404 while the MCP POST succeeded. The server negotiated protocol 2025-11-25 and returned an Mcp-Session-Id. Re-discover the local tool list for each version and keep session identifiers private.

| Tool | Evidence and limits |
|---|---|
| set_event_recording | Schema exposed engaged, count_in and replace. No sound address. Replace can overwrite events. |
| get_sound_routing / set_sound_routing | MIDI input fields included source, channel and thru. Input filtering changes routing. Independent recording control remains unproven. |
| get_events | Can compare notes and CC per sound in the focused group. |
| get_parameters | Can compare raw values with display strings and page assignments. |
| get_modulation | Describes pattern steps and ramps. Cross-group live sources remain an open question. |

## Measured recording and focus behavior

On Maschine 3.7.3, a continuous USB MIDI sequence on channel 1 drove OB-Xd on A1 pad 1. B1 pad 1 held a kick and started in focus. No pads were struck. Each take used a fresh A1 pattern or let Maschine create one. Count-in and Replace were off. We compared focus and note events using MCP.

| Condition | New A1 notes | Focus |
|---|---:|---|
| Stopped or PLAY alone | 0 | B1 |
| REC ready with transport stopped | 0 | B1 |
| PLAY + REC, no initial A1 pattern | 4 | B1 → A1 |
| PLAY + REC, empty A1 pattern | 4 | B1 → A1 |
| PLAY + REC, Thru off | 4 | B1 → A1 |
| Thru on, B1 reselected after two notes | 6 total | B1 → A1 → B1 → A1 |

B1 remained empty. An existing pattern and Thru off both failed to prevent the behavior. The observations do not establish which happened first inside the engine.

## Lua observations

On this build, App:getMaschineProcessing() returned userdata. Its visible metatable had no __index. None of 358 candidate field checks yielded a callable method on that object. The probe did not distinguish every missing field from a caught lookup error. The result leaves other bindings and internal engine capabilities open.

## Proposed independent arm experiment

Only after approval, use a separate empty test project. Give A and B distinct timbres and the same explicit MIDI input and channel. Keep focus, monitoring and routing fixed. Establish that both play live and both record in a baseline take. If the baseline fails, investigate focus and routing before testing an arm control.

If a candidate control is found, play four identical notes and one CC in each fresh pattern. Leave Replace off. Count new note events with get_events before and after each take. Count CC separately.

| Candidate arm state | Expected A notes | Expected B notes | Required live sound |
|---|---:|---:|---|
| A only | 4 | 0 | A and B |
| B only | 0 | 4 | A and B |
| Both | 4 | 4 | A and B |
| Neither | 0 | 0 | A and B |

Repeat with the other sound focused. A muted instrument, deleted events or a changed MIDI input does not establish independent record arm. Document any difference between live monitoring and playback.

[MidiPatch](MIDIPATCH.md) reached internal instruments in real time via ALSA. Repeat the matrix on the four dedicated inputs. Cross-group modulation timing remains an independent research question.
