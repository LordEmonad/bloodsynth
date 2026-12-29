# Panels, room tails and blind listening · 0.3.0

## Try it in the editor

Start with [Crossing](../fixtures/Director/Crossing.json) in **⌘0 → Open plan**. This twelve-second scene uses a slower, less forceful walk, a leftward pan, more sole drag and a longer rain fade than Panel. The preview is the Finish signal. On a mono listening pass the closer steps read more clearly during the approach. The quieter ones blend into the rain. They still have a percussive quality. The full stereo Finish print matched Bloodshot byte for byte and passed strict analysis at −18.00 LUFS and −5.31 dBTP. This alternate mix preserves the original Panel fixture and its warning results.

Press **⌘5**, choose Local, and try “Rain on a window pane in an atrium.” After accepting the proposal, open **⌘1** and choose the rain layer. Cycle the controls with **M**. In Material, change **Surface** to Sheet metal, then back to Window pane. In World, change **Environment** to Booth. Listen for the close droplets, then for the sound behind them. Adjust Wetness to shorten the panel ring. For footfalls, try “Footsteps on boards in an atrium.” Increase Roughness to bring up the sole drag.

The [World guide](World.md) has the full control table. Project Director can use `cue.set` with the values below. The same fields work in [Bloodshot](Shared-audio.md) cue sheets and signed events.

For a complete edit, open [Panel](../fixtures/Director/Panel.json) in Project Director on a disposable example. The 12-second plan fades in rain after 1.5 seconds, moves it across the stereo field and softens the upper frequencies during the middle of the scene. Steps enter at frame 113,000. Compare the rain alone with the two-layer mix. Finish is set to −18 LUFS.

| Control | Value | Response |
| --- | --- | --- |
| Surface | 13 Sheet metal | A low flexible sheet with a longer inharmonic ring |
| Surface | 14 Window pane | A stiffer pane with a higher resonance |
| Surface | 15 Boards | Unequal spans and a shorter wooden response |
| Environment | 8 Atrium | Eight early paths, a long diffuse return and extra scattering |
| Environment | 9 Booth | Shorter paths and stronger high-frequency absorption |

These are synthetic models. The [panel](../sound/world_panels.blood) has twelve possible bending modes. Position determines which ones a strike excites. A new strike drives the modes already in motion. Very high modes are omitted. Drips cluster as the surface gets wet. Each [footfall](../sound/world_walk.blood) uses an absolute step number, so seeking does not restart the gait. The [rooms](../sound/world_room.blood) use fractional delays and eight feedback paths with frequency-dependent loss. Reflections follow the direct arrival. A short cue still cuts off its own tail.

Existing IDs keep their render paths. A project using new IDs needs a build that recognizes them. The work runs offline or while preparing a preview, outside the device callback.

## Compare by ear

Run the following from a source build, choosing a fresh folder for each pack.

```sh
target/bloodsynth foley compare target/Pairs
target/bloodsynth foley compare target/Repeat 41
```

Play A and B for each numbered pair at a comfortable fixed volume. Write down A, B or tie and the audible reason before opening **Reveal.json** or **Sources**. A fresh draw sets the source seed and assigns the order separately for each pair. Passing a seed reproduces that draw in the same build. The key includes the original cue controls, the monitoring gain, measured level and WAV digest. The Sources folder contains editable sheets at their original level.

Each WAV is 3.6 seconds of stereo 48 kHz float PCM. Each partner receives one constant gain. The [comparison command](../app/foley_compare.blood) rechecks loudness after adjustment, allowing at most 0.1 LU difference per pair and reserving about 2 dB or more of true-peak headroom. Matching integrated loudness reduces level bias. A listener may still perceive unequal volume when a sound has a sharp attack or a longer ring.

## Development listening

These were informal AI listening passes with the answer keys hidden. Monitoring included a 24 kHz mono downmix and 48 kHz PCM excerpts. No human votes or calibrated listening tests have been collected. The pairs compare two settings in the same engine. They cannot establish an advantage over field recordings or another instrument.

