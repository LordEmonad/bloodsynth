# Bloodsynth 0.15.0 · Build 36

Local Apple silicon pre-alpha, Full edition. The standalone application opens with live output enabled and playback stopped. This build preserves the 113 Rack instruments, 12,587 recordings and 28,264 cuts. No release was uploaded.

## What changed

[Wording](../studio/meaning15.blood), [source matching](../studio/retrieve15.blood), [timing](../studio/spacing15.blood) and [signal checks](../studio/listen15.blood) work alongside a new [learned audio scorer](../studio/trait15.blood). The local language and event planner still uses rules. A model trained in Blood on 5,761 eligible CC0 sources can influence which performance Director chooses. The app includes the fitted weights and requires no network or external model service for offline generation. The [model report](Offline-0150.md) covers the training procedure, evaluation by tag and research into larger models.

## Does the learned model change what you hear?

A control build disabled the query in `trait15_query`, leaving the other changes intact. Both versions used the same starting seed and settings. The comparison used the final WAV bytes, including all layers.

| Full edition requests | Same WAV | Different WAV |
| --- | ---: | ---: |
| 15 everyday descriptions | 13 | 2 |
| 32 descriptions in paraphrase pairs | 30 | 2 |
| 18 earlier everyday descriptions | 18 | 0 |
| 23 complex scenes | 21 | 2 |
| **Total** | **82** | **6** |

Of the first 65 requests, 31 used a learned score and 34 had no matching tag in the scoring path. The changed examples were the zipper, cave drop, both versions of roof rain, the mechanical spider and the organic spacecraft. The two rain comparisons produced the same audio pair. In all six cases, the ordered source IDs in the cue sheets stayed the same. Performance settings such as room, pan, gain, color or seed changed. Listening to the everyday comparisons revealed small differences. There is no measured human preference advantage.

This result limits what we can attribute to training. The model's held-out macro ROC AUC of 0.813 describes ranking examples by tag. It cannot tell us how often a listener would use the first take.

## Language and listening

The Full runs used seed 41. To reproduce an individual brief from a release build, choose an unused output directory.

```sh
target/bloodsynth director new "give me three short microwave beeps about half a second apart" Beeps36 --seed 41 --passes 6
```

- **Paraphrases.** On 16 development pairs, Build 35 rendered 16 precise and 10 casual versions. Build 36 rendered all 32. Matching ordered actor names, counts and the two requested travel directions improved from 5 of 16 pairs to 15 of 16. The remaining pair used “rain” and “raindrops” and produced identical audio. Four renders had warnings. Plan agreement can include two equally poor interpretations.
- **Everyday requests.** Fifteen descriptions were fixed before initial listening. The first blind comparison used two AI reviewers and separate listening notes. Both initial builds rejected the misspelled zipper prompt. Seven descriptions informed further changes. The final 15 are development examples. All rendered, all contained some unresolved wording, and one snow-footstep take had an opening-edge warning. No clips or clicks were flagged.
- **What to hear.** The microwave beeps begin at ticks 1,296, 25,296 and 49,296 at 48 kHz, exactly half a second apart. The motorbike travels left to right and the chain scrape loses the incidental voice. The TV shutdown still lacks its high whine. The six-second thunder has too much quiet time. The bee sounds like two passes. The cave needs a longer, more spacious tail.
- **Local listening pack.** The companion Listen.html contains earlier takes, the 15 final examples, 16 paraphrase pairs and five distinct model comparisons with hidden version labels. Ballot.tsv separates which take best matches the words from which take a listener would use. No feedback is collected automatically.

## Verification on this Mac

- Blood check passed. Lint reported 42 existing warnings. Focused native runs passed 131 of 131 cases on Core and 146 of 146 on Full. Those selections overlap. A test that requires a recorded cut ran with the Full library. Five sound tests passed.
- All four Core showcase WAVs matched the reference bytes. The 200 Core renders had no clipping, click or mix flags. 185 had an unresolved detail. Of 23 Full stress scenes, 19 had an unresolved detail and none had a mix flag. These are technical checks. They do not establish that the brief was satisfied.
- The complete installed Full app passed local signature and launch checks. Its executable reproduced the 15 final everyday WAVs and 32 paraphrase WAVs byte for byte. This is a locally signed development build.

## What to train next

Use a separate set of artist-reviewed prompts with event roles, identities, materials, order, count, motion, exclusions and intended duration. Preserve the difference between the length of the file and how long the audible event should last. Build several genuinely different plans for the same brief, including different sources and envelopes. Keep hard constraints independently testable.

Compare anonymous takes in randomized order. Ask which matches the words and which is usable as delivered. Allow ties and rejection of every take. Record why a take failed. Use approved judgments to train plan selection and candidate ranking. Keep private projects out of training. Reserve new scene families, speakers and source recordings for evaluation before tuning.

The primary measure should be the fraction of unseen prompts for which a listener keeps the **first** take without editing or rerolling. Report failures to render, broken explicit constraints, latency and the rate of rejecting all alternatives separately. Compare the trained version to the same planner with learned ranking disabled. The current listening pack is useful for diagnosis and cannot supply this independent evaluation.
