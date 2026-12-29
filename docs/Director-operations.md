# Project Director recipes

## Read and revise a scene in 0.11

Use a local plan file or a separately authorized Project Director client. These operations run in the private editor. No account is needed for plan replay. Use `listen` set to `cues`. Start with `inspect.scene` on an accepted scene. Its Tools file reports an opaque revision, zero-based actor and event numbers, families, sample ranges and layer indices. Actor numbers are the indices of their first appearance. Typed project input omits personal names, briefs and project paths from the scene list.

| Operation | Required fields |
| --- | --- |
| `inspect.scene` | None. Reports up to 48 performances. |
| `inspect.event` | `name` holds the current revision. Supply the event `index`. |
| `inspect.passage` | `name` holds the revision. `values` holds start and length in 48 kHz frames, at most 576,000 frames. Compares with A if this passage matches the applied B. |
| `director.move` | Revision in `name`, explicit event `index`, signed integer frames in `value`. |
| `director.place` | Same selectors. `value` is the absolute frame for the first linked cue. |
| `director.level` | Same selectors. `value` is a relative change from −24 to +6 dB. |
| `director.repair` | Same selectors. `value` is a positive 0.25 to 6 dB attenuation. |
| `director.opening` | Same selectors. `value` sets obstruction from 0 through 1. One is fully obstructed. |
| `director.pin` | Same selectors and `value` 1. Lock all linked performances by that actor. Put this last. |

Read the new revision after a change. A stale identifier, missing required value, locked event or ambiguous timing fails the proposal. Operations above require whole-scene scope. For a single layer, use the existing scoped tools. The saved studio project holds the resolved cue recipes. A procedural plan that requests a new search depends on the installed engine and library. Keep a printed WAV for permanent interchange.

## Compose a new sound

`director.compose` builds an editable proposal in Cues and keeps a review take. Use `listen: "cues"`. The same operation is available to local plans and authorized connected providers. See the [example plan](../fixtures/Director/Compose.json), [Compose guide](Compose-0100.md) and [source notes](Archive-0100.md).

| Field | Meaning |
| --- | --- |
| `text` | New English brief of up to 3,000 bytes. Up to 48 performances and 300 seconds. Use “then” for sequence or “while” for overlap. Use one overall duration. Optional “at 15 seconds” marks refer to the scene clock. |
| `input` | Optional family from `impact`, `steps`, `machine`, `weather`, `creature`. A blank value lets Director choose. |
| `name` | Optional exact `field.` or `cut.` key for the first layer. Use `inspect.models` to search the library. |
| `index` | Seed from 1 through 1,000,000,000. Zero selects 41. |
| `value` | Integer refinement budget from 1 through 96. Zero selects six. |
| `values` | Optional pair of room multiplier (0–2) and supporting level factor (0.25–2). Both default to 1. For one phase and an explicit family, a six-number array can supply physical inputs. |

For six numbers use `[room, detail, listenerMetres, massKg, dropMetres, rate]`. Zero leaves any of the last four unspecified. Supply each quantity once, in text or in the array. Listener distance accepts 1–200 m, or up to 3,800 m for thunder if the sound has time to arrive. Mass and height are for impacts only (0.001–1,000 kg and 0.01–30 m). Rate accepts 30–300 bpm for steps or 1–30,000 rpm for machines. The [physical scheduler](Kinetic-0100.md) limits the effective range. For multiple phases use text and optional room and detail only. Include `CC0 only` in the text to exclude BY recordings. Read the credits in the returned observations.

Use at most one Compose or Explore per plan. Compose replaces the cue sheet, so it is unavailable in locked or single-layer scopes. Use `inspect.hearing` to measure the mix or `inspect.layer` to inspect an individual part. Set or move layers with normal cue operations. Accept the result only after listening. A saved plan can be replayed locally without the provider. A connected request and a replay retain different brief history.

## Recording search and matching in 0.8.0

Use [Find by WAV and field models](Field-080.md) or follow [these comparison recipes](Match-080.md). `cue.fit` with `text=auto` finds the closest recorded model. `cue.match` compares an existing generated layer with a project signal or a second layer and searches for an improvement before Timeline effects. Use the sample plan `fixtures/Director/FieldMatch.json` on a disposable project to hear two glass clinks.

