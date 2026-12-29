# Shared sound rendering

Bloodsynth owns the `sound` package. Films and the editor use the same native Blood code for all 84 Foley and World voices. It depends only on `audio`, `audio.sfx` and `cinema`. Add `Dep { name: "sound", caps: [.Fs] }` to a workspace containing those packages. Blood requires that capability for the dependencies. These offline rendering functions have no system effects and do no file I/O. They allocate, so run them outside the audio callback.

```blood
let rain = sound.Cue { sound:"Driving rain", at:-2400, length:98400,
    surface:3, evolution:0.75, seed:17, gain_db:-11.0 }
let bell = sound.Cue { sound:"Tower bell", at:48000, length:48000,
    environment:5, evolution:1.0, seed:63, gain_db:-12.0 }
let solo = sound.render(bell) ?? return .None
let scene = sound.mix([move rain,move bell],96000) ?? return .None
```

Both results are `Option<audio.Buffer>` with interleaved stereo floats at 48 kHz. The caller owns the output. Solo includes the entire voice and ignores placement. Mix applies gain once in input order, preserving simultaneous contacts. It prints the half-open interval `[start,start+frames)` with a default start of zero. Negative frames support preroll. A Riser **ends** at its contact. Other voices start there. No limiter or normalization is applied.

## Limits and recordings

- Enumerate `0..sound.COUNT` with `name`, `kind`, `generated` and `world_voice`. See [World controls](../docs/World.md) for materials, motion and rooms.
- `valid(cue)` checks controls, link shape, signed anchors within ±1 trillion frames and length from 128 frames through 30 seconds. Mix accepts 1–512 cues and 1 frame through 120 seconds. Invalid inputs return `.None`.
- Use `render_with(cue,bank)` or `mix_with(cues,frames,start,bank)` for linked sounds. A bank borrows a slice of `sound.Recording { name, audio }` values. Each referenced key must resolve exactly once to finite 48 kHz stereo PCM from 2 frames through 60 seconds. Sample needs `body`, Kit impact needs `body` and `edge`, and World accepts an optional `body` with `blend`. Names are opaque keys. Supply decoded buffers, never paths to load.
- `layer(cue,bank)` returns pre-fader audio with the voice, room and fades applied. Studio uses its optional clock arguments for overlapping pages. `texture` and `finish` support preview and streamed recording processing.

## Editable projects

`studio.sound_sheet(cues,frames,start)` gives contacts stable IDs in input order. It enforces Studio limits, including sibling filenames, at least 128 frames and overlap for every cue. `studio.sound_events(sheet)` retains all sound controls and converts picture timestamps to signed 48 kHz frames. Keep sheet IDs, range, timeline strips and media with the original project. Use Studio paging for sheets or voices longer than the in-memory limits, up to two hours.

## Adding a voice

Append the name and increment `COUNT` in [cue.blood](cue.blood). Keep existing IDs stable. Route the new ID in [foley.blood](foley.blood) or [world.blood](world.blood) and check World membership, recording requirements and Studio sustain rules. Add seeded coverage to [render_tests.blood](render_tests.blood), run `blood test sound --engine native --release` and the Studio tests, then compare existing `foley quality` WAV hashes before accepting a change.

## Physical voices in 0.5

[Fracture, Footfall, Mechanism, Squall and Vocal tract](../docs/Physics-050.md) extend the generated catalog. The [source dispatcher](physical.blood) keeps the original event clock before World movement and acoustics. Pass the original seed and span to `layer` when paging. The new families implement their own Native contact. Setting a specific interaction adds a second physical response.

## Physical actions in 0.6

[Eleven actions](../docs/Physics-060.md) extend the catalog to 82 generated voices plus Sample and Kit impact. Select an action with the existing `sound` field. No project migration is necessary for existing voices.

## Motion and gestures in 0.11

`model_keys()` also enumerates 25 [procedural gesture models](../docs/Physics-0110.md). These use stable string keys and share the existing `MODEL_ID`. The 84 ordinal IDs remain unchanged.

```blood
let pass = sound.Cue { sound:"gesture.rotor-wash", length:240000,
    seed:61, distance_m:8.0, travel:0.85, gain_db:-10.0,
    motion:.Some(sound.Motion {speed_mps:14.0,offset_m: -35.0}) }
let solo = sound.render(pass) ?? return .None
```

For this straight path, `distance_m` is the perpendicular listener distance and `offset_m` is the signed initial position along the path. Negative offsets approach the listener. Positive offsets recede. The optional `motion` record drives propagation time, spatial attenuation, air filtering and bearing. Change the sign of `travel` to reverse stereo direction. With `doppler:false`, the recording retains its own pitch movement. A speed of zero with `obstruction_end:.Some(0.1)` can describe the listener hearing a stationary source as a door opens. Use `motion_advance(path,distance_m,frames)` for a later segment on the same arrival clock.

The optional `dc_filter:.Some(true)` applies a 16 Hz high-pass filter before spatial processing. Director enables it on newly composed field recordings and cuts. Older sheets omit both optional fields and retain their former processing.
