# Project Director recipes

A plan is a sequence of edits to a copy of a Bloodsynth session. Run the same plan against another project to reuse the design with different source material. The JSON examples below run locally and require no account, external recording or MIDI device.

## Make three sound effects

From the repository root, start with a fresh copy of the example session. If you have the release demo, you can instead point `base` at `Glasshouse.bloodstudio`. Each run needs a new output folder.

```sh
base=target/Glasshouse.bloodstudio
target/bloodsynth project example "$base"
target/bloodsynth director project inspect "$base"
target/bloodsynth director project run "$base" target/PressureGlass --plan fixtures/Director/PressureGlass.json --bounce
target/bloodsynth director project run "$base" target/FreightLift --plan fixtures/Director/FreightLift.json --bounce
target/bloodsynth director project run "$base" target/NightWing --plan fixtures/Director/NightWing.json --bounce
```

| Plan | What to listen for | Try changing |
| --- | --- | --- |
| [Pressure Glass](../fixtures/Director/PressureGlass.json) | A pressure vessel starts to sing. Cracks cross its surface before a rupture at 1.5 seconds. | Change the DNA morph before the print. Move the `jet` path from overhead to behind the listener. |
| [Freight Lift](../fixtures/Director/FreightLift.json) | The motor engages at frame 18. Its envelope slips, recovers, then gives way to the brake and latch. | Edit `arrange.motion` to vary the load. Lower the second lane in Mix to bring the brake forward. |
| [Night Wing](../fixtures/Director/NightWing.json) | Claws scrape the sill. A rising call, a lower rasp and two wing beats lead into a close pass. | Flatten the channel 2 bend values to 8192 to isolate the pressure contour. Move the second brush stroke later. |

Open `1/Project.bloodstudio` inside a result folder to keep working. Compare `Before.wav` with `1/Preview.wav`. The first file is the initial focus, which defaults to the gesture. The second is the signal named by `listen` after the edits. `Result.json` lists successful proposals and any rejections. `1/Plan.json` records the operations. For a second pass, give the new project as input and choose another destination.

```sh
target/bloodsynth project check target/PressureGlass/1/Project.bloodstudio
target/bloodsynth analyze target/PressureGlass/1/Preview.wav --strict
target/bloodsynth director project guide
```

### Where the sound lives

Pressure Glass fits DNA to Forge and the original Cues before replacing those cues. Its two embedded prints and six synthetic layers remain editable in Cues. `Prints/Finish.wav` is the stereo master. `Prints/Game` contains the spatial version of the cue sheet, including isolated emitters, `Layout.json`, `Surround.wav` and `AmbiX.wav`. Spatial moves affect those outputs. The stereo preview uses cue pan. See [Game export](Game.md) for channel order and engine import.

Freight Lift snapshots the hoist and cable as Arrange's extra clip, then replaces Cues with the mechanical contacts. It sends the arrangement to the voice lane and the contacts to live FX. `Prints/Mix.wav` is the combined result. Night Wing retains the expressive messages in `Prints/Performance.mid`. Its layered stereo master is `Prints/Finish.wav`.

### Measured example prints

A native release build ran all three plans against the Glasshouse demo with `--bounce`. Each saved session passed `project check`. The preview matched the corresponding Finish or Mix WAV byte for byte. Fresh `project example` input produced the same three previews.

| Preview | Duration | Integrated | True peak | Detected clicks | Clipped samples |
| --- | ---: | ---: | ---: | ---: | ---: |
| Pressure Glass | 4.700 s | −18.00 LUFS | −2.87 dBTP | 0 | 0 |
| Freight Lift | 5.774 s | −19.00 LUFS | −3.90 dBTP | 0 | 0 |
| Night Wing | 3.500 s | −18.00 LUFS | −4.21 dBTP | 0 | 0 |

These are offline measurements from `analyze --strict`. Different source material and control settings can change the result.

## Write a plan

This small plan makes a contact at frame 17 of a 24000/1001 fps shot and puts a quieter second strike behind it. The second proposal starts from the original project and changes the material.

```json
{
  "note": "Two metal contacts, the second farther away.",
  "listen": "cues",
  "steps": [
    {"op":"cue.new","name":"strike","input":"Metal","value":96000,"values":[0,42000,-8]},
    {"op":"cue.sync","text":"strike","values":[17,24000,1001]},
    {"op":"cue.copy","text":"strike","name":"return","values":[45100,30000,-17,0.47]},
    {"op":"space.path","text":"return","values":[136,8,3,160,-6,5,0]}
  ],
  "alternatives": [
    {
      "note": "Try a wooden strike at the same picture frame.",
      "listen": "cues",
      "steps": [
        {"op":"cue.new","name":"strike","input":"Wood","value":96000,"values":[34034,42000,-8]}
      ]
    }
  ]
}
```

