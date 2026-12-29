# What Director measures in a render

Use a short reference that covers the same event as the take. Compare the versions at matched loudness. Listen once for the attack, once for what lingers, then fold to mono and check the important detail again. With a layered scene, solo the contact before deciding that a bright edge comes from the shoe, the floor or the weather.

**A smaller reference distance means closer measured features.** It cannot tell you which take tells the story better. Gain alone should leave the distance effectively unchanged unless it changes the waveform through clipping, dynamics processing or quantization. The existing loudness and peak checks still matter.

## Read the measurements

| Evidence | How to use it | Limits |
| --- | --- | --- |
| Onset, peak and rises | Check whether the first sound and subsequent hits land with the picture. | One step can produce several rises. A quiet layer can disappear under a louder one. |
| Post-peak energy | Check for a clipped return or a room that swallows the next event. | Includes later sounds and ongoing excitation. It cannot measure the room’s RT60. |
| Spectrum and narrow peaks | Compare low body, upper edge and any pitched knock that follows each step. | A ringing floor, an intentional bell and a room mode can produce similar peaks. |
| Mono loss | A large drop suggests checking phase and stereo effects. | A fully panned signal loses about 3 dB by this measure. |
| Small speaker loss | Check whether the sound depends on bass, extreme treble or the stereo sides. | The estimate includes mono loss and fixed filtering. Actual devices differ. |
| Repetition and rapid changes | Listen for a rigid loop, abrupt grain or an uneven gait. | Intentional pulses can score highly. Slow bass can modulate the short-window levels. |

### Worked example

In the [0.3.0 comparison pack](Sound-030.md) generated with seed 41, the two Footsteps clips measured 0.031 and 0.413 for narrow resonance. The second had a pronounced peak around 164 Hz. A strong pitch can help sell a hollow stage. For a quiet walk in wet shoes, compare a more damped surface and listen for the sole against the floor. The measurements alone cannot identify footwear.

On the earlier 12-second Panel Finish render, the first above-threshold sample was at 1.515 seconds. The first detected rise was at frame 113032, near the steps scheduled at 113000. The rain was already audible. The mono and filtered mono energy drops were 1.2 and 5.1 dB. These numbers describe the combined signal.

## Technical details

The offline [analyzer](../studio/listening_response.blood) reads 1–6,000,000 interleaved stereo frames at 48 kHz, up to 125 seconds. It rejects odd lengths, nonfinite values and sample magnitudes above 65,536. No microphone, audio device, file or account access is needed for this calculation. The [print](../studio/listening_print.blood) contains measurements and timing. It stores no samples or source path. The caller controls how these measurements are used.

- **Timing** uses the first and last samples reaching −60 dB relative to the largest sample. The end is exclusive. Sixteen equal-time bins summarize the active interval using normalized stereo power. Attack time runs from onset to the sample peak. Decay time reaches the 5 ms block containing 95% of the energy from the peak block onward. Tail is the share of that energy from 75 ms after the peak block onward. Punch is the active energy share in the peak block and its immediate neighbors.
- **Rises** use 5 ms stereo power, a 45 ms exclusion interval and a decaying comparison level. The print keeps the count and up to 64 local peak positions. Repetition compares positive changes in 10 ms levels over lags from 100 ms to two seconds, requiring at least three rises and sufficient history for approximately three periods. Roughness describes changes in consecutive 5 ms levels.
- **Spectral shape** uses at most 48 [Hann windows](../studio/listening_spectrum.blood) of 2,048 samples selected by cumulative energy. This gives short, loud hits more weight than quiet stretches. The eight power bands have boundaries at 0, 90, 250, 500, 1200, 2500, 5000, 9000 and 24000 Hz. The centroid is power-weighted and rolloff is the 90% point. Harshness sums 2.5–6 kHz power plus 38% of 6–10 kHz power. Narrow resonance uses the strongest excess of three bins over neighboring bins between 115 Hz and 4 kHz. Frequency resolution is about 23 Hz.
- **Translation** compares mean stereo power to the arithmetic mono fold. The small speaker estimate applies a two-stage 230 Hz high-pass and two-stage 6.5 kHz low-pass response to the sampled mono spectrum. Losses are positive and capped at 120 dB. Width measures channel dissimilarity after accounting for unequal channel energy. Balance runs from −1 on the left to +1 on the right. Movement measures the energy-weighted spread of short-term balance.
- **Distance** combines timbre (43%), timing and shape (31%), space and translation (14%) and texture (12%). The band and envelope comparisons use Hellinger distance. The result is bounded from 0 to 1. A display may multiply it by 100. Equal prints give zero. Invalid prints or a single silent take give one. Two silent prints give zero and silence is unsuitable as a reference. The validator checks ranges, array sizes, normalization and timing consistency. It cannot establish the provenance of supplied measurements.

The [physical checks](../studio/listening_advice.blood) compare only aligned, whole sheets of the same length. They respect signed start times, skip contacts starting before the print, and omit very quiet or slowly faded cues. For single contacts, they flag an onset more than 10 ms early or 50 ms late. They also check for unexpectedly short returns, unusually dull hard strikes, sharp soft contacts and highly regular or pitched footsteps. With multiple layers they only ask about missing rises near scheduled contacts. They stop making those inferences beyond the retained rise log. The prompts are hypotheses to audition.

## Local verification

The [nine native tests](../studio/listening_print_tests.blood) passed in debug and release with Blood 0.0.23. They include an actual Atrium and Booth render, gain and timing changes, hard and soft contacts, mono cancellation, panning, translated bass, periodic and tonal contacts, short impulses, the bounded rise log and invalid inputs.

```sh
blood test studio/listening_print_tests.blood --engine native
blood test studio/listening_print_tests.blood --engine native --release
```

An isolated release benchmark on this Apple M3 Pro used synthetic 48 kHz stereo in memory. A period-67 ramp was louder for the first 901 samples of each 12,000-frame cycle. The second channel mixed that ramp with a quieter period-41 ramp. After one initial pass, nine timed passes at each duration produced identical prints. The table excludes rendering, decoding and file access.

| Audio duration | Median analysis | Slowest timed pass |
| --- | ---: | ---: |
| 1 s | 0.91 ms | 0.92 ms |
| 10 s | 2.69 ms | 2.74 ms |
| 20 s | 3.82 ms | 3.89 ms |
| 125 s | 15.63 ms | 25.88 ms |

The harness rejected 6,000,001 frames. Comparing two precomputed prints averaged 86–112 ns over loops of 10,000 comparisons. The entire benchmark process reached 70.3 MB resident memory, including the 48 MB longest input. These are local measurements for a single process. They do not predict complete Director job times, hardware playback or listener preference.
