# Sound DNA

Choose **Studio → Sound DNA**. The first patch combines a metal strike with a moving rush of air. Space plays the result. Press **L** to loop, then drag the morph control and release to hear the change. Use **A** or **B** to hear the two reconstructed endpoints.

## Make a patch

1. Click the first source card or press **1** to analyze a local WAV. Starting from the untouched demo, this replaces the demo pair with your first source. Click the second card or press **2** for another source. The first two-source blend starts at 50%.
2. Move **Morph** to interpolate the spectral features. **Swap A/B** reverses the source order and mirrors the slider. A single source can be reshaped without a second file.
3. Adjust **Tone** for ringing partials, **Noise** for the textured bed and **Transient** for attacks. Try lowering both Tone and Noise to isolate the attacks. **Decay** changes the duration after the strongest slice. **Pitch** transposes the tonal component in semitones, **Brightness** tilts the spectrum and **Width** spreads the noise across the stereo field.
4. **New seed** chooses a different excitation and initial oscillator phase. **Undo** or **Z** restores a previous patch, including changed sources. The editor remembers up to 12 revisions until you quit.
5. **S** saves a self-contained JSON patch. **O** reopens it. Click **WAV** or press **E** to save 48 kHz stereo float32. Drag the WAV button into a DAW or Finder. The exported audio uses the displayed synthesis controls.

Use Tab or Shift-Tab to choose a control. Left and right adjust its value. Hold Shift for a fine adjustment. Double-click a slider to restore its initial value. Changes to a playing loop replace the preview on release. Esc returns to the instrument.

## Command line

These commands require new output paths. The second WAV is optional.

```sh
target/bloodsynth dna demo target/Demo.json
target/bloodsynth dna analyze "target/Under the Ice/Under the Ice.wav" target/Ice.json target/GameDemo/Emitter-13.wav
target/bloodsynth dna edit target/Ice.json target/Hybrid.json --morph 0.34 --transient 1.2 --pitch -7 --decay 1.5
target/bloodsynth dna check target/Hybrid.json
target/bloodsynth dna render target/Hybrid.json target/Hybrid.wav --seed 19
```

Both `edit` and `render` take `--morph` and `--width` from 0 to 1, `--tone`, `--noise` and `--transient` from 0 to 2, `--pitch` from −24 to 24, `--brightness` from −1 to 1, `--decay` from 0.25 to 3, and an unsigned integer `--seed`. A nonzero morph requires two sources.

## Inside the patch

- Input is non-silent mono or stereo PCM or float WAV, 8–192 kHz, 10 ms to 30 seconds per source. The app fits the sound offline, resampling to 48 kHz when needed. It stores no original PCM or filesystem path. A patch can still reveal recognizable features of the source.
- Each 10 ms slice contains up to eight ranked sinusoidal peaks, 14 residual energy bands, eight short envelope readings and a pan estimate. The analysis uses a 2048-point Hann-windowed FFT across both channels. Opposed microphones contribute energy even when a mono sum would cancel.
- A seeded bank of oscillators and bandpass filters synthesizes a new stereo signal. Pitch interpolation is logarithmic. Two stable tones at 440 and 880 Hz yield roughly 622 Hz at the midpoint. Decay stretches the timeline after its strongest region, including any later events. The render trims excessive sample peaks to 0.8.
- This is a compact approximation. It loses phase, exact vocal articulation, stereo detail and some very short transients. A source card shows measured ridges and residual energy. A and B audition synthesized versions with the current controls. The WAV export uses a different level from the quarter-level monitor.
- Patch JSON is limited to 2 MiB. Project snapshots preserve the two fitted profiles and controls. They reopen silently and rebuild the waveform. Preview state and undo history stay out of the snapshot.

The synthetic factory pair rendered 84096 frames in a local release build. Strict offline analysis measured −22.48 LUFS integrated, −3.11 dBTP and zero detected clicks. Native tests also cover 44.1 kHz transfer, opposite polarity, pitch interpolation, deterministic rendering, muted stems, decay, invalid patches, independent reopening after deleting the original test files and loop-safe edit state. These checks do not rate subjective fidelity or physical device playback.