Save as `target/ContactsPlan.json` and run `target/bloodsynth director project run "$base" target/ContactOptions --plan target/ContactsPlan.json`. Proposals are numbered from 1 in order of success. An invalid proposal can be rejected while another succeeds. Check `Result.json` before choosing.

### CLI and data rules

- `director project guide` prints the command vocabulary for the installed build. `director project inspect PROJECT` shows available controls. `director project run PROJECT OUT` takes exactly one of `--plan FILE` and `--brief TEXT`.
- `--focus SIGNAL` selects the before measurement. `--lock DESK` freezes a desk and can be repeated. `--bounce` renders the available project outputs for each successful proposal. Plan alternatives run automatically. For a brief, `--variants` requests additional options.
- Briefs use the local vocabulary by default. Optional `--provider` and `--model-id` select a [connected model](Director-providers.md). Only use `--history` when you want recent accepted directions included in a connected request. The audio provider can also receive an excerpt. See [audio review](Director-model.md).
- Choose `listen` from `gesture`, `source`, `shape`, `forge`, `dna`, `rack`, `midi`, `cues`, `take`, `arrange`, `mix` or `finish`. `take` means the selected Director review take. `source` requires embedded audio. A signal must exist when read. Use `steps: []` for a measurement with no changes.
- Each step uses `op` plus the relevant `name`, `input`, `text`, `index`, `value` or `values`. Use exact case. Omitted strings and arrays are empty. Omitted numbers are zero. `values` is a flat numeric array. Repeat tuples by appending the numbers in the same order. Keep file paths outside the operations.
- A local plan omits `ticket` or sets it to zero. Up to two alternatives each supply their own `listen`, `steps` and optional `note`. The file limit is 64 KiB. Each proposal allows 96 steps, 512 numbers per step and a 1,024-byte note. A brief allows 3,000 bytes.
- Each proposal permits 16 combined calls to `director.*`, `cue.print`, `cue.start_print`, `dna.analyze`, `mix.route`, `mix.impulse` and `arrange.load`. Split longer jobs at a saved project. A rejected step discards that proposal.
- Indexes start at zero except Forge presets and MIDI channels. Fractions normally run from 0 to 1. Flags are numeric 0 or 1. Pan runs from −1 left to +1 right. Times in Cues, Arrange and audio selections count **48 kHz sample frames**. Gesture, MIDI, Source trim and score events use **milliseconds**.

## Cues, picture sync and spatial paths

Choose an existing cue by `index` or its exact ID in `text`. IDs survive a layer removal, while later indexes move down. Use short, unique layer names. A sheet must retain 1–512 cues and each layer must overlap the timeline.

| Operation | Fields and effect |
| --- | --- |
| `director.scene` | `text` holds a [local Foley brief](Director-language.md). Creates or edits Cues and a review take. |
| `director.refine` | Measures and refines the current sheet. |
| `cue.new`, `cue.add` | `name` is the new ID. `input` is an exact sound name. `cue.new` replaces the sheet and requires `value` for its duration, 128–5,760,000 samples. `cue.add` appends. |
| `cue.copy` | Select the donor and set `name` to a new ID. Copies its sound and explicit spatial path. Optional `input` replaces the sound. |
| `cue.set` | `name` selects `at`, `nudge`, `length`, `gain`, `pan`, `pitch`, `color`, `force` or `seed`. Supply `value`. Use `name` of `sound` with `input` to switch to a generated voice. |
| `cue.link` | `values` holds a body cue index and optionally an edge cue index. Reuses existing linked WAVs. A second index creates a Kit impact. |
| `cue.start_print`, `cue.print` | Replace or append using `input` as a project signal. `name` gives the layer ID, `value` the relative start and optional `values` the gain in dB and pan. Prints are embedded snapshots, 128 samples to 30 seconds. |
| `cue.range`, `cue.remove` | Set sheet duration with `value`, or remove the selected cue and its explicit path. |
| `cue.sync` | `values` is `[frame, fps numerator, fps denominator]` or `[guide frame index]` with `input` of `shape` or `source`. Add `name` of `all` to shift every cue by the same delta. |
| `space.path` | `values` is `[start azimuth, elevation, metres, end azimuth, elevation, metres, LFE]`. Azimuth runs ±1,440° clockwise from front, elevation ±90°, distance 0.1–1,000 m and LFE 0–1. |
| `space.lfe`, `space.reset` | Change only the LFE send with `value`, or restore the default path for that cue. |

