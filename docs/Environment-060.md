# A repeatable space and an acoustic target

Director Explore can start with two independent choices. A **space** describes where the performance happens. A **fingerprint** describes characteristics of a sound you want to approach. You can use either alone, or reuse a space across different sounds for a consistent location. The measurements and synthesis run locally without a microphone or model.

## Try a steel gate

In a fresh working directory with your own isolated `Gate.wav`, use the private app executable or point `b` at a source build. Choose fresh output names to protect existing files.

```sh
b="$HOME/Applications/Bloodsynth.app/Contents/MacOS/Bloodsynth"
"$b" director space "A tiled corridor through a closed door" > Corridor.json
"$b" director capture Gate.wav > Gate.json
"$b" director explore "A steel gate closing in 3 seconds. Hit at 1.4 seconds." Trial \
  --family machine --intent realistic --space Corridor.json --fit Gate.wav --passes 8
```

Play the three `Trial/Take-*/Take.wav` files. Open the corresponding `Cues.json` and compare the first contact, the mechanical lead-in and any `acoustic-return-` layers. Read `Review.json` for measured fit, room assumptions and objections. The first contact should remain at sample 67,200. To compare an open doorway, set `portal` to 0.85 in another copy of the same space, hold the seed fixed and choose another destination.

`--fit` measures the WAV directly. For `director project run`, the equivalent reusable inputs for a `director.explore` operation are `--space Corridor.json --fingerprint Gate.json`. In a project plan, `inspect.resonance` measures a signal and writes a small JSON report. An Explore step can take `setup.match_signal` for a fresh local measurement or a `setup.fingerprint` object from an earlier measurement. `setup.space` accepts the named geometry fields. The fingerprint holds only numbers. It contains no source path, recording or account data. An explicitly connected workflow can share numerical controls and measurements with the selected provider. The three local commands above require no connection.

## Space controls

The thirteen values of the space appear in the order below. All values must be finite. Edit the named JSON fields if you want an exact geometry. The text preset uses familiar location phrases and falls back to a 6 × 9 × 3.2 metre room for an unfamiliar description in `director space`.

| Fields in order | Units and meaning |
|---|---|
| `width`, `depth`, `height` | Each 1–100 m for the listener's rectangular room |
| `source_x`, `source_y` | 0–1 across and along the source's room |
| `listener_x`, `listener_y` | 0–1 across and along the listener's room |
| `absorb_low`, `absorb_high` | 0–1 effective energy absorption for bass and treble. Try 0.08 and 0.14 for hard surfaces, 0.31 and 0.86 for heavy drapes |
| `obstruction` | 0–1 extra blockage along the direct path |
| `portal` | 0–1 central opening as a fraction of the common wall width. A closed partition still leaks some sound |
| `adjacent` | 0 for a single room, or up to 100 m of connected room depth beyond the partition |
| `travel` | −1 to +1 leftward to rightward movement. Zero leaves any existing travel in place |

The listener and source sit at a common elevation of 1.42 m, capped at 46% of the height. A straight ray that misses the opening bends through the nearest edge, adding distance and shadow. A pre-existing cue distance above one metre takes precedence for direct attenuation. Geometry still supplies relative delays. From six first-order wall, floor and ceiling images, up to two distinct returns duplicate the main contact's excitation. Each arrives later by its extra travel at 343 m/s rounded to a signed 48 kHz timeline. Images closer than 1 ms to an existing arrival, too quiet, outside the timeline or over the cue budget can be skipped. Mute or edit a return independently after generation.

The two absorption bands determine a Sabine-style decay estimate, return level and reflected brightness. The shared engine receives ordinary distance, pan, travel, obstruction, gain, colour and room controls. Its late field uses a blended estimate. The reported low and high times predict the room response. Actual tail lengths depend on the voice and cue duration. Movement uses the voice's travel control with a fixed initial path calculation. This approximation leaves out continuous ray tracing, diffraction, individual surface materials, measured impulse responses and full three-dimensional tracking. Loudness matching can compensate distance attenuation, so compare tone and timing as well as level.

## Reading the fit

The CLI accepts supported recordings up to 60 seconds and converts to 48 kHz stereo. Allow at least 10 ms. Empty, silent, predominantly DC or nonfinite inputs fail. For an isolated strike, keep enough of the decay to hear the room. For steps, include several complete strides. A busy recording can make a secondary event look like part of the source.

