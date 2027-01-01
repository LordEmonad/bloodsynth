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

## Browse the Rack

Press **⌘2** and choose **Sketch**. The Rack has 1,708 slots across 89 families. **Base** holds the previous 113 sounds. **Models**, **Drums**, **Foley**, **Studio**, **SFX**, **Stage** and **Kits** add 1,595 Blood Sound choices. Use the page arrows to move through longer families. Pick one to browse its sounds without changing the current print. Click a sound, then press **Space** to listen. If you already have a loop running, choosing another sound keeps the loop moving.

- **⌘F** finds a name, family or score key. Try `piano`, `tape`, `flute` or `steel pan`. Use **↓** in the field to select a match. **Esc** in the field or **×** clears the search.
- **[** and **]** browse families. **↑** and **↓** move through matching instruments, including those in other families. **B** shows or hides the bank.
- **P** sets the selected sound to its suggested pitch. This helps when switching from bass to flute, for example. Selecting a sound keeps your existing pitch and pattern. Use **←** and **→** to fine-tune the pitch by semitones.
- For a short comparison, choose **One hit**, select **Felt upright** and press **P**. Listen at 35% intensity, then at 85%. Try **Tine piano** at the same settings. For **Glass Garden** or **Tape Haze**, stretch Duration to two or three seconds to hear the motion.

For Blood Sound tracks, click **FX off** to choose a finish. Click Back or press Escape to keep the current choice. Scores can also store an optional `finish` number from 0 to 62. See [Blood Sound](Blood%20Sound.md) for the complete mapping and the extra tools.

The 113 Base instruments include the original 23 in their previous order. The following 90 use local synthesis in every recording edition. The acoustic names describe modeled sounds. The new keys work in score JSON, Rack sketches, project recall, stems and Project Director's Rack operations. A saved project using the new keys requires a version with this bank.

| Family | Score keys |
| --- | --- |
| Keys | `grand_piano`, `felt_piano`, `harpsichord`, `clavinet`, `tine_piano`, `reed_piano`, `celesta`, `tonewheel`, `pipe_organ`, `harmonium` |
| Mallets | `marimba`, `xylophone`, `vibraphone`, `glockenspiel`, `kalimba`, `steel_pan`, `handpan`, `cathedral_bell`, `tubular_bells`, `singing_bowl` |
| Percussion | `studio_kick`, `wire_snare`, `floor_tom`, `taiko`, `tabla`, `djembe`, `conga`, `shaker`, `ride`, `crash` |
| Strings | `violin`, `viola`, `cello`, `double_bass`, `pizzicato`, `nylon_guitar`, `steel_guitar`, `mandolin`, `concert_harp`, `koto` |
| Winds | `concert_flute`, `alto_flute`, `pan_pipes`, `shakuhachi`, `recorder`, `clarinet`, `bass_clarinet`, `oboe`, `bassoon`, `tenor_sax` |
| Brass & Vox | `trumpet`, `cup_mute`, `flugelhorn`, `french_horn`, `trombone`, `tuba`, `soprano`, `alto`, `tenor`, `bass_chant` |
| Bass | `dune_bass`, `acid_circuit`, `rubber_fm`, `iron_stack`, `fretless_bass`, `hollow_dub`, `wire_snap`, `growl_bass`, `pulse_motor`, `sine_drop` |
| Leads | `satin_lead`, `neon_unison`, `square_solo`, `ember_sync`, `quartz_fm`, `vowel_glide`, `air_reed`, `fifth_beam`, `tape_whistle`, `laser_pluck` |
| Pads | `cloud_choir`, `dawn_strings`, `glass_garden`, `shadow_bloom`, `velvet_pwm`, `sea_mist`, `cinema_brass`, `orbit_pad`, `solar_halo`, `tape_haze` |

The Percussion family also accepts drum grids. Use MIDI 57 for its neutral tuning. MIDI export uses the closest General MIDI drum on channel 10. MIDI carries timing, pitches and velocities. Export WAV to keep the exact sound.

