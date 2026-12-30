# Bloodsynth 0.18.0 · Build 40

Local Apple silicon pre-alpha. The offline models, trainers, audio engine and [Listening Room](../tools/room20/README.md) are written in Blood. The Full edition used here reports 12,587 recordings and 28,264 cuts. Core has a different sound library. Build 40 was trained without human ratings or a connected model. The [human listening follow-up](#human-listening-follow-up) came after the build was frozen.

## What changed to the ear

Both AI listeners found the same eight improvements among the 30 familiar prompts. They heard a convincing car ignition, a breathing cat purr, distinct typing, two quick knocks followed by a delayed third and a pop after two seconds of silence. The fluorescent light, magic bolt and ice spell improved only to partial matches.

**On 32 fresh requests, neither listener found more clear matches.** Each heard eight clear takes in both builds. Seven of the same requests were clear to both listeners. Both preferred the earlier bowling sound. The newer take rattled like loose stones. Neither build assigned a sound to the pins. The microwave had two distinct beeps with little between the initial slam and the beeps. The glitter after a fairy sneeze was missing. Popcorn and an inventory rejection produced no take in either build.

| Prompts | Listener | Full build | Clear | Partial | Wrong | No take |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Fresh, 32 | A | 39 | 8 | 15 | 7 | 2 |
| Fresh, 32 | A | 40 | 8 | 14 | 8 | 2 |
| Fresh, 32 | B | 39 | 8 | 15 | 7 | 2 |
| Fresh, 32 | B | 40 | 8 | 14 | 8 | 2 |
| Repeated, 30 | A | 39 | 9 | 16 | 3 | 2 |
| Repeated, 30 | A | 40 | 14 | 15 | 1 | 0 |
| Repeated, 30 | B | 39 | 6 | 19 | 3 | 2 |
| Repeated, 30 | B | 40 | 11 | 18 | 1 | 0 |

A separate agent wrote the fresh prompts and audible criteria. The list was frozen before rendering. The authors used the prior set for development. Topics can overlap. Director rendered Full with seed 41 and six passes. A/B positions were randomized for different files. A single WAV represented both builds when identical. For fresh requests there were 21 identical results, nine different pairs and two requests with no take. For familiar requests there were 16 identical results, 12 different pairs and two newly playable takes. Each set had two separate AI listening passes in reverse orders with labels hidden. They heard 39 and 42 clips respectively per pass. The previous build was scored again alongside the new one, so its scores differ from [last round](Build-39.md).

These are small, single-seed diagnostics. AI listeners can share biases or disagree on individual clips. The comparison includes the entire planning, source choice, rendering and judging pipeline. It does not isolate individual training changes. No human listening results are included.

## Human listening follow-up

One listener supplied a score or note on all 60 playable prompts after the AI comparison. The session contains 68 scores and 57 notes across 81 takes. The listener scored 50 of the 60 Build 40 results, counting each identical A/B render once. Zero in the log means unrated. The mean was **1.96/5**.

| Build 40 takes | 1–2 | 3 | 4–5 | Unscored |
| --- | ---: | ---: | ---: | ---: |
| Fresh | 18 | 2 | 4 | 6 |
| Repeated | 19 | 2 | 5 | 4 |
| Total | 37 | 4 | 9 | 10 |

Among nine different pairs with both takes scored, Build 40 won four and tied five. All five ties were 1/5 on both sides. The other pairs cannot establish a preference. Of 14 scored Build 40 takes that both AI reviewers called clear, only seven earned 4 or 5. The basketball, dog bark, motorbike and balloon pop each earned 1. Both reviewers rejected the toast scrape that earned 5.

The AI listeners and Bloodhound’s internal audio scorer are separate systems. Disagreement highlights what to investigate. It does not locate the cause in the model, source recording or mix. These ratings are one person’s assessment on one seed. Treat the reviewed prompts as development data from here onward. See the [next training round](Bloodhound.md#realism-training-handoff).

## What was trained

- [Action language](Plan20.md) adds 58 categories. The sparse classifier trained on 3,640 synthetic positives including 1,084 spelling variants and 328 negatives. It ranked 55 of 58 development prompts correctly. It accepted 46 correct cases and misclassified three of 60 negative prompts before guards. These numbers refer to labels, not how the final audio sounds.
- [Timing](Sequence20.md) uses seven labels, 422 synthetic fragments and 1,117 features. The classifier alone got 76 of 90 diagnostic fragments right. New checks exercise a final pause, delayed first sound and multiple actors.
- [Acoustic traits](Ear20.md) combines four existing neural networks with 13,440 newly fit trees. The 5,761 CC0 feature rows split into 4,042 fitting, 566 validation and 1,153 reserved recordings. Mean held-out ROC AUC for related sounds rose from 0.7211 to 0.7306. Overall tag AUC went up on 29 tags and down on 27. The test split was also used to report earlier models.
- [Within-family ranking](../tools/detail20.blood) fits pairwise logistic scorers on the same table. An example comparison is a knock versus a slam within the door group. The training run presented 424,980 pairs including repeats. The 84 inputs are standardized measurements, squares and pairwise products. The validation gate requires at least five positives, eight negatives and AUC of 0.72. Twenty comparisons passed. Their mean reserved AUC was 0.7827. Door knocks reached 0.9315, but one tap distinction fell to 0.5940. [All fitted contrasts](Detail20-results.csv) include rejected scorers.
- [Candidate selection](../studio/detail20.blood) also has authored changes. Two recorded starts and two typing performances can compete when present and permitted. Two additional recordings with extraneous sound were excluded from automatic use. Explicit source, licensing and timing controls still apply.

To reproduce the within-family model, use the same Full feature table and pinned compiler as in the [acoustic instructions](Ear20.md). The repeat training run reproduced the generated weights.

```sh
blood run --release tools/detail20.blood -- target/ear20.tsv > target/detail20.blood 2> target/detail20.log
cmp studio/detail20_weights.blood target/detail20.blood
```

## Did prior ratings predict what worked?

A separate [research tool](../tools/room20/fit/confidence20.blood) fit regularized logistic models to 109 unique older renders from the 0.16.0, 0.17.0 and 0.17.1 rooms. The 39 fresh clips were reserved for evaluation. Identical WAVs and matching normalized prompt text were removed from the fitting side. Each AI score was 0, 1 or 2. Adding both scores and one gives the 1–5 label. The target was a score of at least 4. There were 27 positives for fitting and 10 in evaluation. No listener notes, versions or source IDs were input features.

| Inputs | AUC, higher is better | Brier error, lower is better |
| --- | ---: | ---: |
| Training prevalence | 0.500 | 0.191 |
| Prompt length, sequence words and whether a tag query is possible | 0.779 | 0.172 |
| Those features plus rendered trait score, active fraction, longest gap and active duration | 0.731 | 0.177 |

Leaving each older room out in turn gave text-only versus audio-augmented AUC of 0.776 vs 0.673, 0.711 vs 0.656 and 0.788 vs 0.777. The audio version had lower Brier error on two of those three older comparisons. These exploratory fits were run after reviewing the fresh results. Identical prompts can also have multiple candidates within one split. A predictor of which prompts are hard cannot tell two takes of the same prompt apart from their words alone. **Neither predictor ships in Director.** A useful next experiment needs more different performances for the same instructions, especially hard cases where both candidates are clean and only one performs the requested action.

## Release checks

The selected native release runs passed 208 Full studio tests, 177 Core studio tests, five sound tests and four bundle tests. Studio selections overlap. Core check passed. Lint reported 42 advisories. None referred to the new Listening Room or experimental predictor. The map audit covered six executables. The signed Full app passed smoke, Director worker preview, cancel, apply, undo and a 1,000-render Forge check. The reference robot WAV matched the release binary byte for byte. Window, picture, workspace, Rack and listening fixture checks passed. Four Core showcase outputs matched their earlier WAVs.

All 200 Core sweep prompts printed, with no reported clipped samples, clicks or technical flags. **186 still had an unresolved description element.** No one heard all 200 during this check. These are pipeline checks only.

The standalone room decoded all 81 playable files, tested muted play and stop on the opening pair, and verified score toggling, a Unicode note, navigation and a disk reload in a scratch directory. Its signed distribution starts with empty ratings. The two unrendered prompts remain visible in the static report. The local Full pack, audio comparisons and feedback are separate from the source repository.
