# Director’s neural audio scorer

The [Blood scorer](../studio/ear16.blood) compares how strongly alternative performances sound like a requested tag. For example, it can favor a continuous rain texture over a single metallic tick. It takes measurements from the rendered samples. The tag selects which neural outputs to read. A recording name, cue ID and random seed never enter the network.

This is one component of Director. The [candidate ranking code](../studio/rank16.blood) can combine it with more specific action scores. The language planner, source eligibility, event timing and mix checks have separate responsibilities. The trained scorer has no way to decide whether a person would use the finished scene.

## What was trained

The [trainer](../tools/ear16.blood) uses the same 5,761 CC0 recordings, 28 [audio measurements](../studio/trait15_features.blood), 56 accepted tag groups and grouped split as the [previous model](Offline-0150.md). It rejects duplicate source IDs. Nearby numeric source IDs are grouped in tens before assignment. This reduces the risk of near-identical takes crossing splits. It does not guarantee separation by artist, recorder or recording session. Library annotations are incomplete and can describe several objects in the same file.

- 4,042 recordings determine feature means, scales, class weights, neural weights and output normalization.
- 566 recordings determine the best checkpoint for each training seed by mean validation ROC AUC across the fixed tag groups.
- 1,153 recordings are reserved for evaluation. Their scores are printed only when requested, after the trainer emits the weights. This test split was also measured in the previous release.

Four networks each take 28 standardized inputs, apply a 96-unit hidden layer with leaky ReLU and predict 56 tags. Training uses a weighted binary cross-entropy gradient, shuffled mini-batches, feature dropout, additive noise and Adam with decoupled weight decay. With 48 epochs per seed and evaluation every four epochs, the selected checkpoints were 24, 16, 16 and 12. A smaller three-network run with 64 hidden units reached validation AUC 0.8491. The chosen four-network version reached 0.8519.

The trainer standardizes each output on the fit set and folds that transform into the output weights before 15-bit quantization. The [generated Blood source](../studio/ear16_weights.blood) embeds 32,864 fitted weights and biases. At inference, the four logits for each requested tag are averaged, then mapped through `2z / sqrt(3 + z²)`. This smooth bound preserves the order of strong candidates. The final score averages at most three requested tags. Values near two indicate stronger evidence on this scale. They carry no probability interpretation.

## Local evaluation

| Metric | Build 36 ridge | Four neural networks |
| --- | ---: | ---: |
| Validation mean ROC AUC | 0.8252 | 0.8519 |
| Held-out mean ROC AUC | 0.8126 | 0.8423 |
| Held-out mean ROC AUC against related negatives | 0.7044 | 0.7211 |
| Expected tagged hits among 560 top-ten slots | 131.0 | 229.0 |

The test ranks 1,153 unseen recordings by score for each tag. ROC AUC counts the fraction of positive versus negative pairs ranked correctly, with ties counting half. The related-negative test restricts negatives to clips with an assigned peer tag, such as a cat or bird for a dog query. The twelve manually defined groups are visible in the trainer. The reported means give each tag the same weight. Some tags have as few as five positive test recordings.

Top-ten hits sum the number of tagged recordings in the first ten slots for each of the 56 tags. Ties receive their expected share of available slots. The old score clipped strongly positive values, causing ties. Removing that clipping raises the ridge baseline to **195** hits. The new score gets **229**. These are retrieval diagnostics on precomputed features, separate from measuring actual in-app source choices or human preference.

The neural score improved held-out AUC in 46 of 56 tags. Some results illustrate the remaining uncertainty.

| Tag | Held-out positives | Ridge AUC | Neural AUC |
| --- | ---: | ---: | ---: |
| Running | 46 | 0.675 | 0.842 |
| Rain | 33 | 0.719 | 0.825 |
| Cat | 21 | 0.754 | 0.898 |
| Thunder | 25 | 0.943 | 0.977 |
| Machine | 37 | 0.621 | 0.675 |
| Rattle | 19 | 0.640 | 0.636 |
| Clock | 12 | 0.850 | 0.795 |
| Scissors | 14 | 0.772 | 0.718 |

Even after the gain on rain, distinguishing it from related weather recordings scored only 0.558 AUC. Several acoustically similar events, synthetic substitutes and dense mixes can still confuse the model. The measurements cannot identify incidental voices reliably, enforce exact counts or judge artistic quality.

## Reproduce locally

Use the pinned Blood toolchain from the [build instructions](../README.md#build-the-mac-app). The extraction step needs the Full recording pack. A previously exported training table from the same pack also works. Inference needs neither the table nor the recordings used for training.

```sh
target/bloodsynth sound training-rows > target/ear16-training.tsv
blood run --release tools/ear16.blood -- target/ear16-training.tsv studio/trait15_weights.blood --report-test > target/ear16-generated.blood 2> target/ear16-report.txt
cmp target/ear16-generated.blood studio/ear16_weights.blood
blood test studio/ear16_tests.blood --engine native --release
```

Omit `--report-test` while developing. The trainer reads the previous generated source as data for the fixed vocabulary and the comparison model. The network starts from deterministic random values. It never initializes from the ridge coefficients. The report includes per-tag AUC, peer counts, top-ten hits and a synthetic probe. [Native tests](../studio/ear16_tests.blood) verify the probe through the packed runtime, all 56 heads, unsupported cases, a gain change and two rendered sounds. No user projects or microphone data enter this procedure.
