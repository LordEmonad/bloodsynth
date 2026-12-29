# Match a sound to a recording

A real recording gives Director a specific target. Choose a generated cue, point Director at a project signal or another layer, then compare the original with the proposal at a comfortable level. The search runs locally in Blood, with or without a connected provider.

**Listen for the event first.** A chipped glass can ring twice, and a closing door can scrape before the latch clicks. If the model only produces one impact, a closer tone can leave the wrong action intact. Pick a different source when that happens.

## Try it in Project Director

A recipe can use the same operation available to a connected model. For example, put a short recording on the Source desk, keep an editable candidate at cue index 0 and request a comparison.

```json
{
  "listen": "cues",
  "steps": [
    {"op": "cue.match", "index": 0, "input": "source", "value": 6}
  ]
}
```

- Set `value` to 0 to measure only, 6 for a quick search or 24 for a longer search. Each operation uses eight units of the Project Director render budget.
- Add `"values": [48000, 96000]` to compare against a two-second excerpt beginning one second into the signal. Times are integral 48 kHz frames. The maximum excerpt is 30 seconds.
- To target another layer, use `{"op":"cue.match","text":"candidate","input":"layer","name":"reference","value":24}`. The two IDs must differ. The target must fit wholly on the sheet. This mode uses the reference layer through its Timeline processing and takes no excerpt arguments.
- The candidate is measured before its Timeline effects. Choose a generated cue without recording links. Check the resulting mix separately, especially if it has strip processing or master dynamics.
- The edit preserves cue IDs, picture timing, length, seed, panning, source key, fades, automation and other layers. Frozen desks and locked candidates are protected. The proposal includes the measurement changes and trial counts. Review before applying.

The matching operation takes no external paths. Connected Director uses the normal provider permissions and context. These measurements are calculated on the Mac. The connected protocol was tested with local plans and disposable project copies.

## Find a recording by sound

If you don’t know a model key, add a short reference on the Source desk and run the following plan. The first step retrieves the nearest field recording and adds an editable cue. The second refines it against the same source. These two steps use the full Project Director render budget.

```json
{
  "listen": "cues",
  "steps": [
    {"op": "cue.fit", "input": "source", "text": "auto", "name": "found"},
    {"op": "cue.match", "input": "source", "text": "found", "value": 6}
  ]
}
```

For a longer source, pass the same excerpt in `values` on both steps. The first step also supports `input` set to `layer` to search using the selected layer. The added layer starts at its native duration and neutral gain. Follow with a matching step if its level should track the reference. Omitting `text` from `cue.fit` retains the existing local resonance or texture fitting behavior.

Each field model has an 80-character signature measured from its neutral Blood render. The index captures energy in 44 frequency bands, 24 time bins and 12 attack bins. The first pass compares these signatures and duration without relying on filenames, sound labels or absolute level. It then renders up to six candidates and ranks their measured shape, timing and duration. This is a shortlist search. A nearest choice can still sound unrelated if the library lacks a close recording. Review the reported error and listen before adopting it.

## Compare files or export a result

Use a new destination for each export. The input can be a supported mono or stereo WAV up to 30 seconds. The analyzer converts it to stereo at 48 kHz.

```sh
bloodsynth sound compare reference.wav current.wav
bloodsynth sound refine reference.wav auto closest.wav 6
bloodsynth sound refine reference.wav fit proposed.wav 24
bloodsynth sound compare reference.wav proposed.wav
bloodsynth sound refine reference.wav fit editable.json 24
bloodsynth sound refine reference.wav fit instrument.blood 24
```

Replace `fit` with a key from `bloodsynth sound models` to refine an existing model. For example, `bloodsynth sound refine reference.wav object.glass ring.wav 6 41` starts at that model’s native duration and seed 41. The `fit` path instead derives a local resonance or texture from the target and uses its length. The command accepts 0–96 trials and defaults to 24. It prints JSON measurements and the selected cue. Keep this output private since fitted keys can describe your recording.

