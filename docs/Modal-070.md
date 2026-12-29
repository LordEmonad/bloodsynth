# Physical sounds and local WAV analysis in 0.7.0

In **Models**, compare `object.glass`, `action.damp` and `action.double-tap`. Listen for the same resonances after the first strike. The damped version loses energy when a finger touches the glass at 100 ms. The double tap introduces a weaker second hit 240 ms in. Change **Pitch** and **Color**, try **Next take**, then add the result to **Cues** or save a sheet.

For your own sound, use **Fit WAV…** on an isolated tap, rustle or short action. A clean attack and a quiet tail help. The fit runs locally in Blood. A saved sheet carries the numerical recipe, so it can render again with the source WAV offline. The seed gives reproducible variations. Keep the recording for comparison.

## Command line

These examples assume an installed 0.7.0 app, an input named `Tap.wav` and new output names.

```sh
app="$HOME/Applications/Bloodsynth.app/Contents/MacOS/Bloodsynth"
"$app" sound models glass objects
"$app" sound model object.impact-1-glass Glass.wav 41
"$app" sound model object.impact-1 Plastic.wav 41
"$app" sound fit Tap.wav Tap.json 41
"$app" sound sheet Tap.json Rebuilt.wav
"$app" sound fit Tap.wav Tap.blood 41
```

A generated Blood function uses the Bloodsynth `sound` and `audio` packages. The output JSON is editable. Change one field at a time and render to a new file. A model key requires neither a recording slot nor external media.

## What the analyzer hears

The app accepts a supported mono or stereo WAV up to 60 seconds and converts to 48 kHz. `sound.modal7_fit` takes interleaved 48 kHz stereo. The lower-level input limit is 120 seconds. It checks for invalid values, removes the channel mean and takes the channel with the highest sample peak, which avoids losing an impact if the channels have opposite polarity. It starts at the first substantial attack. Leave at least 16 ms of signal after that point.

- **Captured resonance** uses a long spectral window to separate nearby tones and shorter ones to recover rapidly decaying upper frequencies. Up to 12 modes carry frequency, starting phase, relative level and decay. A residual estimate supplies the short noise burst at contact. The fit looks at up to 512 ms from onset. Larger score values indicate a greater concentration of energy in tonal peaks across the windows. A decay of 492 ms means the amplitude drops to about 37% in that time.
- **Captured texture** handles weakly tonal contacts and some rapidly changing sounds. It stores eight bands of energy over time, optionally tracking two moving narrow peaks. The renderer creates fresh phases from the seed, overlaps short spectra and preserves gaps between impacts. Each analysis step represents about 11–53 ms. Capture ends at the earlier of 3.5 seconds after onset and the end of the active sound.

The score measures tonality. It cannot identify a material or predict whether a listener will prefer the result. A low score may be appropriate for gravel or thunder. Overlapping sources, long sequences, tiny clinks and vocal sounds can lose detail. The fit preserves a mono character, so recreate position and room separately. The analyzer rejects silence and nonfinite input.

`fit.1.` identifies a resonance key with bounded decimal mode parameters. `fit.2.` identifies a texture key with a bounded alphanumeric table. Both stay under 1,024 bytes and contain no filename, audio samples or executable code. They are portable across projects using this engine. A model can still carry recognizable information about the source. Treat it as private when the recording is private.

## Sound controls

The physical collection contributes 1,874 playable keys. There are 30 materials, 32 named objects, 1,800 numerical object profiles and 12 actions. The profiles describe 1,100 different source shapes. The additional 700 rows capture changes to the first 100 shapes in seven other materials. These counts exclude user fits, seed changes and control settings.

| Cue field | Value and effect |
| --- | --- |
| `surface` | 0 retains the native material. 1 Wood, 2 Stone, 3 Glass, 4 Steel, 5 Cloth, 6 Ceramic, 7 Ice, 8 Leather, 9 Earth, 10 Gravel, 11 Snow, 12 Water, 13 Sheet metal, 14 Window pane, 15 Boards. |
| `interaction` | 0 retains the native gesture. 1 Strike, 2 Bounce, 3 Roll, 4 Scrape, 5 Break, 6 Footsteps. |
| `pitch` and `scale` | Both default to 0.5. Higher pitch raises frequencies. Larger scale lowers frequencies and slows the decay of ringing modes. |
| `force` and `roughness` | Force changes energy and influences repeated contacts. Roughness affects the noisy component and friction. |
| `color` and `wetness` | Color balances higher and lower frequencies. Wetness darkens the response, damps modes and reduces bounce. |
| `seed` and `pan` | A new seed changes contact details and texture. Pan ranges from −1 at left to +1 at right. |

