# Six learned Foley gestures

These offline voices generate new 48 kHz stereo audio from a small conditional model. They also run in Core without a recording pack. Set the cue seed to repeat a take. Pitch and scale move the spectrum. Scale changes action duration or typing rate. Force changes level and typing rate. Roughness changes the fine envelope and tuning jitter. Color and wetness tilt the spectrum. Pan positions the result. Only typing repeats to fill a long cue. Place another cue for another knock or tear.

| Model key | Default duration | Listening notes at four seeds |
|---|---:|---|
| `gesture.page-turn` | 750 ms | Friction, then a snap. The training examples are paper and book handling. A single page is hard to identify. |
| `gesture.paper-tear` | 650 ms | A short rip, sometimes like a zipper. |
| `gesture.paper-crumple` | 1,150 ms | A succession of dry crunches. Denser than the comparison recording. |
| `gesture.wood-knock` | 350 ms | One hollow tap. The attack can sound soft or pitched. |
| `gesture.typing` | 2,000 ms | Runs of key clicks and releases. Some sound plasticky. |
| `gesture.glass-shatter` | 1,500 ms | A crash with scattered high impacts. Occasional chime-like tails. |

## What was learned

The [Blood trainer](../tools/learn22_train.blood) selected eight source IDs per family from the [installed recording inventory](licenses/field/Evidence.csv). It rendered each locally through the Build 41 Full command at seed 41. These are prepared field models, so they include the pack's selection and processing. The sources come from [FoleySet](licenses/field/Record.md) and [FSD50K](licenses/field/Archive.md). Both inventories designate the selected recordings CC0. FoleySet relies in part on the collection authors' screening. See the linked credits for individual uploaders, licenses and collection terms. No prompts, scores or external model weights entered fitting.

The trainer high-passes the signal, estimates an onset and extracts a bounded window. Keyboard material yields 75 individual strike windows. Each observation has 16 one-millisecond RMS values and a 1,024-point Fourier analysis with an eight-millisecond hop. Loudness, the relative envelope and 19 spectral bands determine distances in a 36-dimensional space. Farthest-first initialization and 24 Lloyd assignment and update passes fit 32 states per family. Each state stores the mean short envelope, level and spectral magnitudes. The fit also estimates transition counts between adjacent states within each example and state counts at each action phase. The [quantized tables](../sound/learn22_weights.blood) occupy 126,095 bytes as Blood source.

| Family | Observations | Mean squared distance at initialization | At final assignment | Comparison recording ID |
|---|---:|---:|---:|---:|
| Page handling | 752 | 8.976 | 3.675 | 653952 |
| Tear | 648 | 7.948 | 3.862 | 657766 |
| Crumple | 1,152 | 11.096 | 4.869 | 235617 |
| Knock | 352 | 5.634 | 2.695 | 66397 |
| Typing | 1,200 | 11.299 | 5.872 | 394945 |
| Glass | 1,504 | 9.759 | 3.721 | 346173 |

These distances measure training fit only. Neighboring windows overlap and multiple recordings can share a contributor. The last column names six additional recordings excluded from fitting. The developer heard those alongside generated takes while tuning the renderer, so they are development references.

The [renderer](../sound/learn22.blood) samples each next state from its phase distribution weighted by the transition from the preceding state. It generates complex spectra with fresh phases, overlaps inverse transforms, applies fine envelopes and excites selected peaks as decaying modes. Material-specific contours, resonance ranges and lifetimes, the typing rhythm and control mappings are authored in Blood. No waveform or recorded phase is in the dictionary. This is a six-condition statistical synthesizer. It cannot learn a new object from a text description. It runs outside the realtime callback.

## Reproduce locally

Use an isolated Core copy prepared with the [pinned compiler and offline environment](../README.md#build-the-mac-app). In the disposable copy add `"train22"` to the members in `workspace.blood`, create that directory, copy `tools/learn22_train.blood` into it and save this as `train22/package.blood`.

```blood
Package {
    name: "trainer"
    entry: "trainer.main"
    caps: [.Stdio, .Env, .Fs, .Process]
    deps: [Dep {name:"audio",caps:[.Fs]}, Dep {name:"sound",caps:[.Fs]}]
}
```

Set `FULL` to a trusted Full executable. Use fresh destinations each time.

```sh
blood build trainer.main --release -o target/train
target/train target/corpus "$FULL"
target/train fit target/corpus target/retrained.blood
cmp target/retrained.blood sound/learn22_weights.blood
target/train review target/corpus target/review
blood test sound --engine native --release -k Learn22 -k 'Gesture ' -k Edition12 -k Contact22
```

A repeat fit reproduced the tables byte for byte. The SHA-256 of the generated source was `0f0762a80448ecd0a0aab6898529997d67710b554faaa7f726f4efbb33468245`. The 11 selected Core tests passed, including exact page comparisons at both control extremes, independent parameter edits, a late seek, state support and seed replay. Core check passed. Lint showed 42 prior advisories and none in the new files.

Files 0–5 in the review folder follow the table order. Each starts with its comparison recording, then seeds 41, 317, 6402 and 9521. These peak-adjusted 24 kHz mono conversions were auditioned by an AI developer with identities visible. The first rendering pass had repeated knocks and conspicuous steady hiss in the glass. The later pass tightened the decay and added sustained resonances. The final 24 stereo renders had unadjusted absolute peaks of 0.221–0.608 and RMS of 0.0226–0.0410 before cue faders. This review provides no blind identification rate, stereo judgment or human preference result.

Running the entire sound package in the disposable Core workspace passed 74 of 82 release tests. A clean Build 41 Core copy passed 68 of 76. The lists of eight failed tests matched exactly. Those tests require a populated field inventory for retrieval, cuts, source profiles and playback. One indexed the empty field list and trapped. These results leave those archive tests unverified in this Core experiment.
