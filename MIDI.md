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

## Proposed experiment — not yet performed

Only after approval, use a separate empty test project. Give A and B distinct timbres and the same explicit MIDI input and channel. Keep focus, monitoring and routing fixed. Establish that both play live and both record in a baseline take. If the baseline fails, investigate focus and routing before testing an arm control.

If a candidate control is found, play four identical notes and one CC in each fresh pattern. Leave Replace off. Count new note events with get_events before and after each take. Count CC separately.

| Candidate arm state | Expected A notes | Expected B notes | Required live sound |
|---|---:|---:|---|
| A only | 4 | 0 | A and B |
| B only | 0 | 4 | A and B |
| Both | 4 | 4 | A and B |
| Neither | 0 | 0 | A and B |

Repeat with the other sound focused. A muted instrument, deleted events or a changed MIDI input does not establish independent record arm. Document any difference between live monitoring and playback.

Further questions include whether MIDI plug-ins can target internal instruments in real time, and whether a shared modulation source can drive multiple groups with usable timing.
