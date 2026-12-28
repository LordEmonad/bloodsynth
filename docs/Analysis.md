# Analyze a sound

`analyze` reads a stereo WAV without starting a device. It prints one JSON object to standard output. To try it on a generated plate strike, run the following in a fresh output directory under the repository root.

```sh
target/bloodsynth print fixtures/crossing.json Bloom target/plate.wav
target/bloodsynth analyze target/plate.wav --section attack 0 0.25 --section decay 0.25 1.5 --at 0.12 --spectrogram target/plate.png > target/plate.json
target/bloodsynth analyze target/plate.wav --fps 24000 1001 --f0 220 --chord 0,4,7
target/bloodsynth analyze target/plate.wav --loop --seam target/join.png
```

## Read the result

- **QA.** The whole-file report includes gated integrated loudness, momentary maximum, true peak, loudness range, samples over the clip threshold, click steps, signed DC per channel, stereo correlation, low-frequency side level, edge levels and changes in quiet high-frequency noise. The default gate requests −24 to −12 LUFS, at most −1 dBTP and zero clips. Use `--lufs -26 -22 --ceiling -2` for another target. The [QA thresholds](../pkg/cinema/qa.blood) also screen for hard starts and stops. An intentional cut can use `--allow-in` or `--allow-out`.
- **Loop.** The seam report includes the wrap step on each channel, slope difference, head and tail levels and a suggested overlap in stereo frames. `--loop` replaces the hard-cut tests with cyclic checks. The top-level verdict then requires both the QA wrap threshold and the separate slope and level check. The optional seam PNG shows 20 ms either side of the join.
- **Sections.** Repeat `--section NAME START_S END_S` for up to 32 unique labels. Times in seconds round to native sample boundaries. The end is exclusive. Without marks the report covers the whole clip. Each span includes stereo levels, correlation, ten octave energies, click count and 12 normalized chroma bins from C through B. Use `--chord 0,4,7` to test the share of energy near C, E and G. A rogue index of 12 means no outlying energy was measured.
- **Spectral details.** By default the snapshot centers on the strongest absolute sample. `--at SECONDS` changes the center. The 4096-point stereo Hann spectrum preserves opposite-polarity energy. Its 64 logarithmic bands contain mean-square power. The ranked peaks use local three-bin levels. The envelope has 4 ms attack and 65 ms release. The spectral snapshot and follower clamp overloads to full scale. QA uses the original levels.
- **Partials.** The higher-energy channel drives a single-pitch estimate between 42 and 1600 Hz. Supply `--f0 HZ` to override it. Up to 24 fitted harmonics carry frequency, amplitude, ratio, decay in seconds to 1/e and fit quality. An empty list is possible with quiet or short input. Low fit quality, noise and multiple simultaneous voices warrant inspection.
- **Timing.** The onset list uses nanoseconds and includes a tempo grid only with supporting intervals. `--fps NUM DEN` adds time, first sample, exclusive end and left, right and combined RMS percentages per picture frame. Rational boundaries keep fractional frame rates aligned. The final partial frame uses only available samples.

## Compare a mix

```sh
target/bloodsynth analyze mix.wav --stem close close.wav --stem room room.wav --align guide.wav --lag-ms 500 --strict
```

Use up to 16 named stems at the mix rate, all starting at frame zero. Shorter stems contribute silence after their ends when comparing the sum. Each stem's own measurements cover its available samples. The residual peak and RMS compare the primary file against the supplied sum. Master processing can leave a residual even with correctly aligned stems.

`masking_ratio` is the other stems' summed power divided by that power plus the selected stem's power. `spectral_overlap` measures the fraction of the selected stem's octave power covered by other stems, band by band. A quiet high tone under a loud bass can score high on the first and low on the second. Both are energy comparisons. Neither establishes perceptual masking.

Alignment compares the input with a same-rate reference using stereo energy and onset-envelope correlation. Positive milliseconds mean the input arrives late. The default search radius is 250 ms and the maximum is 2000 ms. Silence returns a null alignment. Watch for low similarity, repeating patterns and a peak at the search limit. The command never moves the audio.

## Practical limits

Use a regular stereo WAV up to 128 MiB and 16,777,216 frames. Inputs must be finite with absolute samples at most 1024. The combined stems have the same frame budget. Repeated spans across all inputs are capped at 134,217,728 frame visits. Keyframes accept 1–240 fps and up to 131,072 rows. Choose one new PNG path per run with `--spectrogram` or `--seam`. Existing files are preserved. The waveform strip uses a mono average, so opposing channels can cancel there.

By default a completed measurement returns zero even with warnings. `--strict` returns 3 after printing a failed gate. File errors return 1 and invalid arguments or unsupported inputs return 2. These checks measure the signal. They cannot judge whether an impact, cut or noise change belongs in the scene.

Adapted from Bloodshot revision `77da20a60cdfb62350a8d5d530d8c4bfa17f0304`, including its stereo analysis, partial tracker, section and QA checks, onset and seam tools, image renderer, timing and PNG helpers. See the [license directory](licenses/bloodshot/).

## Scope in Shape

Open **Scope** to inspect a fresh render of draft B, including its effects and tail. Scope closes the preview transport. It measures the 48 kHz print independently of the listening volume or level matching. The initial cursor finds the largest absolute sample.

- Drag in the heat map or waveform to inspect a moment. The bars and peak readout below follow the cursor. The frequency axis runs logarithmically from 20 Hz to 20 kHz. Mint marks indicate detected onsets.
- Use Left and Right for 10 ms steps. Hold Shift to move one sample. Brackets or the ‹ and › buttons jump to the previous and next onset. Home and End reach the first and last sample.
- Press **I** and **O** to include both cursor positions in a range. The lower inspector updates its RMS, peak and pitch-class profile for that interval. **F** restores the full print. The QA verdict and upper inspector always describe the whole draft.
- Press **1** for levels and headroom, **2** for the first seven fitted partials with decay constants and fit quality, or **3** for timing and loop readiness. When no partial fits, the partials view shows cursor peaks instead.
- **J** exports the JSON report with exact section boundaries, cursor peaks and whole-file QA. **P** saves the full waveform and spectrogram as a PNG without cursor or range overlays. Choose a new file. **Escape** takes you back to the previous window without editing the draft.