The twelve numeric controls follow this order.

| Fields | Measurement |
|---|---|
| `mode_hz`, `second_hz`, `strength` | Strongest two separated spectral peaks and first peak energy share. Zero frequency means no qualifying peak |
| `attack_ms`, `decay_ms`, `onset_ms` | First rise to peak, span to a sustained 20 dB drop or next event or file end, and first rise time |
| `gap_ms`, `events` | Median time between distinct energy rises and the rise count. No gap is reported for a single rise |
| `centroid_hz`, `noise`, `width`, `confidence` | Spectral centre, octave-weighted flatness, side-energy amplitude ratio and heuristic confidence. The last three run from 0 to 1 |

Analysis uses 5 ms energy bins and up to twelve energy-weighted 4,096-sample windows. Left and right channel powers are combined so opposite-polarity material remains measurable. The spectrum includes source harmonics, the room, the recording chain and any background. A peak alone cannot identify the object or establish the fundamental. Decay span describes the first event. It cannot establish room RT60.

Director estimates cadence, pitch, colour, roughness, force, fade, room and spread where relevant. It keeps unguided draft options, renders candidates and measures the result. A `physical_match` near zero means the measured features agree. The score runs to ten, and leading silence is deliberately excluded to preserve picture sync. Other objectives such as clipping, timing and performance can outweigh this term. Listen for different gestures, secondary events and synthetic colour even when the fit looks good.

## Local checks

The seven Blood tests in [environment060_tests.blood](../studio/environment060_tests.blood) cover onset, spectral and decay recovery, opposite-polarity stereo, malformed input, geometric delays, signed sync, portal attenuation, room absorption, editable save and replay, five voice families, and gain and excitation tracking during search. The analytic fixture contains two synthetic strikes at 100 and 600 ms with 500 and 1,300 Hz modes. On the development build the recovered frequencies were within 4 Hz and the first decay span fell between 95 and 115 ms.

The private 0.6.0 gamma build included delivery warnings in the ranking. The following comparison used synthetic 2-second reference takes at seed 985 with two passes. A second run used seed 41 and eight passes, once without a fit and once with the reference WAV as `--fit`. Each used realistic intent, six drafts and no explicit space. The same fingerprint distance was remeasured from each first-ranked exported WAV.

| Brief | Without fit | With fit |
|---|---:|---:|
| A cracking steel plate in 2 seconds. Hit at 0.4 seconds. | 2.51 | 0.90 |
| Boots walking on boards in 2 seconds. | 2.26 | 0.43 |
| A steel door closing in 2 seconds. Hit at 0.77 seconds. | 3.56 | 2.49 |
| Heavy downpour on metal in 2 seconds. | 0.66 | 0.53 |
| A creature howling in 2 seconds. Hit at 0.45 seconds. | 2.60 | 2.29 |

These are five generated examples scored by the same metric used in search. They do not establish real-recording accuracy or listener preference. In a mono audition, the fitted steps kept a similar rhythm and the rain retained a close texture. The machine acquired a pitched sweep, the plate had an extra small impact and the howl had a second short call with a whistle-like tone. Fit remains a starting point for listening.

### A shared corridor

The same build rendered the three-second gate example and “Boots walking on wooden boards in 3 seconds. Hit at 0.75 seconds.” using the door and step reference WAVs from the table. Both used seed 41 and eight passes. Only the `portal` setting changed between the two space files.

| Opening | First two return offsets | Gate loudness | Boots loudness |
|---|---|---:|---:|
| 3.5% | +48 and +567 frames | −23.5 LUFS | −29.2 LUFS |
| 90% | +567 and +2,194 frames | −23.1 LUFS | −22.9 LUFS |

The first two ranked takes retained their direct arrivals at frame 67,200 for the gate and 36,000 for the boots and used the same return offsets in each space. At 3.5% the gate path covered 22.635 m. Returns stayed 10.69 and 11.89 dB below the direct layer even after the search raised the direct gain to +6 dB. The loudness figures describe the first-ranked takes. The nearly closed door audibly dulled the boot impacts. Independent searches can pick different arrangements, so the loudness difference includes both the space and the ranking decision.
