# Build a sound from individual gestures

A bark, a scrape and a door latch can be useful on their own. A cut is an editable instrument made from a measured interval of a recording already in the [field collection](Field-080.md). It can be played without the source WAV. The complete recording remains available under its original key.

## Listen first

From the repository root, render these examples into fresh files. Use a comfortable level.

```sh
target/bloodsynth sound model field.a.dog-bark-236967 Both.wav
target/bloodsynth sound model cut.236967.1 First.wav
target/bloodsynth sound model cut.236967.2 Second.wav
target/bloodsynth sound model cut.236967.2 Second.blood
```

The two barks have different attacks. In a scene, place them several steps apart, automate their distance separately and leave enough time for the room to decay. Try `cut.249921.1` for the crunch of one gravel contact or `cut.466545.1` for a continuous stream of water.

The middle number in `cut.236967.2` identifies Freesound recording 236967. The last number selects the second retained interval in time order. Keep the source and compilation credits from the field collection with derived material. All existing provenance limits still apply.

## What the collection adds

The library makes 14,718 intervals available from 4,397 of the existing 5,854 recorded performances. Those intervals cover about 2 hours 16 minutes of existing audio. They add no independent recordings. The index is about 998 KiB of Blood source. It points into the original coefficients without duplicating the bank.

| Role | Count | What the detector found |
| --- | ---: | --- |
| Hit | 7,103 | Energy peaked within roughly 96 milliseconds of the start. |
| Gesture | 6,291 | A distinct event with a later energy peak. |
| Tail | 858 | An audible, diminishing section after a louder event. |
| Texture | 466 | A sustained region of relatively consistent energy. |

Roles are acoustic descriptions. A hit can be a bark, and a gesture can include both heel and toe. A tail can contain room noise or another quieter action. The tonal hints low, mid and bright estimate the energy of fast sample changes. They do not identify the exact resonant frequencies. Listen before choosing a cut, especially for an animal, a complex action or a particular number of impacts.

## What runs in Blood

The analysis works in 256-frame hops, about 5.33 milliseconds at 48 kHz. It smooths local energy and searches for valleys between strong peaks. It checks minimum duration, edge levels, relative peak, DC bias and short incidental noises. A separate pass on sustained material looks for decays or a steady section. Each retained source interval is half-open. No two selected intervals from a parent overlap. The reconstruction windows around a boundary can share transform data.

The packer excludes duplicate coefficient ranges and repeated coarse energy and tone signatures within each duration bin. Those checks cannot catch every perceptually similar sound. Quiet events get a bounded lift of up to six times their original amplitude. Each cut has a smooth onset and release at its actual playback boundaries. Changing pitch changes speed. Lower pitches may need a longer cue to finish.

The shared sound package resolves `cut9_info` and `cut9_for` through ID buckets. Rendering decodes just the required transform windows. Exported instruments can use `cut9_play` with those coefficients, the original interval length and the measured lift. The export uses the same renderer as the application.

## Reproduction and limits

Use the private ingest directory containing the original `bank.tsv`, `record/wav` and `archive/wav`. Supply the absolute path to the sound package and an empty output directory to each tool. Neither tool needs network access.

1. Compile `tools/cut9.blood` as `tool.main` with the local audio package. It verifies the original WAV and coefficient digests and writes `Cuts.tsv` and `cut9_index.blood`. The table records the key, parent, first frame, frame count, relative peak frame, role, tone, linear lift and coefficient digest.
2. Build with the generated index in the shared sound package. Compile `tools/cut9verify.blood` as `instrument.main` with sound and audio. It checks the selected intervals against the prepared reference samples and writes `Quality.tsv`. Optional cut keys following the paths request individual WAVs for review.
For the 0.10 expansion, run the cut generator with a third argument of `extended` on the extra bank. Keep both indexes in the verification copy of the sound package. Concatenate the old and new bank manifests in that order and make both groups of prepared references available at their relative paths. The verification tool reads the field8 and field10 blocks separately and checks duplicate render hashes across both sets.

3. Run `blood test --engine native --release sound/cut9_tests.blood` and `target/bloodsynth sound verify-models`. Use the same library in the second host.

The offline verifier replayed all 14,718 intervals through the portable cut renderer at seed 41 and 0 dB cue gain. All WAV hashes were distinct. Observed peaks ranged from 0.2354 to 0.7542 of full scale. Interior waveform SNR averaged 34.26 dB, with a minimum of 30.22 dB. Comparison applied the same lift to the prepared reference and excluded the 96-frame entry and 576-frame exit ramps. This measures reconstruction accuracy under those settings. It does not measure event identity or creative quality.

The listening review sampled individual barks, gravel, water, metal, a wooden door and other examples. Tighter checks removed incidental sounds and some false decays. The remaining cuts have not all been reviewed by ear. Multi-action recordings may still have extra contacts, and room texture can survive even a very short cut.
