# Bloodhound's hybrid acoustic listener

Build 40 adds a trained comparison for recordings that sound similar. For example, comparing a car with another kind of engine is harder than comparing it with rain. The [offline scorer](../studio/ear20.blood) combines the [existing neural networks](Ear16.md) with gradient-boosted trees trained to pay extra attention to related sounds. It scores rendered stereo audio using the same 28 gain-independent measurements. The caller supplies up to three requested tags. Inference stays off the audio callback and uses no source identities, user votes or network services.

## What changed

The [Blood trainer](../tools/ear20.blood) fits three ensembles for each of 56 broad tags. Each contains 80 depth-four trees. A single feature threshold applies to every node at the same depth in one tree. Four comparisons determine which of 16 leaf values to read. All 13,440 trees and 215,040 leaf values are in the [generated Blood weights](../studio/ear20_weights.blood). Feature cuts and leaves occupy 752,640 bytes of encoded text, plus normalization and code.

1. The original split is retained. Of 5,761 CC0 recordings, 4,042 determine the fitted model, 566 support selection, and 1,153 are reserved for a final comparison. The split groups consecutive source IDs in tens, which may still leave similar takes across partitions.
2. At each iteration the trainer selects splits from histograms of weighted logistic gradients and curvature. It subsamples examples and candidate features. A negative recording with a tag in the target's family has multipliers 1, 2.5 and 1.7 in the three respective fits. The remaining negatives have weight 1. Positive weights compensate for tag frequency.
3. Leaf values are quantized during fitting. Each ensemble normalizes outputs using fit-set moments. The mean of its bounded scores across the three fits receives 55% of the final broad score. The previous four neural networks receive 45%. The finer action ranker and timing checks remain separate.

Validation comparisons included wider neural networks, radial basis similarity, depths three to six, multiple training lengths and different mixes. A four-network trial with 160 hidden units scored 0.8472 on mean validation ROC AUC. The chosen combination gave a better balance of overall and related-tag ranking. Validation estimates reflect this tuning. The final model was frozen before running the optional test report and reproduced byte for byte when retrained.

## Results on the original recording table

| Metric | Neural only | Hybrid |
| --- | ---: | ---: |
| Validation macro ROC AUC | 0.8519 | 0.8576 |
| Validation against related tags | 0.7236 | 0.7355 |
| Validation top-ten tagged slots out of 560 | 192 | 204 |
| Held-out macro ROC AUC | 0.8423 | 0.8444 |
| Held-out against related tags | 0.7211 | 0.7306 |
| Held-out top-ten tagged slots out of 560 | 229 | 241 |

On the held-out split overall AUC rose for 29 of 56 tags and fell for 27. Clock, creak, scissors and paper gained the most. Crackle, train, camera and zipper lost the most. Against related negatives 32 tags gained, 20 lost and four tied. Differences are small, annotations are incomplete, and the previous release also reported on these recordings. AUC measures ordering among labeled recordings. Whether a final mix matches a description still requires listening.

## Reproduce locally

Use the [pinned toolchain](../README.md#build-the-mac-app) from a private working copy. The first step requires Full, or use an existing export of the same table. The trainer checks the frozen neural model's normalization before fitting.

```sh
target/bloodsynth sound training-rows > target/ear20.tsv
blood run --release tools/ear20.blood -- target/ear20.tsv studio/trait15_weights.blood > target/ear20.blood 2> target/ear20-validation.log
cmp studio/ear20_weights.blood target/ear20.blood
blood run --release tools/ear20.blood -- target/ear20.tsv studio/trait15_weights.blood --report-test > target/ear20-repeat.blood 2> target/ear20-comparison.log
cmp target/ear20.blood target/ear20-repeat.blood
blood test studio --engine native --release -k Ear20 -k Ear16 -k Rank16
```

The comparison log includes per-tag counts and scores. The [tests](../studio/ear20_tests.blood) check every packed row, reproduce the trainer's numerical probe, reject invalid inputs and compare a rendered rain sound with a mouse click.
