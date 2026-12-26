# Meris LVX preset SysEx reference

[Parameter tables](LVX-PARAMETERS.md) · [Machine-readable CSV](LVX-PARAMETERS.csv) · [LVX Control installation](LVX-Control.md)

This independent reference describes how LVX Control 1.0.0 reads a Meris LVX preset and edits its modifiers. Meris granted the project maintainer permission to share the findings. The implementation uses field definitions from prEDITOR 4.0.29, offline comparisons and tests with a physical LVX. The pedal firmware revision was not recorded. Preserve unfamiliar fields when working with another firmware version.

**To find a parameter**, choose the active algorithm in the [tables](LVX-PARAMETERS.md), then add 9 to its payload offset. For example, Step 4 is payload byte 156, or byte 165 of the complete MIDI frame. Both indices start at zero. The tables have 368 rows covering 169 distinct field starts. Several algorithms reuse the same bytes.

## 1. Read a preset

Wire examples use hex. Table offsets, slots, parameter values and CC numbers use decimal. These examples assume a MIDI interface with both directions connected. The LVX Control implementation supports normal slots 1–99.

| Message | Complete frame | Length |
|---|---|---:|
| Request a stored slot | `F0 00 02 10 cc 02 00 25 ss F7` | 10 |
| Preset data | `F0 00 02 10 cc 02 00 26 ss [221 payload bytes] F7` | 231 |

- Bytes 1–3 are the Meris manufacturer ID. Byte 4 is the MIDI channel minus one. Keep bytes 5–6 at `02 00` for this LVX format.
- Byte 7 is the command. Byte 8 is the slot itself. Channel 15 and slot 99 give `F0 00 02 10 0E 02 00 25 63 F7`.
- Bytes 9–229 carry the payload. Byte 230 terminates the frame. All interior bytes must be below 128. No separate checksum byte was needed for the observed edits.
- Reassemble fragments from one source. Ignore interleaved MIDI real-time bytes during assembly. Validate channel, slot, length and framing before accepting a reply. Discard a pending edit immediately when the preset or port changes.
- Auto Sync listens for Program Change on the selected channel, then requests the reported slot. Verify how the sending device numbers programs. A manual read requests a stored slot without selecting it at the pedal. Its data can differ from an unsaved edit.

## 2. Payload layout

| Payload | Frame | Use |
|---|---|---|
| 0–7 | 9–16 | Dynamics |
| 8–15 | 17–24 | Pitch |
| 16–23 | 25–32 | Preamp |
| 24–31 | 33–40 | Filter |
| 32–39 | 41–48 | Modulation effect |
| 40–89 | 49–98 | Delay structure, timing and structure-specific controls |
| 90–92 | 99–101 | Delay type, modulation and damping |
| 93–97 | 102–106 | Preserve |
| 98–100 | 107–109 | Mix, dry trim, wet trim |
| 101–105 | 110–114 | Preserve |
| 106–111 | 115–120 | Looper location, level, feedback, FX1 selection, FX2 selection, quantize |
| 112–115 | 121–124 | Preserve |
| 116 | 125 | Sequencer mode |
| 117–122 | 126–131 | Expression sources A–F |
| 123–169 | 132–178 | Modifiers and step sequencer |
| 170–187 | 179–196 | Expression ranges and destinations |
| 188–192 | 197–201 | Preserve |
| 193–200 | 202–209 | Packed delay time in milliseconds |
| 201–204 | 210–213 | Preserve |
| 205–220 | 214–229 | Preset name, up to 16 bytes. Read printable ASCII up to the first zero |

Within the first five blocks the first byte selects the algorithm. Decode it before interpreting the remaining bytes. For example, changing Preamp Type changes the meaning and visibility of the controls following offset 16. Inactive bytes can still contain values. Preserve gaps such as 23, 30–31, 41 and 88–89.

Delay uses **Structure** at 40 and **Type** at 90. Half speed is 42, feedback 43, cross feedback 44, left division 85, MIDI clock 86 and right division 87. In Multi Filter, tap number n from 1 to 8 uses time at 44+n, filter at 52+n, level at 60+n, pan at 68+n and Q at 76+n. In Poly, offset 45 means Multiply. Never apply the tap layout to every structure.