| First draw, seed `10594662963539339650` | Preference and reason after reveal |
| --- | --- |
| Rain | B, Window pane. Individual near drops stood out over the continuous bed. |
| Bounce | A, Sheet metal. The impacts sounded more separate. The Steel setting had a strong bell-like pitch. |
| Hall | B, the original Hall. The tail sounded smoother and a little more open than the first Atrium. |
| Footsteps | B, Boards, for weight variation. Both still sounded like pitched blocks. |
| Close | A, Booth, for a tighter knock. Cabin left a longer return. |

That feedback changed two sounds. The atrium gained extra scattering on the late field. A separate heel, load and sole movement replaced the repeated board strikes. In the next draw (`944385161706280435`), A was preferred for both the more diffuse Atrium and the more convincing Boards. The difference between rooms was subtle. Each step still had a distracting third attack. The original Wood clip in this draw also triggered one automated abrupt-step flag.

Replacing the lift impulse with continuous scuff and softening the toe reduced the stutter. In the third draw (`8298996963551675315`), A sounded like a tighter, dry impact and B like a pitched block. The revised footfalls remain percussive. It is still hard to identify the shoe or flooring by ear. The first two draws used intermediate models. Only the third draw reproduces the final audio.

## Measured checks

- The isolated sound branch passed 18 focused native tests in both profiles. The [gesture sweep](../studio/world_detail_tests.blood) covers 105 surface and gesture combinations. [Response checks](../sound/world_response_tests.blood) cover quiet linked input, edge positions, seeded replay, room decay, water damping and a mid-stride seek.
- The build 17 executable and the changed standalone build produced identical `foley quality` reports for seeds 41 and 151. All 148 legacy cases repeated. The earlier Hearth transient warning at 151 remains. At seed 41, all five original comparison sheets produced byte-identical raw WAVs in both builds.
- In the seed 41 and 151 comparison packs, all ten pairs matched within 0.001 LU. The largest true peak was −3.29 dBTP. The 10 seed 41 files showed no detected clicks or clipped samples.
- Local Director made a 5.8 second walk on Boards in an Atrium at seed 41 and 9.4 seconds of Window pane rain in a Booth at seed 151. With zero refinement passes, the raw prints measured −34.49 and −33.45 LUFS respectively. Both decoded as 48 kHz stereo float WAVs, with no clipped samples or detected clicks. Informal playback revealed the onset of individual splashes and the remaining percussive quality of the walk.

## Cross-application project checks

The combined Mac build passed its eight native integration tests. At seeds 41 and 151 the standalone and combined builds produced identical voice lists, quality reports, all 20 comparison WAVs, all 20 editable comparison sheets and both answer keys.

Bloodsynth and the optional Bloodshot project renderer produced byte-identical stereo WAVs from the saved Panel scene for Cues, Layer 0 and Finish. The Cues signal also matched the preview saved with the project. The gain curve kept all 72,000 initial frames of Layer 0 silent. Resetting only that layer’s gain automation to a flat 0.5 brought its peak over that interval to −38.86 dBFS, with another exact match across builds. The Finish file measured −18.14 LUFS and −1.60 dBTP.

The strict analyzer flagged a change in the quiet high-frequency floor at 2.5 seconds (+6.23 dB) and 11.8 seconds (−17.10 dB) during the rain rise and fade. The print has zero detected clicks or clipped samples. The changes sound like movement in the rain bed. The strict check remains failed for this example. The analyzer compares quiet windows that can be separated by louder events.

The two renderers also produced the same 720-second, 34,560,000-frame Finish WAV from a revised Breakwater session. The full file decoded successfully. This checks the offline path with saved automation and effects.

To repeat the short check on this Mac from the Bloodsynth root, use the Mac source wrapper `bs` in the Bloodshot environment with `BLOODSYNTH_ROOT` set to this repository. Choose fresh paths.

```sh
target/bloodsynth project example target/PanelBase.bloodstudio
target/bloodsynth director project run target/PanelBase.bloodstudio target/Panel --plan fixtures/Director/Panel.json
target/bloodsynth sound print target/Panel/1/Project.bloodstudio layer target/Pane.wav 0
bs sound print "$PWD/target/Panel/1/Project.bloodstudio" layer "$PWD/target/Pane-film.wav" 0
cmp target/Pane.wav target/Pane-film.wav
```

The field review for BS-X.47 remains open. The next useful evidence is a blinded comparison with listeners on their own monitoring chains, recording preferences separately from these measurements.
