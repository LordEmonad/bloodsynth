# Performing an offline score

Start with one synthetic latch. The command never opens an audio device. Replace the event list with your own notes or effects.

```sh
target/bloodsynth score instruments
target/bloodsynth score example > latch.json
target/bloodsynth score check latch.json
target/bloodsynth score bounce latch.json latch.wav
target/bloodsynth score stems latch.json latch-tracks
```

The 48 kHz stereo master and stems are 32-bit float. Leave headroom. The sample peak in the receipt can exceed 1.0, and this path applies no limiter or final fade. Use a longer tail if the reverb gets cut off or automate a fade. The exported dry stems include track balance, gain automation and master trim. Sum them in document order at unity and add **hall.wav** once to reconstruct **master.wav**. Muted tracks retain their slot as silence. File names use the track index. The last file written, **stems.json**, maps each name and instrument to its WAV. Existing files and directories are refused. Discard incomplete folders after errors.

## A minimal file

```json
{
  "schema": 1,
  "frames": 24000,
  "tail": 48000,
  "tracks": [{
    "name": "Latch",
    "instrument": "metal",
    "send": 0.33,
    "notes": [{"at": 2400, "frames": 12000, "midi": 63.5, "velocity": 0.64}],
    "automation": [{"at": 2400, "pan": -0.2}, {"at": 23999, "pan": 0.2, "gain": 0.3}]
  }]
}
```

All times except explicit seconds, milliseconds and drum steps count stereo sample frames from zero. The performance occupies `[0, frames)`. The optional `tail` lets existing voices and room decay. `score example` includes defaults for every field. Unknown fields fail decoding.

| Instrument | How to play it |
| --- | --- |
| bowed, brass, choir, bronze | Write a swell with fractional `crest` from 0.01 to 0.99. Use `slide_st` for pitch motion on supporting voices. Brass adds `interval` and track `grit`. |
| choir | Select track `vowel` and `to` from A, E, I, O, U. Set `part` to auto, soprano, alto, tenor or bass. |
| drum | Cinema membrane using note duration as decay. |
| kick, hat, open_hat, rim, clap | Use notes with neutral pitch at MIDI 57 or a drum grid. |
| bass, reese | Write held notes with optional `glide_ms`. Reese supports `dive_oct` up to 4. |
| glass | FM pluck, with duration scaling decay. |
| pluck, wood, metal, bell, membrane, glass_hit | Plucked string or resonant strike. Use `tight` and `bright` for damping and excitation. |
| pulse, triangle, noise, metallic_noise | Chip voice with duration, `slide_st` and `glide_ms`. |

Each note requires `at` and `frames` of at least 64 frames within the performance. MIDI pitch accepts 16–114 including fractional semitones. Velocity is above zero through 1. One-shots ring naturally past the written length. The rack applies instrument-specific pitch limits, voice stealing and macro ranges. Track macros `tight`, `bright`, `warm`, `grit`, `punch` are normalized. Each instrument uses its own subset. Each track is a separate rack instance.

For a single rim hit use `{"name":"Tap","instrument":"rim","grid":".x.."}`. A character is a sixteenth step. Dots rest, x strikes at 0.8 and digits 1–9 use the digit divided by nine. `first_step` and `repeats` place the grid. Groove applies only to grid triggers. Set `bpm` to 24–360, `swing` to 50–75 percent and `humanize_ms` to 0–8. Jitter repeats for the same seed and track order. Explicit notes can coexist with a grid.

## Balance and motion

Track `level_db` and global `gain_db` each default to −6 dB. `mute` always wins. If any track is solo, only solo tracks sound. `pan` attenuates the opposite stereo channel from −1 to 1. Set track `send` above zero to feed the shared hall. `hall_s` sets decay from 0.2 to 8 seconds and `hall_db` sets wet return level.

Automation points must increase strictly in time and may extend through the tail. At each frame, interpolate `gain` (linear multiplier 0–4), `pan` (offset −1 to 1) and `send` (post-fader multiplier 0–1). Omitted values at a point default to 1, 0 and 1 respectively. The lane starts at those values on frame zero unless explicitly set there. It holds its final point.

Input limits include a 1 MiB regular UTF-8 file, 24 uniquely named tracks, 120 seconds plus 12 seconds of tail, 2,048 cues, 1,024 automation points per track and 18 million summed note frames. The product of output frames and track count plus four working buffers must fit 32 million stereo frames. These are offline limits. Use the score checker before rendering.

## Working in the native Rack

Press **⌘2** on the instrument or in Shape to open **Rack**. **Sketch** starts with a single cinema drum, rendered into memory with playback stopped. Click an instrument or use ↑ and ↓. Adjust pitch by semitones with ← and →. Duration governs held notes and scales some decays. A pad or plucked string has its own natural release. Dragging a slider dims the previous waveform until release. The waveform shows the square root of each local stereo peak relative to this render. The dBFS readout reports its actual sample peak.

Click any of 16 sixteenth steps to cycle through strong, soft and rest. Soft uses 45% intensity. **One hit** restores the first step and **Clear** removes all cues. A multi-step sketch lasts at least a bar, extended through the last event and the selected release allowance. A single hit on step one skips the empty bar. **Loop** repeats that entire printed duration, including the tail.

**Open score** (O) validates a JSON file and switches to **Score**. This replaces the previously opened score. Save any edits first. The separate sketch remains available. Select a track by number or arrow keys. Level, pan and hall send affect its mix. Tight, bright and grit depend on the chosen instrument. Mute and solo affect both playback and export. Imported note timing and automation stay in the document. Reopen a saved sketch as a score for track adjustments. The step editor always controls the separate sketch.

**Space** starts or stops preview. **L** toggles Loop. A single hit on the first step starts from its attack when Loop is off. With Loop on, changing the instrument keeps the current position within the entire print. A short hit may have decayed by then. Listen through the next pass to hear its attack. Changing the length keeps the same fraction of the print. A short crossfade joins the two renders. Selecting a track in Score leaves playback alone.

**B** toggles the instrument bank. **Mix** or **⌘3** opens the mixer while Rack keeps playing. Click the button labelled **‹ Rack** or press **Esc** to return. See [Rack and Mix](Workspace-030.md) for the difference between selecting a source and listening to the master.

Edits while stopped stay silent. Clearing every step, leaving the desk session or switching focus away from the window ends the preview. Monitor gain limits the preview peak to 0.25. Float export preserves the full render. **S** saves the active JSON, **E** saves stereo WAV and **M** saves MIDI. Drag WAV or MIDI to a receiving app. Renders longer than 129 seconds allow export only. Larger scores render synchronously on release. Save JSON for later sessions.