## Model library in 0.7.0

See [Models](Models-070.md) for exact names and sources. The full inventory is in `director capabilities`. The compressed provider guide represents the numbered ImpactMat keys as a range. Projects retain the actual key and seed.

| Operation | Fields |
| --- | --- |
| `inspect.models` | Search words in `name`, optional section in `input`, zero-based result offset in `index`. Up to 12 entries including source group and recording count are saved in Tools. |
| `cue.fit` | Required new ID in `name`. Fit an existing project signal in `input` and append a layer at sample offset `value`. Optional `values` select start and frame count on a signal. Use `input=layer` without `values` for the selected cue. |

Use `cue.new` or `cue.add` with the exact key in `input`, then edit with `cue.set`. Reference seeds start at 41. Named providers receive measurements, available controls and a generic label for a local fit. A fit runs locally. Provider routing and optional audio sharing still follow [the provider settings](Director-providers.md).

## Explore and evaluate

Use [Wounded](../fixtures/Director/Wounded.json) to request an ordered performance in a coupled room, or [RainGate](../fixtures/Director/RainGate.json) for explicit voices and a dip before the latch. See [Director 0.6](Director-060.md). The same 132 operations are available to local plans and to the full Project Director provider. Locks and single-layer scope can narrow the available set.

Only `director.explore` accepts the optional `setup` object. Use `depth` of `quick`, `studio` or `deep`, optional `space` from `director space`, and either `match_signal` naming a current signal or `fingerprint` from `director capture`. Matching reads the previous signal before replacing it and records the resolved numbers in the plan. For memory, supply the `targets` object of a [profile](Perception-060.md) as `setup.memory`. Its family and style must match. Attached owner settings take priority. Room and preference targets follow the proposed project. The plan does not open profile or recording paths. Model-generated plans cannot cast votes.

| Operation | Input and evidence |
| --- | --- |
| `inspect.council` | `input` signal, optional `text` family, `name` style and `values` of start and length in frames. Returns seven ordered observations and a detailed council JSON. |
| `inspect.resonance` | `input` signal and optional `values` of start and length in frames. Returns measured features and a resonance JSON. A mode of zero indicates no reliable resonance. |

For the earlier examples, open [PressureLock](../fixtures/Director/PressureLock.json) or [Silence](../fixtures/Director/Silence.json) in a disposable project. See the [walkthrough](Director-050.md) for the available families and styles.

| Operation | Arguments and result |
| --- | --- |
| `director.explore` | Once per plan. For a new sound, supply `text` brief, `input` family, `name` style, `index` 0–2 in ranked order, `value` 1–32 trials per pick, default 6. Selects one design for Cues and retains three takes. Resolved `values` can carry weight, brightness, width, punch and tail targets. |
| `inspect.critic` | Supply `input` signal. Optional `text` family, `name` style and `values` start and length in frames. Reports a measured critique. Only aligned full cue renders have reliable event anchors. |
| `director.contrast` | Listen to Cues. Set `index` to the bed and `values` to a one-element array containing the foreground index. Tests three dips before contact. A safe improvement resolves to editable `timeline.spectrum` operations. The foreground may stay locked. |

## Hearing and refinement

Try [Airlock](../fixtures/Director/Airlock.json) with the [local walkthrough](Director-040.md). The same operations are available through the connected project planner. Use an existing signal name for input. File paths are invalid.

| Operation | Arguments and result |
| --- | --- |
| `inspect.hearing` | Supply `input` and optionally `values` of start and length in frames. Saves the meter and hearing JSON in Tools. The observations include translation checks and, for an eligible full Cues print, contact checks. |
| `inspect.compare` | Supply `input` and a second signal as `name`. Adds a distance on a 0–100 scale. Smaller is closer. |
| `director.search` | Once per plan. Refines existing cues. Integer `value` of 1–96 sets the trial budget, with zero or omission selecting 32. Optional `name` of `natural`, `phone` or `mono` selects an objective. Supply an existing signal as a reference in `input` or provide numerical `values`. Leave both empty to use the current reference or ordinary refinement. |
| `director.match` | Uses a project signal and optional frame range as the new reference. Retains the numerical print for future refinements. |
| `director.unmask` | Supply the editable bed as `index` and the protected foreground as `value`. See [listening in context](Masking-040.md) for scope and replay rules. |

