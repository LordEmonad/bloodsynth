# Eight short sound design projects

Run these commands from a built checkout. Pick a new directory under an existing parent. The first command writes about 22 MiB. The second regenerates the factory set in memory and compares every expected file byte for byte. Both run offline and leave output devices closed.

```sh
target/bloodsynth lessons target/Lessons
target/bloodsynth lessons verify target/Lessons
```

The six scenes after the chair and the plate follow a night porter into a coastal pumping station. All sources are original, deterministic Blood effects. They use mathematical models of contact, moving air and ringing bodies. There are no field recordings, voice performances, third-party libraries or music in this pack. The original lesson generator uses Bloodsynth’s MIT license.

## Make a revision

Each folder contains a brief, an editable source recipe, a stereo 48 kHz float source, the neutral `start.json` patch, a finished `design.json` Shape patch, an expected `reference.wav` and a cue sheet. `cues.json` records sample indices, frame counts and BLAKE3 hashes of both WAV files. Samples start at zero. Ranges exclude the ending frame.

1. Read `brief.md` and examine the markers. Compare the dry source and reference with the same monitor gain.
2. Copy the recipe to change the source performance. Move `cue` within its stated limits. `force` is in [0.15, 1]. The integer noise seed is in [1, 2147483646]. The plate uses a deterministic contact path independent of the noise seed.
3. Change a copy of `design.json` for a treatment revision. Rendering a recipe rebuilds the factory patch. Keep custom edits separate.
4. Compare the pin with the draft. In the chair exercise the pin is an earlier creature reply. In the other projects the pin is the source. `delta` subtracts the pin from the draft. `match-a` and `match-b` reduce the louder side for a matched RMS comparison.

```sh
target/bloodsynth lessons render target/Lessons/07-door/recipe.json target/DoorEdit
target/bloodsynth shape render target/DoorEdit/design.json target/DoorEdit/source.wav target/Revision.wav
target/bloodsynth shape render target/DoorEdit/design.json target/DoorEdit/source.wav target/Room.wav delta
target/bloodsynth print target/Lessons/02-plate/plate.bloodtake Fold target/Metal.wav --rig -0.46 0.57 0.17 0.45 0.69
```

## Listening prompts

| Project | What to change | What to preserve |
| --- | --- | --- |
| 01 · Chair | Turn the same squeak into a wheel, a glassy patch and a questioning creature with `wheel.json`, `glass.json` and `design.json`. Try another answer. | First 60,000 frames cancel in `difference.wav`. |
| 02 · Plate | Advance the second rim strike in `plate.bloodtake` by one frame at 24 fps. | First contact, Fold surface and pickup. |
| 03 · Station | Narrow the perceived interruption of the synthetic exterior call. Compare the residual in `difference.wav`. | Uneven bearing under the call. |
| 04 · Footsteps | Delay heel three from 74,880 to 83,520. | Cloth at 57,600 and the two earlier steps. |
| 05 · Selector | Soften the hard stop. Check it in mono. | Nine accelerating mechanical detents. |
| 06 · Intercom | Move the reply behind a grille. Try `speaker.json` on a separate authorized speech file. | The brief inhalation. The supplied source is nonverbal. |
| 07 · Door | Change cue 81,600 to 69,600 for six frames earlier at 24 fps. | Hand contact at 9,600. Add `source.wav` and `return.wav` from frame zero with silence after the source ends to recover the mix. |
| 08 · Silence | Extend the gap by editing the first zero of the stroke. | The original reference has zero on both channels over [60,000, 79,200). |

## Recovery and scope

Each member is published under a new name. A failed run may leave a partial directory. Keep it for inspection and retry under a new name. The root `projects.json` is written last. Verification reads only fixed, size-bounded factory paths and ignores additional files. Use the original renderer to check a pack. Changes to the DSP, serialization or host math may change reference bytes.

These are editable source and patch exercises. The cue sheets describe the exercise timeline. They do not contain a film or a multitrack session. Automated tests check timing, exact silence, preserved samples and mix reconstruction. Listening and independent revisions still require people.
