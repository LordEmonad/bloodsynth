# Find a sound and make it your own

**⇧⌘L → Models** opens 2,753 built-in choices. No account, external sound folder or first-run download is required. Try **door**, choose **Door shut** from Earshot, then press **Return**, **Space** and **V**. The second take has different timing. Click **+ Cues** and press **⌘1** to edit at the project playhead. Adding to an existing sheet preserves its other layers and supports Undo.

| Section | Choices | What you are choosing |
| --- | ---: | --- |
| Materials | 30 | Tunings for surfaces including wood, glass and steel |
| Objects | 1,832 | 32 named bodies and 1,800 simulated profiles for 1,100 numbered shapes |
| Interactions | 12 | Ways to excite or damp a body, including a double tap |
| Generators | 570 | Procedural actions, props, machines, synthesized effects and ambience |
| References | 309 | 692 spectral profiles derived from individual recordings. Each design can have several takes. |

This counts each selectable key once. It excludes arbitrary variations, local fits and the 82 earlier generated voices. The 1,800 numbered entries are material and shape combinations. They do not represent 1,800 individually recorded objects.

## Audition and edit

- **⌘F** searches names, source families and keys. The button beside the search box cycles through sections. Use the arrows and page buttons to browse. **L** loops. **V** advances the seed and **R** restores the default. Seed 41 selects the first reference recording, 42 the next. A new seed can change the synthesis even when there is one recording.
- The waveform shows relative amplitude. Change pitch, force, color and room. Use **WAV** for rendered sound or drag it into another app. **Save sheet** preserves the parameters in a cue sheet. **Blood code** exports an editable `strike()` function that uses the shared Bloodsynth `sound` and `audio` packages. Built-in choices refer to their stable model keys. Locally fitted functions include their measurements.
- **Fit WAV…** analyzes an isolated event from a mono or stereo WAV of up to 60 seconds. A ringing tap can yield a set of frequencies and decays. A short changing sound can yield eight frequency envelopes with moving peaks. The analysis focuses on the onset and up to 3.5 seconds. It cannot preserve every detail of a recording. The input file stays untouched. Unsaved fits leave the list when you close Library. Keep the sheet or add to Cues and save the project before leaving.
- **My files** returns to your existing library. Search, stars and collection labels are separate from the built-in bank.

## Direct locally

Try *a dog barking then a wooden door closing then ref.lock.key*. Each event gets an editable layer. A single name such as `ref.step.pebbles` also works. Request a specific model for reliable selection. Local matching understands a limited vocabulary and some word endings. Complicated scenes can still need manual placement.

In Explore, try `ref.step.pebbles` for close, heavier and roomier interpretations. The local evaluator measures the actual renders. The fit and ranking scores cannot decide whether an event sounds authentic to a listener.

## Use the Mac command line

Run these from an empty folder with a short WAV named `Tap.wav`. Output files must be new.

```sh
synth="$HOME/Applications/Bloodsynth.app/Contents/MacOS/Bloodsynth"
"$synth" sound models door references
"$synth" sound model ref.door.shut Door.json 42
"$synth" sound sheet Door.json Door.wav
"$synth" sound model object.impact-1-glass Glass.blood
"$synth" sound fit Tap.wav Tap.json
"$synth" sound fit Tap.wav Tap.blood
"$synth" director new "a dog barking then a wooden door closing" Doorway
"$synth" director explore ref.step.pebbles Ground --depth quick --passes 1
"$synth" sound verify-models > Levels.tsv
```

Use [project operations](Director-operations.md) to search, fit a project signal and change cues. Connected providers use the same controls. No model is needed to search, synthesize, fit or check a print.

## Where the sound comes from

[Physical models and analysis](Modal-070.md) include Phya adaptations and numerical data from ImpactMat. [Foley](Foley-070.md) covers 168 FoleyKit, 37 sfxwright and four SFX Forge designs. [Procedural ports](Plink-070.md) cover 251 plinkfx, 23 STK Shakers, 16 engine and 13 chip designs. [Glorb](Glorb-070.md) contributes 58 effects.

The [pinned Earshot collection](https://github.com/Leonxlnx/earshot/tree/613c86743cc912c1dbbbf7a8c54ac472184b5b05/earshot/data/resyn) credits the recordings as CC0. The offline Blood converter reads the numerical arrays and encodes 56 band levels, four short energy measurements and eight carrier offsets per 8 ms frame. The native renderer synthesizes noise and tonal content from these numbers. This loses phase, fine transients and some vocal detail. No reference WAV or upstream interpreter ships in the app.

The Mac bundle carries source notices and individual recording credits in `Contents/Resources/Licenses/Library`. The source tree keeps them under `docs/licenses/library`. The wider research index includes overlap, variations, music and unported algorithms. Only reviewed adaptations are enabled here.