A surface change adjusts the material response of the existing profile. Frequencies scale by the square root of the new-to-original material tuning ratio. Decay times use the corresponding ratio of material ring times. User fits keep their measured tuning at surface 0 and use glass as the neutral reference for changes. Texture fits shift the frequency bands and change the balance of highs. These are relative sound design settings. They do not solve a new finite-element simulation.

Alongside the 15 named surfaces, `material.` keys offer `oak`, `pine`, `maple`, `brass`, `bronze`, `rubber`, `plastic`, `copper`, `aluminium`, `polycarbonate`, `concrete`, `tin`, `brick`, `iron` and `cork`. Select them by key and leave `surface` at 0. For a surface with spaces the keys are `material.sheet-metal` and `material.window`.

The `action.` keys are `strike`, `bounce`, `roll`, `scrape`, `break`, `steps`, `damp`, `double-tap`, `rattle`, `drag`, `knock` and `scatter`. Each supplies a starting object and a contact pattern. Roll and scrape layer many short contacts. Some settings can sound mechanical.

## Source and conversion

- `object.glass` adapts the eight modes in the earlier Blood crystal experiment. The reference was the high-quality preview of [Wine glass clink.wav by lmr9](https://freesound.org/people/lmr9/sounds/178177/), released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The model preserves the closely spaced frequencies that cause the shimmer.
- Thirteen named objects adapt [Dylan Menzies’ Phya demo modal tables](https://github.com/dylanmenzies/phya-code/tree/f856b9e6450fc245492142316d6c2a15a84b8b23/phya/demos/resource) under the [zlib notice](licenses/library/Phya.md). The conversion applies the per-file scales, removes frequencies outside 40–18,000 Hz and gains below 0.004, converts positive damping rates to decay times and keeps up to 18 strongest modes per table. It rounds frequencies to 0.1 Hz and bounds decay times to 2–4,000 ms. The Blood renderer supplies its own contact excitation.
- [ImpactMat](licenses/library/ImpactMat.md) contributes 34,121 simulated frequencies under CC BY 4.0. The app uses the frequency labels alone. Bloodsynth estimates amplitudes and damping independently. Material, rounded lowest frequency and source number identify a row in the browser. A number describes a source shape, so avoid inferring an object name from it.

| ImpactMat key | Source ID | Native material |
| --- | --- | --- |
| `object.impact-N` | 1–1,100 | Plastic |
| `object.impact-N-ceramic` | 1–100 | Ceramic |
| `object.impact-N-glass` | 1–100 | Glass |
| `object.impact-N-wood` | 1–100 | Wood |
| `object.impact-N-iron` | 1–100 | Iron |
| `object.impact-N-polycarbonate` | 1–100 | Polycarbonate |
| `object.impact-N-steel` | 1–100 | Steel |
| `object.impact-N-tin` | 1–100 | Tin |

For maintainers, `sound.modal7_frequencies` accepts the pinned archive layout or its final 422 bytes. It verifies the target member, little-endian float array header, decoded size, CRC and bounds. It retains values from 36 Hz to below the 20 kHz ceiling, quantizes them in tenths of a hertz, sorts and removes duplicates. The table uses rows 1–1,100 for plastic and then blocks of 100 in the order above. Each stored row must be unique and contain 2–20 frequencies. Two conversions of the same 1,800 archive suffixes produced identical Blood source. Playback needs no archives or network.

## Checks and listening

The isolated native tests check parameter recovery, channel polarity, invalid inputs, malformed keys, CRC errors, duplicate keys, sorted frequency rows, audible finite output, seed behavior and agreement between short pages and a continuous render. They exercise the dry 48 kHz functions. The final app can add gain, fades, motion and room response.

With seed 41 and default dry controls, the new automatic fit of the crystal preview found a 912.4 Hz lead, 492 ms decay, 12 modes and a tonal score of 96/100. The recording and reconstruction were each 3.474 seconds long.

| Window | Preview RMS, dBFS | Dry fit RMS, dBFS |
| --- | ---: | ---: |
| First 10 ms | −16.23 | −16.25 |
| 20–200 ms | −27.50 | −28.03 |
| Entire clip | −36.39 | −36.87 |

In a second check, the inputs were six **rendered Earshot models**. The gravel example kept both contacts and the pause between them. The door retained its sequence of thumps. Thunder and the dog bark were recognizable. The short glass clink sounded thinner and the meow more hollow. The original resonance-only approach had turned the gravel into a single bell-like strike. These are informal listening observations. Similar RMS levels alone do not establish realism.

The 0.7.0 development CLI also fit the crystal preview and `ref.step.pebbles` to three outputs each. After moving both disposable source WAVs offline, the saved JSON sheets rendered to exactly the same float samples as the direct WAVs. Their WAV headers differed. Both exported Blood functions compiled against the shared sound package and reproduced the direct samples bit for bit with the default controls. Rendering with seed 72, force 0.9 and pitch 0.62 produced a different variation in each case.