Search values are weight, brightness, width, punch and tail in that order. Each takes −1 for unset or a fraction from zero to one. Optionally append a loudness target (zero for unset, otherwise −60 to −6 LUFS) and peak ceiling (−12 to −0.1 dBTP). A final pair of integers can mark minimum and maximum targets with bits 1, 2, 4, 8 and 16 in descriptor order. The two masks cannot overlap.

With [explicit targets](Taste-040.md), use `name` of `taste` and omit input and values. Saved plans contain the numbers so a replay needs no profile. A named provider receives measurements and can request a follow-up review. The local renderer decides which trials are safe.

## Run a recipe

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
- `--passes 0..3` sets the maximum local review trials on a generated project proposal. The default is two. A saved plan always executes its own steps exactly. A `director.scene` or `director.refine` step still runs its built-in cue refinement.
- `--learn` lets local briefs reuse controls from recent decisions in the input project. It is unavailable with a plan or provider. See [Local preferences and review](Director-project.md#local-preferences-and-review).
- Briefs use the local vocabulary by default. Optional `--provider` and `--model-id` select a [connected model](Director-providers.md). Only use `--history` when you want recent accepted directions included in a connected request. The audio provider can also receive an excerpt. See [audio review](Director-model.md).
- Choose `listen` from `gesture`, `source`, `shape`, `forge`, `dna`, `rack`, `midi`, `cues`, `take`, `arrange`, `mix` or `finish`. `take` means the selected Director review take. `source` requires embedded audio. A signal must exist when read. Use `steps: []` for a measurement with no changes.
- Each step uses `op` plus the relevant `name`, `input`, `text`, `index`, `value` or `values`. Use exact case. Omitted strings and arrays are empty. Omitted numbers are zero. `values` is a flat numeric array. Repeat tuples by appending the numbers in the same order. Keep file paths outside the operations.
- A local plan omits `ticket` or sets it to zero. Up to two alternatives each supply their own `listen`, `steps` and optional `note`. The file limit is 64 KiB. Each proposal allows 96 steps, 512 numbers per step and a 1,024-byte note. A brief allows 3,000 bytes.
- Each proposal permits 16 combined calls to `director.*`, `cue.print`, `cue.start_print`, `dna.analyze`, `mix.route`, `mix.impulse`, `arrange.load`, `forge.cycle` and `finish.input`, every `inspect.*`, `library.*` and `deliver.*` action, and the Source replacements below. Split longer jobs at a saved project. A rejected step discards that proposal.
- Indexes start at zero except Forge presets and MIDI channels. Fractions normally run from 0 to 1. Flags are numeric 0 or 1. Pan runs from −1 left to +1 right. Times in Cues, Arrange and audio selections count **48 kHz sample frames**. Gesture, MIDI, Source trim and score events use **milliseconds**.

## Cues, picture sync and spatial paths

Choose an existing cue by `index` or its exact ID in `text`. IDs survive a layer removal, while later indexes move down. Use short, unique layer names. A sheet must retain 1–512 cues and each layer must overlap the timeline.

| Operation | Fields and effect |
| --- | --- |
| `director.scene` | `text` holds a [local Foley brief](Director-language.md). Creates or edits Cues and a review take. |
| `director.refine` | Measures and refines the current sheet. |
| `cue.new`, `cue.add` | `name` is the new ID. `input` is an exact sound name. `cue.new` replaces the sheet and requires `value` for its duration, 128–345,600,000 samples. `cue.add` appends. |
| `cue.copy` | Select the donor and set `name` to a new ID. Copies its sound and explicit spatial path. Optional `input` replaces the sound. |
| `cue.set` | `name` selects `at`, `nudge`, `length`, `gain`, `pan`, `pitch`, `color`, `force` or `seed`. Supply `value`. Use `name` of `sound` with `input` to switch to a generated voice. |
| `cue.set` for space and fades | Set `distance_m` from 1 to 200, `obstruction` or `room` from 0 to 1, or `fade_in` and `fade_out` in whole frames from zero through the cue length. The fades leave the contact time intact. |
| `cue.link` | `values` holds a body cue index and optionally an edge cue index. Reuses existing linked WAVs. A second index creates a Kit impact. Supply one index and a supported hybrid voice as `input` to blend the recording with synthesis. Use `cue.set` with `name` of `blend` for a recorded fraction from 0 to 1. |
| `cue.start_print`, `cue.print` | Replace or append using `input` as a project signal. `name` gives the layer ID, `value` the relative start and optional `values` the gain in dB and pan. Prints are embedded snapshots, 128 samples to 30 seconds. A new Sample applies onset and edge processing. To preserve the mix exactly, use a full Cues WAV export. Direct Cues and take prints retain canonical recording keys. This includes Finish based on Cues and a live Cues FX route in Mix. |
| `cue.range`, `cue.remove` | Set sheet duration with `value`, or remove the selected cue and its explicit path. |
| `cue.sync` | `values` is `[frame, fps numerator, fps denominator]` or `[guide frame index]` with `input` of `shape` or `source`. Add `name` of `all` to shift every cue by the same delta. |
| `space.path` | `values` is `[start azimuth, elevation, metres, end azimuth, elevation, metres, LFE]`. Azimuth runs ±1,440° clockwise from front, elevation ±90°, distance 0.1–1,000 m and LFE 0–1. |
| `space.lfe`, `space.reset` | Change only the LFE send with `value`, or restore the default path for that cue. |

For new, added or copied cues, `values` follows `[offset, length, gain, pan, pitch, color, force, seed]`. Omit trailing controls to keep defaults or donor values. Use 128–345,600,000 samples per generated cue (two hours, up to 24 hours across all layers), gain −96 to +6 dB, unit fractions for pitch, color and force, and a nonnegative integer seed. `at` sets the offset from sheet start. `nudge` adds a signed delta. Picture sync uses the absolute session clock and rounds only once. A Riser **ends** at its anchor. Other sounds start there.

Run `target/bloodsynth foley list` for exact names. All 82 generated sounds work directly. Hybrid links support `Driving rain`, `Window wind`, `Hearth`, `River`, `Demolition`, `Wood knock`, `Concrete strike`, `Glass ring`, `Steel plate`, `Fabric drag`, `Tower bell`, `Lightning` and `Gale rise`.

### Timeline strips

Select the cue by `index` or `text`. A Cues freeze protects every strip. A layer lock protects that strip and blocks changes to solo selection. Cues playback, Mix, Finish and project bounces include the active strips.

| Operation | Fields and effect |
| --- | --- |
| `timeline.mute`, `timeline.solo` | Use `value` 1 to enable, 0 to disable. |
| `timeline.automation` | Set `name` to `gain` or `pan` and `values` to 2–33 evenly spaced points from 0 to 1. A flat 0.5 gives unity gain or centre pan. |
| `timeline.fx` | Set `name` to `lowpass`, `highpass`, `drive`, `echo`, `width`, `compress` or `off`. Set `value` to an amount from 0 to 1 and optional `values` to `[slot, bypass]`, with slots 0–3. |
| `timeline.spectrum` | Append a mask with `values` of `[start fraction, end fraction, low Hz, high Hz]` and `value` of −72 to +12 dB. Use 0–24,000 Hz and up to 16 masks. |
| `timeline.clear` | Reset this strip, including mute, solo, curves, effects and masks. |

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

## Selection and long scenes

`cue.select` takes an index or exact ID in `text`. Later layer operations that omit both fields use that selection until the next explicit selection, removal or sheet replacement. A supplied index, including zero, always takes precedence. A new request starts without an implicit selector. Saved plans record the resolved targets.

| Operation | Fields and effect |
| --- | --- |
| `timeline.seek`, `timeline.loop` | Set the playhead in `value` relative to the sheet, or set loop to 0 or 1. |
| `timeline.swap`, `timeline.bypass`, `timeline.unmask` | Select a layer. For inserts, give `values` of `[slot]` from 0–3 and specify the other slot or bypass flag in `value`. Unmask removes the mask at `value`. |
| `cue.set` | [World](World.md) adds surface, interaction, environment, scale, roughness, wetness, evolution and travel. Use `director project guide` for numeric ranges. |
| `take.select`, `take.apply` | Choose a saved Director take by index or commit a compatible take to the working copy of Cues. |
| `director.match` | Refine current cues against measurements of the signal in `input`, optionally cropped with `values` of `[start,length]`. |
| `forge.favorite` | Set a preset's star with `index` from 1–1,000 and `value` of 0 or 1. |

Cues longer than 120 seconds and Finish on Cues longer than 60 seconds use a 20-second preview at the playhead, clamped to the last full window. The preview of a long Finish includes the effects before loudness targeting. The exported Finish includes the loudness pass when enabled. Check the frame span and full export report separately. You can reproduce [Breakwater](../fixtures/Director/Breakwater.json) with the [build 16 walkthrough](Build-16.md).

## Source processing

These operations replace the proposal's Source and clear its dependent Shape and Arrange edits. Freezing any of those three desks blocks replacement. Use the project signal name in `input`. Regions use frames at 48 kHz.

| Operation | Arguments |
| --- | --- |
| `source.load` | Optional `values` of `[start,length]`. Supply a region for a long timeline. |
| `source.sampler` | Up to 60 s input. Set `name` to original, loop or grains. Optional `values` begin with speed 0.25–4. Loop adds passes and overlap frames. Grains adds size, duration, overlap count, spread, freeze position (−1 scans) and seed. Set `index` to 1 to reverse playback. For component extraction use transient, partials, residual or rebuild with no array or index. Set `value` to 1 for polarity inversion. |
| `source.graph` | `text` contains a validated engine graph encoded as JSON, at most 3,000 bytes. Optional `[start,length]`. |
| `source.world` | Up to 60 s. `name` selects scrape, roll, stick, tear, break, engine, gear, wind, water, fire, cloud or creature. `index` selects preset 0–2. `text` selects mix, detail or bed. Optional `values` follow motion, grain, color, pitch, breath, voice, answer, seed, protect. |
| `source.shape` | Render the gesture or source with `name` set to draft, pin, delta, match-a or match-b. |

## Inspection, Library and delivery

Private results appear under the proposal’s `Tools` folder, numbered by step. Keep these files before closing a review. A measurement or output alone does not add an undo entry. Put deliveries after edits. A later branch can make fresh deliveries from its own project. A text provider gets measurements only when a review is authorized.

| Operation | Arguments and result |
| --- | --- |
| `inspect.measure`, `inspect.spectrum` | `input` and optional `[start,length]`. Write a stereo meter report. Spectrum adds analysis JSON and a PNG. |
| `inspect.layer`, `inspect.compare` | Measure an isolated cue by index, or compare `input` against a signal in `name`. A region applies to the first signal. |
| `library.source`, `library.forge`, `library.similar` | Requires **Library** or `--library DIR`. Use local search terms in `name`, zero-based rank in `index`, favorites-only flag in `value`. Similar also needs a reference signal in `input`. Optional `text` pins a known audio digest. Source and similar replace Source. Forge requires a stored patch. |
| `library.capture`, `library.label`, `library.batch` | Use a common `name`. Capture a signal from `input`, optionally cropped. Label the staged family using `input` for collection, `text` for tags and `value` for favorite. Batch produces 1–8 variations by `value`. The live collection is never written. |
| `deliver.wav`, `deliver.layer`, `deliver.pcm24` | Print a signal in `input` or isolated layer by index. Optional `[start,length]`. Full Cues and Finish use streaming delivery. PCM24 requires a bounded, unclipped signal. |
| `deliver.master` | `values` of `[targetLUFS,ceilingDBTP]` in −30…−10 and −6…0. Uses constant stereo gain on Cues. For the Finish chain use `deliver.wav` with `input` of `finish`. |
| `deliver.midi`, `deliver.stems`, `deliver.score` | MIDI accepts rack or midi. Stems and editable score JSON require the Rack score. Stems include aligned tracks, hall and master. |
| `deliver.layout`, `deliver.game`, `deliver.bloodshot` | With no arguments, stage spatial paths, the game and surround package, or a layered film project. Game output uses the shorter limits in [Game](Game.md). |
| `deliver.graph` | Write a Shape graph from gesture or source using draft or pin. |

For example, run this local plan on a project with a cue at the seven-minute mark. It measures that region and stages the complete stereo master.

```json
{"listen":"cues","steps":[
  {"op":"timeline.seek","value":19872000},
  {"op":"inspect.measure","input":"cues","values":[20160000,134400]},
  {"op":"deliver.master","values":[-18,-1.5]}
]}
```