## Reading the report

| Field | Interpretation |
| --- | --- |
| `error` | Lower means closer on the chosen features. Includes level, duration and alignment penalties. |
| `shape` | Weighted distance in spectrum, envelope, attack and decay, independent of overall gain. |
| `validation` | Separate check using correlations within each signal, stereo balance and width, activity and peak. |
| `spectrum` | Overall and time-varying energy in bands spaced to approximate auditory frequency resolution. |
| `envelope`, `attack`, `tail` | Energy over time, positive changes in amplitude and the energy remaining through the decay. |
| `level_db` | Total energy difference in dB. Positive means the candidate carries more energy. Check duration when comparing unequal clips. |
| `peak_db`, `target_peak_db` | Sample peaks in dBFS. Check true peaks separately for delivery. |
| `brightness`, `offset_ms` | Positive means a brighter candidate or a later envelope. Offset is a coarse estimate. |
| `duration` | Fractional mismatch in clip length, relative to the longer clip. |

The estimator compares distributions. It never subtracts aligned waveforms to score a match. Stereo energy is measured on both channels, including opposite-polarity signals. A 1,024-frame sine window with 50% overlap captures the spectrum. A 256-frame envelope resolves attacks. Alignment is limited to four envelope hops, about 21.3 ms either way. Both ends of unequal clips remain in the comparison. Empty, malformed, effectively silent and DC inputs are rejected.

The first trial adjusts gain within cue limits and full-scale headroom. Subsequent trials can change color, force, wetness, roughness, scale, pitch, obstruction and room. Director renders and measures each candidate, tracking improvements against the best result and the original. A separate validation check can veto an apparent improvement. Additional guards bound individual regressions and require a non-worsening shape score within rounding tolerance. When no trial qualifies, the original cue survives. An already over-range starting sound still needs attention if it survives unchanged.

These feature distances are engineering diagnostics. There is no calibrated scale of perceptual quality or realism. The validation check is independent in its features but uses the same recording. It provides no evidence of generalization to unheard material.

## Ten difficult examples

A private listening run used ten CC0 excerpts from the [FSD50K dataset](https://doi.org/10.5281/zenodo.4060432). Five field cues started with deliberate tone, speed or room edits. Five started from fresh local resonance or texture fits. Each used 24 trials. The comparison WAVs were matched for whole-clip RMS, with at least 3 dB of sample peak headroom. The numbers below are measured shape errors before playback leveling.

| Recording | Starting point | Before | After | Listening observation |
| --- | --- | ---: | ---: | --- |
| [Simmering sauce](https://freesound.org/s/412186/) | Excess damping | .2762 | .0775 | More of the fine crackle returned. |
| [Electric drill](https://freesound.org/s/26344/) | Obstructed source | .1145 | .0524 | Some of the high whine returned. |
| [Cat](https://freesound.org/s/76590/) | Raised pitch and speed | .4720 | .4224 | The third call still came early. |
| [Coin into glass](https://freesound.org/s/402935/) | Resonance fit | .5363 | .5241 | Both fits rang once and lost the sequence of impacts. |
| [Footsteps in leaves](https://freesound.org/s/207125/) | Texture fit | .4319 | .4319 | All 24 trials were rejected. The original fit still sounded like repeated swishes. |

Neutral field models made from those same ten excerpts had shape errors from .0026 to .0065. They carry detailed information from each source. Their close match demonstrates reconstruction of known recordings. A text-only request for a new sound remains a different test.

All forty previews were reviewed through 32 kHz mono monitoring copies. This was a sighted engineering review with no human listening panel. The private comparison includes playback gains, source credits, editable events, full reports and the Blood reproduction tool.

[Comparison code](../sound/match8.blood) · [Retrieval](../sound/nearest8.blood) · [Bounded search](../sound/match8_refine.blood) · [Project operation](../studio/match8_director.blood) · [Native tests](../sound/match8_tests.blood)