For new, added or copied cues, `values` follows `[offset, length, gain, pan, pitch, color, force, seed]`. Omit trailing controls to keep defaults or donor values. Use 128–1,440,000 samples per cue, gain −96 to +6 dB, unit fractions for pitch, color and force, and a nonnegative integer seed. `at` sets the offset from sheet start. `nudge` adds a signed delta. Picture sync uses the absolute session clock and rounds only once. A Riser **ends** at its anchor. Other sounds start there.

Run `target/bloodsynth foley list` for exact names. All 53 generated sounds work directly, including `Turbine`, `Masonry`, `Bubble plume`, `Stress`, `Gale`, `Bellow` and `Vault echo`. Use links or embedded prints for recorded audio.

## Forge, Sound DNA and Finish

| Operation | Controls |
| --- | --- |
| `forge.preset` | `index` 1–1,000. The ten families in order are Glass, Brass, Bass, Reed, Strings, Chime, Choir, Machine, Drum and Air. The guide lists the ten motions and ten colors in each family. |
| `forge.pin`, `forge.recall` | Save or recall a comparison patch. |
| `forge.set` | Set `name` and `value` for `tone`, `drive`, `width`, `phase`, `noise`, `echo`, `space`, `pitch_depth`, `lfo_depth`, `wet` or the `bypass` flag. Integer controls are `note` 24–96, `length_ms` 100–8,000, `a4` 400–480 Hz, `edo` 12–53, `cents` ±100 and `delay_ms` 0–480 with 0 automatic. `lfo_hz` spans 0.1–18. For `lfo_target` use `text` of `scan`, `pitch`, `filter`, `gain`, `pan` or `phase`. |
| `forge.draw` | `name` is `wave_a`, `wave_b`, `scan`, `pitch`, `filter` or `volume`. Supply 2–65 evenly spaced fractions in `values`. Pitch center is 0.5. The oscillator tables close their seams. |
| `forge.transform`, `forge.cycle` | Transform a named lane using `text` of `reset`, `invert`, `reverse` or `smooth`. Cycle extraction takes `wave_a` or `wave_b` and a signal in `input`. It reads up to the first two seconds of the selection. |
| `dna.analyze` | Fit `input` into `name` of `a` or `b`. Fit A before B. Select 480–1,440,000 non-silent sample frames. |
| `dna.demo`, `dna.swap`, `dna.to_forge` | Install the demo pair, swap A and B, or turn the current synthesis into a new editable Forge patch. |
| `dna.set` | `morph` requires B. `width` is a fraction. `tone`, `noise` and `transient` span 0–2, `pitch` ±24 semitones, `brightness` ±1, `decay` 0.25–3 and `seed` an integer 0–4,294,967,295. |
| `finish.input`, `finish.preset` | Select `input` of `gesture`, `rack`, `forge`, `dna`, `cues` or `source`. Preset `name` is `reset`, `punch`, `cassette` or `rewind`. |
| `finish.set` | Set `low`, `mid`, `high`, `attack`, `drive`, `flutter`, `reverse`, `echo`, `width` or `wet`. `target` accepts −23, −18, −14 LUFS or 0 for off. Enabling `bypass` zeros wet and target. Disabling it restores wet to 1. |

For `forge.cycle`, `dna.analyze`, `arrange.load`, Mix snapshots and impulses, optional `values` of `[start, length]` selects an excerpt of the signal. Both numbers count sample frames. A project signal is captured at that step. Edit it before capture or run the capture again to include later changes.

## Shape, Arrange and Mix

Shape accepts optional `input` of `gesture` or `source`. Arrange calls the gesture side `shape`. A new arrangement defaults to four seconds. Use `arrange.set` to change duration before placing distant events.