## 3. Conversions

Let r be the raw byte, x = r / 127, and a and b the table endpoints. Apply any explicit endpoint label first. These are LVX Control display conventions derived from the editor. Rounding and unusual ranges should be checked against the target firmware.

| Encoding | Display rule |
|---|---|
| Linear | a + (b − a) × x |
| Mid | Use r / 128 in place of x, except 127 maps to 1 |
| MidSeq | As Mid, with 0 reserved for the low label and 1 at the numeric minimum |
| Square, Cube, Quartic | Use x², x³ or x⁴ in place of x |
| Invert | 1 / (a + (b − a) × x) seconds for envelope attack and decay |
| 12Root2 | floor(120 × x) × 0.2 − 12 |
| ExpRM | For r ≤ 64 use a × (r / 64)². Above 64 use a + (b − a) × ((r − 63) / 64)² |
| Step | Compute linear y, then t = floor(10y + 0.5) / 10. Add 0.05 to t if y − t exceeds 0.025 |
| Enum | Select zero-based index floor(r × N / 128) among N ordered labels |
| Target ID | Resolve the byte as an active parameter identifier as described below |

For enum index k the inclusive raw interval runs from ceil(128k / N) to ceil(128(k+1) / N) − 1. Preserve the existing raw byte when the selection has not changed. For a new selection, LVX Control uses the first byte of the interval on its virtual pages. Example with seven Expression sources, LFO A starts at 19. A related CC may have different boundaries or act as a momentary switch. Consult the [Meris LVX MIDI table](https://www.meris.us/wp-content/uploads/2022/05/LVX_FullManual_v1.2.1.pdf#page=29) before using a CC.

### Delay time

Reconstruct four bytes in little-endian order. Each pair consists of a single high bit followed by seven low bits. Interpret the result as an IEEE 754 binary32 value in milliseconds. One measured example, `00 45 01 6D 00 36 00 44`, yields `45 ED 36 44` and rounds to 732 ms. CC 15 has 20 ms steps in LVX Control. Retain the original eight bytes when changing another parameter.

## 4. Modifiers

| Module | Speed or Attack | Division or Decay | Shape | Min | Max | Assign |
|---|---:|---:|---:|---:|---:|---:|
| Hold | 123 | 124 | — | 125 | 126 | 127 |
| LFO A | 128 | 129 | 130 | 131 | 132 | 133 |
| LFO B | 134 | 135 | 136 | 137 | 138 | 139 |
| Sample & Hold | 140 | 141 | — | 142 | 143 | 144 |
| Envelope | 145 | 146 | 147 | 148 | 149 | 150 |

Hold and Envelope use Attack and Decay. Hold time is 0.01 + 1.99 × x² seconds. The Hold trigger is a separate live command, CC 118. LFO A, LFO B and Sample & Hold use Speed and Division. Preserve speed when a tempo division takes precedence. [Shapes and division labels](LVX-PARAMETERS.md#modifiers) are listed in raw selection order.

### Sequencer

Mode at 116 uses Once (0–42), Trigger (43–85) and Free (86–127). Speed at 151 is 0–10 Hz. Division at 152 has 17 choices. Step n occupies 152+n for n = 1…16. Assign is 169. The step scale has two distinct low states.

| Raw | Meaning in LVX Control |
|---:|---|
| 0 | SKIP |
| 1 | 0% |
| 48 | 37.5% |
| 49 | 38.3% |
| 64 | 50% |
| 127 | 100% |

### Expression

| Lane | Source | Min | Max | Assign |
|---|---:|---:|---:|---:|
| A | 117 | 170 | 171 | 172 |
| B | 118 | 173 | 174 | 175 |
| C | 119 | 176 | 177 | 178 |
| D | 120 | 179 | 180 | 181 |
| E | 121 | 182 | 183 | 184 |
| F | 122 | 185 | 186 | 187 |

Source selects Exp Pedal, LFO A, LFO B, S&H, Env, Hold or Seq. Assign selects what the source moves. The physical expression position travels separately on CC 4.

### Dynamic targets

The destination byte is a sparse ID. Zero means None. Time uses ID 41 although its value starts at 193. Feedback is 43, cross feedback 44 and Mix 98. For other destinations use the active algorithm's field offset, subject to eligibility. The [target list](LVX-TARGETS.csv) records the exact conditions used by LVX Control 1.0.0. Each selector index is zero-based. Blank selector fields indicate an unconditional entry. Treat these conditions as the editor's filtering policy. Preserve unknown IDs until the user explicitly picks a new target.

When implementing an encoder, build the ordered list of available IDs, move by list position and send the ID at that position. This gives each destination equal encoder travel even when two consecutive IDs are far apart.

## 5. Read-only example

This Python example accepts one complete binary SysEx frame on disk. It opens no MIDI devices.

```python
from pathlib import Path
import struct

def inspect(frame, channel, slot):
    if not (1 <= channel <= 16 and 1 <= slot <= 99):
        raise ValueError("Check channel and slot")
    header = bytes([0xF0, 0, 2, 0x10, channel - 1, 2, 0, 0x26, slot])
    if len(frame) != 231 or not frame.startswith(header) or frame[-1] != 0xF7:
        raise ValueError("Unexpected frame")
    if max(frame[1:-1]) > 127:
        raise ValueError("Reassemble MIDI data before parsing")
    p = frame[9:-1]
    if max(p[193:201:2]) > 1:
        raise ValueError("Invalid high bit")
    packed = bytes(128*p[i] + p[i+1] for i in range(193, 201, 2))
    ms, = struct.unpack("<f", packed)
    if not 0 <= ms <= 2540:
        raise ValueError("Time outside the tested editor range")
    name = p[205:221].split(bytes(1))[0].decode("ascii", "replace")
    return name, ms, list(p[153:169]), p[169]

print(inspect(Path("slot99.syx").read_bytes(), 15, 99))
```

## 6. Editing and evidence

**A data frame carries a complete preset.** Save wanted edits before experimenting. Use an expendable slot, record a baseline, and keep the pedal on that slot. Work from a fresh matching frame. Change only the selected payload bytes, preserve the rest and compare every byte before transmission. An old buffer can overwrite unrelated unsaved edits. LVX Control merges known live CC changes and waits about 500 ms after the last manual movement before sending a complete 0x26 frame. It sends no Save command and keeps SysEx editing outside host automation.

Check the physical display, then make an independent read after MIDI activity stops. A looped-back copy of the transmitted frame can look like a reply. The slot stayed unchanged in the tests below. Do not assume that behavior for other firmware, modes or commands.

| Source | Observation | Limit |
|---|---|---|
| prEDITOR 4.0.29 field definitions | Parameter names, active algorithms, ranges, selectors and conversion families | Editor-derived, no exhaustive pedal sweep |
| Offline replay, SysEx Lab 0.1 | 35 captured data frames, 34 isolated changes. All transitions reproduced byte for byte, including 33 step changes and one speed change | Original traffic direction unresolved |
| LVX Control 0.5.0, slot 99 | Step 4 changed from 48 to 49. Only frame byte 165 changed. Pedal showed 38.3%. Stored slot unchanged on reread | One step and one preset |
| 0.5.1–0.5.3 | Pedal confirmed Trigger, 5 Hz, quarter note and Mix. LFO A showed 3 Hz. Expression A source change from pedal to LFO A altered only offset 117 from 0 to 19 | Individual checks |
| 0.5.4, slot 99 | Hold Attack 27 displayed 100 ms. Assign 98 displayed Mix. A later quiet read matched all 231 original bytes | Intermediate read during movement differed |
| 1.0.0, Maschine+ 3.7.3 | Instrument and effect scanned, user confirmed the practical test | No claim of complete firmware coverage |

To extend the map, capture A → B → A with one changed control and separate the two MIDI directions. Record firmware, algorithm, slot, displayed value and raw delta. Repeat on another preset. Retain unclassified bytes and report repeatable differences without sharing anyone else's preset.
