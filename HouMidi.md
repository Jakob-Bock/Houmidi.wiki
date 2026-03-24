# HouMIDI

A MIDI toolkit for Houdini. Send, receive, record, import and export MIDI using Houdini's point-based geometry workflow — on Windows, macOS and Linux.

---

## Table of Contents

- [Installation](#installation)
- [Loopback Device Setup](#loopback-device-setup)
- [Core Concepts](#core-concepts)
- [Getting Started](#getting-started)
- [Node Reference](#node-reference)
  - [MIDI Out](#midi-out)
  - [MIDI File Export](#midi-file-export)
  - [MIDI File Import](#midi-file-import)
  - [MIDI Live Input](#midi-live-input)
  - [Quantizer](#quantizer)
- [Attribute Reference](#attribute-reference)
- [Troubleshooting](#troubleshooting)

---

## Installation

**1. Install the tool files**

Copy the contents of the `tools` and `otls` folders into your Houdini preferences directory:

| Source | Destination |
|---|---|
| `otls/` | `Documents/houdiniXX.X/otls/` |
| `tools/` | `Documents/houdiniXX.X/toolbar/` |

**2. Install Python dependencies**

HouMIDI requires `mido` and `python-rtmidi`. An install script is provided on the HouMIDI shelf:

1. Open Houdini
2. Add the **HouMIDI** shelf tab
3. Click **Install HouMIDI Packages**
4. Wait for the install to complete
5. **Restart Houdini**

**If automatic installation fails**, open Houdini's Python Shell and run:

```python
import subprocess, sys
subprocess.check_call([sys.executable, "-m", "pip", "install", "mido", "python-rtmidi"])
```

If pip is unavailable, watch [this setup video](https://www.youtube.com/watch?v=cIEN50WuPoc) first.

---

## Loopback Device Setup

HouMIDI sends and receives MIDI to/from external applications (DAWs, synths, other software). You need a virtual MIDI port for this communication.

| Platform | Recommended tool |
|---|---|
| Windows | [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) (free) |
| macOS | Built-in — use Audio MIDI Setup → IAC Driver |
| Linux | `jack-keyboard` or `a2jmidid` |
| Ableton | [Built-in virtual ports](https://help.ableton.com/hc/en-us/articles/209774225-Setting-up-a-virtual-MIDI-bus) |

Create at least one virtual MIDI port before using HouMIDI nodes. You can verify MIDI messages are flowing correctly at [hardwaretester.com/midi](https://hardwaretester.com/midi).

---

## Core Concepts

HouMIDI represents MIDI data as **Houdini point attributes**. Each point corresponds to one note event. This means any SOP — particles, procedural geometry, simulations — can drive MIDI output directly.

**The five core attributes that describe a note:**

| Attribute | Type | Description |
|---|---|---|
| `i@id` | int | Unique identifier — used to track notes across frames |
| `i@note` | int | MIDI note number (0–127, middle C = 60) |
| `i@trigger` | int | Note-on when > 0 |
| `f@velocity` | float | Note intensity (0.0–1.0) |
| `i@noteLength` | int | Duration in frames (non-hold mode) |

Reference: [MIDI note chart](https://audiodev.blog/midi-note-chart/)

---

## Getting Started

Open `HouMIDI_examples.hip` included in the download. It contains:

- **Node reference** — all nodes with annotated parameters
- **Example setups** — working demonstrations for common workflows
- **Helper utilities** — VEX snippets for scale quantization, velocity shaping, etc.

**Video walkthrough:** [youtu.be/sCmZi2EhPZU](https://youtu.be/sCmZi2EhPZU)

All HDA nodes include built-in help pages — press `Alt+1` or click the `?` icon on any node.

---

## Node Reference

---

### MIDI Out

Reads point attributes each frame and sends real-time MIDI messages to a virtual port.

**Highlights:**
- Full MPE support with dynamic per-note channel allocation
- Timeline scrubbing safety — detects frame jumps and sends all-notes-off automatically  
- Two note duration modes: frame-length or hold-until-trigger-drops
- Per-point or detail-level controllers
- Controller throttling — prevents MIDI floods from slowly changing values
- State stored in node `userData` — renderfarm and recook safe

#### Parameters

**Port Setup**

| Parameter | Description |
|---|---|
| MIDI Port | Dropdown — select your virtual MIDI output port |
| Panic | Sends note-offs and resets pitch bend on all 16 channels immediately |

**Playback Control**

| Parameter | Description |
|---|---|
| Playback Only | When on, suppresses MIDI output while scrubbing. Strongly recommended to prevent stuck notes |

**Note Behaviour**

| Parameter | Description |
|---|---|
| Hold Mode | OFF: notes use `i@noteLength` for duration. ON: notes sustain while `i@trigger > 0` |
| Deduplicate Notes | Prevents the same note+channel from triggering twice in one frame |
| Send events without notes | Allows controller messages to send even when no notes are active |

**Controller Mode**

| Mode | Behaviour |
|---|---|
| Global Detail (0) | One controller value per attribute, broadcast to all active notes |
| Per-Point (1) | Independent controller value per note, read from point arrays |

**MPE**

| Parameter | Description |
|---|---|
| Enable MPE | Dynamic per-note channel allocation — each note gets its own MIDI channel |
| MPE Zone | Lower zone (channels 1–15, manager 0) or upper zone (channels 15–1, manager 15) |
| MPE Channel Amount | Number of member channels (1–15). More = more polyphony |
| MPE Pitch Bend Range | Semitone range sent to device on port open. Typically 24 or 48 |

> **Note:** In MPE mode, `f@mod` drives CC74 (Timbre/Brightness) instead of CC1, per the MPE spec.

#### Input Attributes

**Always required (detail arrays — use a Detail Wrangle to set):**

| Attribute | Type | Description |
|---|---|---|
| `id_array` | `float[]` | Point IDs |
| `trigger_array` | `float[]` | Trigger values |
| `note_array` | `float[]` | Note numbers |
| `velocity_array` | `float[]` | Velocities (0.0–1.0) |
| `note_length_array` | `float[]` | Durations in frames |

**Optional note attributes:**

| Attribute | Type | Description |
|---|---|---|
| `i@channel` | int | Explicit MIDI channel override (0–15) |
| `i@id` | int | Stable unique ID — recommended when point count changes |

**Controllers (detail or per-point):**

| Attribute | Type | Description |
|---|---|---|
| `f@pitch` | float | Pitch bend (−1.0 to 1.0) |
| `f@mod` | float | Mod wheel / MPE timbre CC74 (0.0–1.0) |
| `f@aftertouch` | float | Polyphonic aftertouch — per-point mode only (0.0–1.0) |
| `f@pressure` | float | Channel pressure (0.0–1.0) |
| `f@expression` | float | Expression CC11 (0.0–1.0) |
| `f@pan` | float | Pan CC10 (0.0 = left, 0.5 = center, 1.0 = right) |
| `f@sustain` | float | Sustain pedal — detail only, >0.5 = on |
| `f@program` | float | Program change (0–127, only sent when >0 and changed) |
| `i@cc_number` | int | Custom CC number — per-point mode only |
| `f@cc_value` | float | Custom CC value (0.0–1.0) — per-point mode only |

**Controller throttling thresholds:**

| Controller | Tolerance |
|---|---|
| Pitch bend | ±50 (out of ±8192) |
| All others | ±2 (out of 0–127) |

Controllers are evaluated every other frame to reduce CPU load.

---

### MIDI File Export

Processes geometry over a frame range and writes a `.mid` file. Supports the same controller and MPE features as MIDI Out.

**Highlights:**
- Locked to 120 BPM / 960 ticks per beat — import at 120 BPM in your DAW
- Full MPE channel allocation in exported file
- Debug mode prints timing breakdown to console

#### Parameters

| Parameter | Description |
|---|---|
| MIDI File | Output path (`.mid` / `.midi`) |
| Frame Range | Start and end frame to evaluate |
| Export MIDI | Button — triggers the export |
| Hold Mode | Same as MIDI Out |
| Controller Mode | Detail or per-point (same as MIDI Out) |
| Enable MPE | MPE channel allocation in file |
| Debug Mode | Logs timing calculations and event counts to console |

#### Timing Reference

| FPS | Ticks/frame | 1 frame |
|---|---|---|
| 24 | 80 | 0.0417 s |
| 30 | 64 | 0.0333 s |

> **Important:** Import the exported file at **120 BPM** in your DAW. Adjust playback speed using DAW tempo, not re-export.

The note and controller attributes are identical to MIDI Out — see the [attribute tables above](#input-attributes).

---

### MIDI File Import

Loads a `.mid` file and converts it into Houdini geometry. Notes become points; controller data becomes detail-level float arrays indexed by frame.

**Highlights:**
- BPM remapping — import at a different tempo than the file (speed ratio logged to console)
- FPS-aware tick-to-frame conversion
- Imports all standard controllers plus arbitrary CC messages
- Forward-fill on all controller arrays (values held until next change)
- Empty array filtering — skip channels with no data
- 3D layout: X = start frame, Y = note number, Z = channel × 0.1

#### Parameters

| Parameter | Description |
|---|---|
| MIDI File | Path to `.mid` / `.midi` file |
| Target FPS | Frame rate for timing conversion. Defaults to scene FPS if 0 |
| Target BPM | Override the file's tempo. Set to 0 to use embedded BPM |
| Import Controllers | Enable import of standard controller data |
| Import CC Data | Import all CC messages found in the file (arbitrary CC numbers) |
| Exclude Empty Arrays | Skip detail attributes that contain only default values |

#### Output Point Attributes

| Attribute | Type | Description |
|---|---|---|
| `f@id` | float | Note index |
| `f@note` | float | MIDI note number (0–127) |
| `f@velocity` | float | Normalized velocity (0.0–1.0) |
| `f@channel` | float | MIDI channel (0–15) |
| `f@noteLength` | float | Duration in frames |
| `f@start_frame` | float | Note-on frame |
| `f@end_frame` | float | Note-off frame |

#### Output Detail Array Attributes

Standard controllers — naming pattern `type_chN` (N = channel 0–15):

| Attribute | Range | Default |
|---|---|---|
| `pitch_bend_chN` | −1.0 to 1.0 | 0.0 |
| `mod_wheel_chN` | 0.0–1.0 | 0.0 |
| `aftertouch_chN` | 0.0–1.0 | 0.0 |
| `channel_pressure_chN` | 0.0–1.0 | 0.0 |
| `expression_chN` | 0.0–1.0 | 1.0 |
| `pan_chN` | 0.0–1.0 | 0.5 |
| `sustain_chN` | 0.0 or 1.0 | 0.0 |
| `program_chN` | 0–127 | 0.0 |

Arbitrary CC messages — naming pattern `ccN_chM` (N = CC number, M = channel):

Example: `cc74_ch2` = CC#74 (MPE timbre) on channel 2. All values normalized to 0.0–1.0.

**Lookup in VEX:**
```c
float pb = detail(0, "pitch_bend_ch0", int(f@Frame));
```

---

### MIDI Live Input

Listens to a MIDI input port during playback and records incoming notes and controllers as geometry. Each note becomes a point. The recording persists in node `userData` across recooks and saves.

**Highlights:**
- Real-time capture with `mido.iter_pending()` — non-blocking, no dropped frames
- Persistent database stored as JSON in node userData — survives saves and recooks
- Override mode for loop-based punch-in recording
- Controller capture (pitch bend, mod wheel) sampled at note-on time
- Only one node per port — ports managed in `hou.session`

#### Parameters

| Parameter | Description |
|---|---|
| MIDI Input Port | Dropdown — select your MIDI input port |
| Reset Recording | Clears all recorded data |
| Override Mode | OFF = overdub (add to existing). ON = punch-in (replace notes at current frame) |
| Enable Controllers | Capture pitch bend and mod wheel at note-on time |
| Pitch Bend Attribute | Name of point attribute for pitch bend values |
| Mod Wheel Attribute | Name of point attribute for mod wheel values |

#### Output Point Attributes

| Attribute | Type | Description |
|---|---|---|
| `f@id` | float | Note index |
| `f@note` | float | MIDI note number |
| `f@velocity` | float | Normalized velocity (0.0–1.0) |
| `f@channel` | float | MIDI channel (0–15) |
| `f@start_frame` | float | Frame when note-on received |
| `f@end_frame` | float | Frame when note-off received (= current frame if still held) |
| `f@noteLength` | float | Duration in frames |
| `f@trigger` | float | 1.0 while held, 0.0 after release |

#### Output Detail Attributes

| Attribute | Description |
|---|---|
| `recorded_note_count` | Total notes in database |
| `active_note_count` | Notes currently held |
| `current_frame` | Current timeline frame |

#### Recording Workflow

**Basic:**
1. Select input port
2. Click Reset
3. Start playback
4. Play your controller
5. Stop when done

**Loop refinement (override mode):**
1. Record initial pass with override OFF
2. Enable override mode
3. Loop playback over section to refine
4. Notes outside the loop range are preserved

> **Warning:** Only one node can use a given input port at a time. "Port is busy" means another node or application is already connected.

---

### Quantizer

Snaps note timing and pitch to a musical grid. Supports standard note grids and diatonic scale quantization.

Built-in help page available — press `Alt+1` on the node.

---

## Attribute Reference

Quick reference for all standard HouMIDI attributes:

| Attribute | Type | Range | Used by |
|---|---|---|---|
| `i@id` | int | any | Out, Export, Recorder |
| `i@note` | int | 0–127 | Out, Export |
| `i@trigger` | int | 0 or >0 | Out, Export |
| `f@velocity` | float | 0.0–1.0 | Out, Export |
| `i@noteLength` | int | frames | Out, Export |
| `i@channel` | int | 0–15 | Out, Export |
| `f@pitch` | float | −1.0–1.0 | Out, Export |
| `f@mod` | float | 0.0–1.0 | Out, Export |
| `f@aftertouch` | float | 0.0–1.0 | Out, Export (per-point) |
| `f@pressure` | float | 0.0–1.0 | Out, Export |
| `f@expression` | float | 0.0–1.0 | Out, Export |
| `f@pan` | float | 0.0–1.0 | Out, Export |
| `f@sustain` | float | 0.0–1.0 | Out, Export (detail only) |
| `f@program` | float | 0–127 | Out, Export |
| `i@cc_number` | int | 0–127 | Out, Export (per-point) |
| `f@cc_value` | float | 0.0–1.0 | Out, Export (per-point) |

---

## Troubleshooting

**No MIDI ports available**  
Install a virtual MIDI loopback device (see [Loopback Device Setup](#loopback-device-setup)). Restart Houdini after creating ports.

**No sound/data in DAW**  
Verify your DAW is listening to the same virtual port. Check port direction — HouMIDI outputs TO the port, the DAW inputs FROM it. Some DAWs require enabling the port in preferences.

**"Device already in use" error**  
Close other applications using the port. On Windows, check for a second Houdini session. Restart the virtual MIDI driver, then restart Houdini.

**Stuck notes after stopping playback**  
Enable **Playback Only** mode. If notes are already stuck, click the **Panic** button on the MIDI Out node.

**Wrong timing after MIDI File Import**  
Set Target FPS to match your timeline FPS. If using MIDI File Export output, import into your DAW at exactly 120 BPM.

**Notes triggering multiple times per frame**  
Enable **Deduplicate Notes** on the MIDI Out or Export node.

**Controllers not updating smoothly**  
Controllers are throttled by design (evaluated every other frame, with change tolerance). Reduce the tolerance in code if you need finer resolution. For pitch bend, the threshold is ±50 out of ±8192.

---

## Support

Discord: `vanity_ibex`  
Email: [mail@vanity-ibex.xyz](mailto:mail@vanity-ibex.xyz)
