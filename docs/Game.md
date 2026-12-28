# Game and spatial delivery

In Cues choose **Game · 5.1** and give the export a new folder name. Bloodsynth writes the current edit and checks the package before publishing. You can also start with a saved cue sheet and generate an editable spatial layout.

```sh
target/bloodsynth game layout "target/Under the Ice/Cues.json" > target/Motion.json
target/bloodsynth game export "target/Under the Ice/Cues.json" target/GameDemo target/Motion.json
target/bloodsynth game verify target/GameDemo
```

Omit the last argument to use the default layout. Linked WAVs must still be beside the sheet during export. All resulting assets play independently of the original sources. Keep the source sheet and any linked recordings for further synthesis edits.

## Draw movement in Space

Press **⌘1** for Cues, then **3** or click **3D**. Select a layer with ↑ or ↓. The listener faces C at the top. Drag A and B in the circular field to place the start and end. **Tab** switches ends, including when both are at the same location. Clicking elsewhere moves the selected end. The radius uses a logarithmic distance scale. The sliders set azimuth, distance and elevation for the selected end, plus the layer’s LFE send.

- **Hold** keeps a sound at the selected end. **Fly-by** moves it from behind the left side to the right. **Orbit** adds a full turn. **Reverse** swaps ends and **Reset** restores the default path for that sound.
- **Run path** or Space animates the movement silently. The visual preview lasts between one and eight seconds. Export follows the actual cue duration.
- **Z** undoes a change, including an entire drag. **S** saves a layout JSON. **O** opens a layout that uses the same cue IDs. **G** exports all layers and the layout together. **Esc** returns to Cues with motion intact.

Save the cue sheet and spatial layout separately to resume editing later. A game export includes a copy of the layout.

## Play it in Godot 4

1. Copy **Bloodsynth.tscn** and all **Emitter-*.wav** files together into one folder inside your project. The separate multichannel masters stay outside that folder.
2. Open the scene and inspect its **AnimationPlayer**. The **Cue** animation contains a position track and an audio track for each 3D emitter.
3. Instance the scene near your listener and trigger **Cue** when the event occurs. To test it on its own, add a current Camera3D at the origin and enable autoplay for **Cue**. The exported scene starts silent.

The [Godot animation tracks](https://docs.godotengine.org/en/stable/classes/class_animation.html) reference the audio assets by relative filename. Positive X is right, positive Y is up and forward is negative Z. Each [AudioStreamPlayer3D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html) uses a one-meter unit size. The export approximates curved motion with short Cartesian segments. The engine controls timing, listener position, rolloff and speaker panning. Use the rendered masters when precise sample alignment is essential.

## Edit motion

The layout accepts any subset of cue IDs. A missing entry uses the default for its sound. Most sounds use the cue pan across the front 60°. Swishes cross the listener, risers approach from behind and ambient beds sit at a side speaker. This partial layout makes a single overhead pass.

```json
{
  "schema": 1,
  "paths": [
    {
      "id": "wash",
      "start": { "azimuth": -120, "elevation": 12, "meters": 4 },
      "end": { "azimuth": 75, "elevation": 70, "meters": 1.2 },
      "lfe": 0.05
    }
  ]
}
```

Azimuth increases clockwise from front. The range is −1440° to +1440° so a source can orbit repeatedly. Elevation spans −90° to +90°, distance spans 0.1 to 1000 meters and LFE send is linear from zero to one. Positions interpolate across the original cue. Clipping the start of the cue advances its motion by the same amount. The spatial WAVs attenuate by inverse distance beyond one meter.

## Package contents

Every WAV uses 48 kHz. The exported event times use the same clock.

| Asset | Use |
| --- | --- |
| `Emitter-N.wav` | 16-bit mono, trimmed to the visible part of the cue. Synthesized gain is baked in. A phase-cancelling stereo source uses the stronger side if the mid falls at least 20 dB below it. |
| `Stereo.wav` | 16-bit stereo reference with the original pans. |
| `Surround.wav` | 24-bit 5.1 in [WAVEFORMATEXTENSIBLE](https://learn.microsoft.com/en-us/windows/win32/api/mmreg/ns-mmreg-waveformatextensible) with mask `0x60F`. FL, FR, FC, LFE, SL and SR. Equal-power panning at ±30°, 0° and ±110°. The LFE send uses two 100 Hz low-pass stages. |
| `AmbiX.wav` | 24-bit four-channel first-order [ACN/SN3D](https://plugins.iem.at/docs/compatibility/) in W, Y, Z, X order. Use an ambisonic decoder. The WAV has no assigned speaker mask. |
| `Contacts.mid` | [Standard MIDI File](https://midi.org/standard-midi-files) type 0, marker events only. Import the tempo of 120 BPM at 24000 PPQN to retain one sample per tick. DAWs may rescale ticks or skip marker-only tracks. |
| `Layout.json` | The complete motion plan in cue order. |
| `Manifest.json` | Event offsets, lengths, trajectories, gains, file sizes and BLAKE3 digests. |

To integrate another engine, schedule each mono clip at `offset / 48000` seconds after scene start. The signed absolute start and `contact` are in samples. A riser's contact marks its end. An event's `skipped` frames have already been removed from the file. Interpolate between event endpoints over the included frames. The two spatial prints share a trim factor. For comparable gain apply `spatial_trim / event.trim` to each emitter before distance attenuation. Trims only reduce levels when needed to give integer exports 1 dB sample-peak margin. Always check the sum at the listener.

## Verification

The synthetic **Under the Ice** export produced 15 emitter files and 21 checked assets. FFmpeg decoded all 18 WAVs. FFprobe identified the 5.1 side layout and 268800 frames per master. A local Godot 4.8 headless import loaded every emitter and the scene from a nested project directory. A temporary camera and autoplay enabled a six-second Godot Metal movie capture with a dummy audio device. Its 288000 stereo frames measured −7.4 dBFS peak. The first attempt at movie capture using the dummy video renderer crashed while reading a null texture. The Metal rerun succeeded.

These are offline checks. Calibrated speaker playback, headphone decoding, DAW marker import and other game engines still require testing. The game package uses rendered assets. It does not embed the live synthesis engine.
