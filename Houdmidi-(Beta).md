Welcome to the Houmidi wiki!

Thank you a lot for helping to test this toolkit!
Let me know if you run into any Errors, have suggestions or wishes.

## Installation

**1. Install the tool files**

Drag and drop the contents of the `tools` and `otls` folder into your Houdini profile directory:

- `otls/` → `Documents\houdiniXX.X\otls`
- `tools/` → `Documents\houdiniXX.X\tools`

**2. Install Python dependencies**

HouMIDI requires the `mido` Python library which will be handled through an install script found in the Houmidi Shelf

1. Open Houdini
2. Add the "HouMidi" shelf
3. Click the "Install HouMidi Packages" button
4. Wait for the installation to complete
5. **Restart Houdini**

<img width="278" height="122" alt="2026-01-28 17_15_29-NVIDIA GeForce Overlay DT" src="https://github.com/user-attachments/assets/2dd7e05a-9a03-4605-acb8-e21f4a6bcadb" />


### If automatic installation fails:

Open Houdini's Python Shell and run:

```bash
hython -m pip install mido python-rtmidi
```

**If pip is not available**, watch [this setup video](https://www.youtube.com/watch?v=cIEN50WuPoc) and try again.

## Loopback Device Setup

HouMIDI nodes send MIDI data to external applications (DAWs, synths, etc). You need a **virtual MIDI port** for this communication.

**Recommended options:**

- **Windows**: [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) (free, reliable)
- **Linux/Windows**: [Hairless MIDI](https://projectgus.github.io/hairless-midiserial/)
- **mac** [already has drivers for this built in](https://support.apple.com/en-gb/guide/audio-midi-setup/ams1013/mac)
- **Ableton users**: [Built-in virtual ports](https://help.ableton.com/hc/en-us/articles/209774225-Setting-up-a-virtual-MIDI-bus) (already included)

Create at least one virtual MIDI port before using HouMIDI nodes.


## Getting Started

HouMIDI uses Houdini's point attributes to represent MIDI data. Each point can store note information, allowing SOPs tools to generate and process MIDI just like geometry. 

#### Main attributes
* i@note - MIDI note number (0-127, Middle C = 60) [reference](https://audiodev.blog/midi-note-chart/)
* i@trigger - Note-on when > 0
* f@velocity - Note intensity (0.0-1.0)
* i@noteLength - Duration in frames (when not in hold mode)
* i@id - Unique identifier for tracking notes across frames


### Example File
Open `HouMIDI_examples.hip` to explore:
- **Node reference** - All nodes with annotated parameters
- **Helper functions** - Utility tools for common MIDI tasks  
- **Example setups** - Working demonstrations

### Video Tutorial
Watch the walkthrough (Warning I'm not good at making videos quite yet):
[[Video embed/link]](https://youtu.be/sCmZi2EhPZU)

Covers:
- Basic MIDI output setup
- Connecting to your DAW
- Common workflows


**Node documentation**: All HDA nodes include built-in help pages (press `Alt+1` or click the `?` icon) with parameter descriptions and usage examples. (_these are generated partly by Ai while I've scanned it and made corrections, I might have missed some things_)

![GIF 28 01 2026 17-38-57](https://github.com/user-attachments/assets/9030835c-e013-475d-b23e-ac27af2ed5ea)

### Core Nodes
#### MIDI Out
Real-time MIDI output with MPE support. Send note, CC, and pitch bend data to external devices or DAWs via virtual MIDI ports.
#### MIDI File Import
Load standard MIDI files (.mid) into Houdini as point clouds. Each note becomes a point with timing, pitch, velocity, and channel attributes.
#### MIDI File Export
Write MIDI files from point data. Convert procedural animation, particle systems, or any point-based data into playable MIDI sequences.
#### MIDI Live Input
Capture real-time MIDI input from controllers or other software. Records notes and CC data with precise timing information.

### Troubleshooting

**No MIDI ports available**
	Problem: MIDI Out node shows no available ports.
	Solution: Install a virtual MIDI loopback device (see Installation section) Create at least one virtual port Restart Houdini after creating ports

**Wrong port selected**
	Problem: No sound/data in DAW, but port appears in list.
	Solution: Verify your DAW is listening to the same virtual port
	Check port direction (HouMIDI outputs TO the port, DAW inputs FROM it)
	Some DAWs require you to enable the port in preferences

**MIDI device blocked / in use**
	Problem: "Device already in use" error or port unavailable.
	Solution: Close other applications using the MIDI port
	On Windows: Check if another Houdini session is running
	Restart the virtual MIDI driver (loopMIDI, etc.)
	Restart Houdini

Sites like https://hardwaretester.com/midi can be handy to read out exact midi values
	


## Still having issues?

Write me a message on discord: vanity_ibex

Or an Email at: [mail@vanity-ibex.xyz](mailto:mail@vanity-ibex.xyz)