| Operation | Controls |
| --- | --- |
| `shape.model`, `shape.preset` | Model `index` 0–50, preset `index` 0–2. Models 1–4 are Subtractive, Wavetable, Additive and FM. Gears is 11. See the guide for all indexes. |
| `shape.set` | Set `color`, `motion`, `grain`, `tuning`, `air`, `blend`, `answer`, `dynamics`, `fx_drive`, `occlusion` or `room`. Other controls are `note` 0–127, unsigned 32-bit `seed`, `protect` and `residual` flags, `pitch` ±12 semitones, `stretch` 0.5–2, `mask` ±1 and `frequency` 80–16,000 Hz. |
| `shape.macro`, `shape.bypass` | Set macro `index` 0–5 with `value`, or bypass `mask`, `dynamics`, `drive`, `occlusion` or `room` by `name` and flag. |
| `shape.draw`, `shape.pin`, `shape.vary`, `shape.punch` | Draw 2–256 evenly spaced gain fractions, pin the draft or vary it. Punch uses `[start, end]` fractions. Empty `values` clears the drawing or punch. |
| `arrange.set` | Choose `duration`, `contact`, `extra`, `head` or `loop` in `name` and supply `value`. Positions accept picture frame `values` as for `cue.sync`. Maximum 120 seconds. An imported guide fixes duration. |
| `arrange.range`, `arrange.motion` | The playback range is `[in, out exclusive]`. Motion is a list of increasing `[time, gain]` pairs in fractions over the direct clip. Use an empty list to clear. |
| `arrange.load` | `name` chooses `shape` or `source`. `input` supplies a project signal up to 120 seconds for the extra clip. `value` places it. Use `input` of `clear` to remove it. |
| `mix.route` | Lane `index` 0 follows live `shape`, `cues` or `rack`. Lane 1 is voice and 2 is music. These store snapshots up to 60 seconds from `input`. Use `clear` to empty a snapshot lane. |
| `mix.lane` | Set `gain` −48 to +12 dB, `pan`, `send`, `mute` or `solo` by lane `index`. |
| `mix.master` | Set `duck` 0–24 dB, `decay` 0.2–2.8 s, `target` −30 to −10 LUFS or `ceiling` −6 to −0.5 dBTP. |
| `mix.impulse` | Supply a project signal up to 3 seconds in `input` for the room impulse. Use `clear` to return to synthetic decay. |

## Gesture, Source and expressive MIDI

- `gesture.surface` uses `value` 0–2. `gesture.controls` uses `[size, tension, decay, trail]`. `gesture.loop` takes a flag.
- `gesture.path` accepts a title in `name` and 2–128 points as repeated `[ms, x, y, pressure]`. Stay inside the unit disc, start at zero, keep times in order and release with pressure zero by 30,000 ms. `rig.set` takes `[pickup x, pickup y, grip, support, roughness]`. Pickup coordinates run from −1 to 1.
- For embedded Source audio, `source.trim` uses absolute `[start ms, end ms]`. `source.pan` takes a pan value. `source.reverse` and `source.bypass` take flags. `source.effect` uses 0–6 for original, loop, grains, transient, partials, residual and rebuild. `source.undo` reverses the previous available Source edit.
- `midi.clear` resets the performance. All subsequent MIDI steps append events on channel `index` **1–16**. Times are milliseconds within 120 seconds. The recorded performance renders through Shape models 1–4, defaulting to Subtractive for other models. Include a note to produce audio.

| MIDI operation | Repeat this tuple in `values` |
| --- | --- |
| `midi.notes` | [start ms, length of at least 1 ms, key 0–127, velocity 1–127] |
| `midi.cc` | [ms, controller 0–127, value 0–127] |
| `midi.pressure` | [ms, channel pressure 0–127] |
| `midi.poly` | [ms, key 0–127, pressure 0–127] |
| `midi.bend` | [ms, bend 0–16,383 with 8,192 at center] |

## Rack and scores

`rack.set` takes a voice in `name` and `[pitch, intensity, length ms, tempo, pan, room, loop]`. Use pitch 24–96, intensity 0.01–1, length 50–3,000 ms and tempo 45–240 BPM. Use `rack.voice` for the voice alone and `rack.control` with the corresponding control name and `value` for one change.

`rack.steps` takes 16 characters in `text`. A dot rests, `o` is soft and `x` is accented. `rack.step` sets a single `index` 0–15 to `value` 0, 1 or 2. `rack.use` takes `name` of `sketch` or `score`. You need a score first to choose it.

`score.clear` empties the tracks. To begin a score, add a track using `score.notes` or `score.grid`. Choose a voice in `name` and a track label in `input`. Reusing a label replaces the event pattern on that track. Check `director project guide` for the available voice names.

| Operation | Fields |
| --- | --- |
| `score.notes` | Repeat `[start ms, length ms, MIDI pitch 16–114, velocity above 0 through 1]`. Each event needs at least 64 sample frames. |
| `score.grid` | For `kick`, `hat`, `open_hat`, `rim` or `clap` use `text` of dots, `x` and digits 1–9. Optional `values` of `[repeats, first step]` allow 1–128 passes. |
| `score.settings` | `[BPM 24–360, duration 2–120000 ms, tail 0–12000 ms, swing 50–75, humanize 0–8 ms]` |
| `score.mix` | `index` chooses a track. Supply `[gain −96 to +12 dB, pan, send, mute, solo]`. |
| `score.tone` | `index` and `[tight, bright, warm, grit, punch]` |
| `score.automation` | `index` and repeated `[ms, gain 0–4, pan, send]` in increasing time order. An empty array clears automation. |
| `score.remove` | Remove the track at `index`. Removing the last track returns to the sketch. |

Project validation also checks total duration and rendering cost. Scores allow up to 24 tracks and 2,048 events. A long score with many tracks can reach its rendering budget before either limit.