## Play with expression

Try Felt upright and place a few steps. Drag a lit step down until the velocity readout reaches 30%, then raise the next one to 90%. Press **L** and **Space**. The small lines at the bottom of lit steps show their relative strength. **Intensity** scales the entire pattern. The header shows the individual step and the resulting velocity while you drag. Clicking a custom step clears it.

Choose an articulation above the main controls. In Sketch the choice applies to the pattern. In Score it applies to the selected track. Changes work during playback, participate in undo and travel with the saved sound.

| Control | What to listen for |
| --- | --- |
| Natural | The instrument's own attack and release. Use **A** to cycle the four choices. |
| Short | Earlier damping on keys, a stopped drum head or a shorter bow or breath. Notes stay on the grid. |
| Accent | More bite at the start. Compare a soft and a strong step on Tine piano. |
| Soft | Gentler contact and less high-frequency energy. Try the difference on strings or a flute. |
| Round robin | **R** toggles four variations in order across the notes of each track. Put four equal hits on Wire snare and listen for changes in the strike. |
| Dynamics | Drag the slider to set how much the instrument changes its tone and response with velocity. **D** cycles through 0, 35, 65 and 100%. Zero retains the original velocity response. |

Each new sketch starts at Natural with round robin enabled and Dynamics at 65%. To hear the original response, choose Natural, turn round robin off and set Dynamics to 0%. Older projects and scores without these fields already load that way.

For score JSON, add any of these fields to a track. Use `"articulation": "natural"`, `"short"`, `"accent"` or `"soft"`, `"round_robin": true` or `false`, and `"dynamics": 0.65` with a value from 0 to 1. The cue sequence uses actual onset times, including swing and grid timing variation. At the same time, explicit notes retain file order and precede grid notes. Rests never advance the sequence. Loop repeats the printed audio, so one isolated hit will sound the same on every pass.

MIDI carries the written pitch, timing, duration and note velocity. Articulation, round robin and Dynamics shape the instrument's audio. Use JSON to keep editing those controls or WAV to share the exact performance. Use a build with these fields to reopen newly saved files.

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

Click any of 16 sixteenth steps to cycle through strong, soft and rest. A soft step uses 45% intensity. Drag vertically to set 1–100% on any step. **One hit** restores the first step and **Clear** removes all cues. A multi-step sketch lasts at least a bar, extended through the last event and the selected release allowance. A single hit on step one skips the empty bar. **Loop** repeats that entire printed duration, including the tail.

**Open score** (O) validates a JSON file and switches to **Score**. This replaces the previously opened score. Save any edits first. The separate sketch remains available. Select a track by number or arrow keys. Level, pan and hall send affect its mix. Tight, bright and grit depend on the chosen instrument. Mute and solo affect both playback and export. Imported note timing and automation stay in the document. Reopen a saved sketch as a score for track adjustments. The step editor always controls the separate sketch.

**Space** starts or stops preview. **L** toggles Loop. A single hit on the first step starts from its attack when Loop is off. With Loop on, changing the instrument keeps the current position within the entire print. A short hit may have decayed by then. Listen through the next pass to hear its attack. Changing the length keeps the same fraction of the print. A short crossfade joins the two renders. Selecting a track in Score leaves playback alone.

**B** toggles the instrument bank. **Mix** or **⌘3** opens the mixer while Rack keeps playing. Click the button labelled **‹ Rack** or press **Esc** to return. See [Rack and Mix](Workspace-030.md) for the difference between selecting a source and listening to the master.

Edits while stopped stay silent. Clearing every step, leaving the desk session or switching focus away from the window ends the preview. Monitor gain limits the preview peak to 0.25. Float export preserves the full render. **S** saves the active JSON, **E** saves stereo WAV and **M** saves MIDI. Drag WAV or MIDI to a receiving app. Renders longer than 129 seconds allow export only. Larger scores render synchronously on release. Save JSON for later sessions.
