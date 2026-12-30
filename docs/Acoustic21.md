# Bloodhound’s acoustic comparison · Build 41

**The new model distinguishes related recordings better. The improvement by ear was small.** On 1,153 reserved field recordings the probability of ranking a tagged clip above a different, related one rose from 0.731 to 0.776, averaging equally over 56 tags. When a listener compared the best recording selected by each model for each tag, there were ten wins and nine losses. Replacing the scorer alone failed to rescue any of seven weak pairs in a separate Core test.

The model estimates the presence of a broad sound type. A clock-like rhythm can score well when the individual ticks sound like hollow wood. There is no score here for how likely a person is to mistake the sound for a real recording. Source selection, performance, motion and unwanted layers still need individual attention.

## What changed

[The front end](../studio/ear21_features.blood) keeps the [previous measurements](Ear20.md) and adds 144 features. A 1,024-frame Hann window moves through the active region every 10 ms at 48 kHz. A single complex FFT preserves the power of both stereo channels, including signals that would cancel when mixed to mono. The system computes 24 log-power bands relative to the strongest band and frame. It measures each band's mean, variation, RMS change over 10 ms and 80 ms, concentration toward the beginning or end, and correlation with a nearby or more distant band. Gaps inside a sound contribute to the statistics.

[Four networks](../tools/ear21.blood) each learn a 160-dimensional embedding from the same 172 inputs and have 56 tag outputs. The shared layer uses leaky ReLU. The training objective combines class-balanced logistic prediction with a pairwise loss within each 64-example batch. For each positive, that loss compares its logit with all recordings carrying a related tag but missing the target tag. Each comparison uses the logistic loss of the score difference. Averaging the comparisons per positive prevents common groups from dominating the loss.

The ranking multipliers were 0.4, 0.8, 1.2 and 1.6. The four selected checkpoints were at epochs 32, 12, 16 and 16 respectively. Those checkpoints include 2,836,620 presentations of related pairs, counting reuse. Training uses the fit partition for moments, class weights, fitting and final logit normalization. Checkpoints are compared in 4-epoch intervals by validation AUC with weights of 40% overall and 60% within families. Experiments included 96 and 160 hidden units, four and eight networks, several mixing weights and a control without the pairwise objective. The wider four-network model retained nearly all the family discrimination of the larger ensemble with half its network weights.

[Inference](../studio/ear21.blood) runs on the offline worker. The four packed networks contain 146,784 weights and biases in [Blood source](../studio/ear21_weights.blood). The mean normalized logit per tag is mapped to a bounded score. Core retains the prior broad score following the controlled test below. Essential and Full use the new blend whenever Director requests a broad tag, including on procedural fallbacks in those editions. In this blend, 65% of the weight goes to these networks and 35% to the prior hybrid. This choice traded a little validation performance within families for better overall discrimination and more hits in the top ten than the networks alone. [Director](../studio/rank16.blood) still combines broad evidence with its finer action heads and retains its established acceptance checks. No microphone samples, user notes, projects, preferences, recording names or prompt strings enter the neural inputs.

## Recording evaluation

The training table contains the same 5,761 CC0 parent recordings used for Build 40. It excludes derivative cuts and duplicate source IDs. The split by groups of ten numeric source IDs gives 4,042 fit, 566 validation and 1,153 test recordings. That test split has been reported in earlier builds. For a stricter comparison we also isolated all 417 test recordings by the 281 uploaders whose work appears in neither fit nor validation. This can still miss connections between accounts or recording sessions. Individual recordings can have several incomplete tags.

AUC compares a tagged positive with each eligible negative for a tag, counting ties as half. A related negative carries a tag from the same family. The duration comparison additionally restricts the ratio of active widths, each measured in milliseconds plus one, to 1.25 or less in either direction. The full reserved set contributed 218,285 related and 52,162 duration-matched pairs across all tags. Multiple pairs reuse the same clips. All three AUC columns are macro means across tags. The last column totals correct tags in the ten highest-scoring recordings per tag, 560 slots altogether.

| Split and scorer | All | Related | Related, similar duration | Top ten |
| --- | ---: | ---: | ---: | ---: |
| Validation · Build 40 | .8576 | .7355 | .7314 | 204 |
| Validation · Build 41 blend | .8707 | .7650 | .7596 | 233 |
| Test · Build 40 | .8444 | .7306 | .7147 | 241 |
| Test · same blend without pair loss | .8777 | .7624 | .7484 | 305 |
| Test · new networks alone | .8678 | .7824 | .7696 | 279 |
| Test · Build 41 blend | .8727 | .7764 | .7636 | 291 |
| Unseen uploaders · Build 40 | .8352 | .7215 | .7130 | 171 |
| Unseen uploaders · same blend without pair loss | .8650 | .7429 | .7413 | 200 |
| Unseen uploaders · Build 41 blend | .8587 | .7533 | .7585 | 195 |

The model and mixing weight were frozen before the new reserved reports. Running the trainer again with the test option generated byte-identical weights. Omitting the pair loss gave the highest overall test AUC and top-ten hits but lost ground on both harder comparisons. Against Build 40 the blend improved related AUC on 49 tags and regressed on engine, storm, click, toilet, plastic, thump and drill. Drill remained barely above chance. [All tag-level results](Acoustic21-results.csv) include the regressions.

## Listening checks

One AI developer listened to every changed pair in the two experiments below. Each pair was presented at matched whole-clip stereo RMS with a peak ceiling. Playback for these judgments used a mono 24 kHz conversion. The originals remain available privately at 48 kHz stereo. The listener recorded the apparent sound first, then saw the tag or brief and scored both clips before seeing which scorer picked which. The order of requests and A/B assignments were shuffled. The listener knew the purpose of the test and had written the Core prompts. These are development judgments separate from the independent Listening Room and human feedback. A pair with both scores below 3 is counted as both weak even if one was a little better.

**Same recording candidates.** For each tag, both systems picked the highest-scoring recording from all tag-positive test recordings. The two systems saw exactly the same inputs. Of 56 tags, 23 selections were unchanged. The listener heard 66 presentations for the other 33 tags. Some recordings occurred under several tags. There were 10 wins, 9 losses, 5 acceptable ties and 9 pairs where both choices were weak. Totals were 98/165 for the old system and 106/165 for the new one on the changed tags. The new picks included a distinct single drip in place of a sustained pour and a steady clock instead of accelerating clicks. A conspicuous squeal in the creak selection sounded like an animal, and the new drill selection resembled a grinder. Neither choice for camera was recognizable as a shutter. The small preference difference gives little assurance about a new prompt.

**Same Director implementation in Core.** A private snapshot of the in-progress Build 41 Core source was built twice. The only change was the broad scoring call in `rank16_hear`. The control used `ear20_score(x,q.names)`. The other used `ear21_score(pcm,x,q.names)`. The 48 separate development prompts were each rendered at seeds 167 and 683 with `director new --compose --passes 3`. Three passes allow alternative performances and avoid the single-event adaptive retry used at higher budgets. The reported initial take names and layer counts matched between builds. Later mix changes could depend on the preceding decision. All 192 runs produced audio.

Of the 96 comparisons, 89 final WAVs were byte-identical. Two changed the initial choice and five differed only after refinement. The listener heard all 14 changed takes. **Both versions were weak in every changed pair.** A supposed drip became a loop of bubbles over a bell, the clock was a hollow metronome, a machine stopping resembled a sci-fi air brake and the fan lacked the requested rattle. One snow step had a slightly clearer crunch, still hard to identify. This test did not include field recordings or later changes to Director, and it says nothing about the realism of the 89 unchanged files.

**Source protection during mix repair.** A separate development regression replaced a knife scrape with a glass scratch. That request used only the existing knife action head. The broad model never ran. The later rebuild saw an abbreviated role query and could discard a tool named in the original request. [The guard](../studio/review21.blood) checks the original words and retains matching subject and material evidence already present in the recording. The test covers both a protected tool and a named surface. Sparse or misleading metadata remains a limitation.

## Research and limits

- [McDermott and Simoncelli](https://mcdermottlab.mit.edu/papers/McDermott_Simoncelli_2011_sound_texture_synthesis.pdf) found that correlations between auditory bands matter for recognizable sound textures. That motivated the correlation and modulation features. This compact front end does not reproduce their auditory model, and texture statistics alone can lose action order.
- [CLAP](https://arxiv.org/abs/2206.04769) learns shared audio and language representations. [BEATs](https://arxiv.org/abs/2212.09058) learns semantic representations using acoustic token targets. This build has much less paired data and computes a closed-vocabulary audio embedding from scratch. It imports no checkpoint and provides no zero-shot language recognition.
- [RankNet](https://www.microsoft.com/en-us/research/wp-content/uploads/2005/08/icml_ranking.pdf) motivates the pairwise training term. Here the comparisons derive from tags. They are weak supervision for acoustic identity. The nine human-scored pairs in the prior room include five both-bad ties. Those ratings are insufficient for fitting a general preference model. No rating was treated as a training label.
- [FSD50K](https://arxiv.org/pdf/2010.00475) discusses how clips by one contributor can inflate apparent performance. The uploader restriction checks part of that risk. [DCASE 2024](https://arxiv.org/pdf/2501.08587) separates foreground fit, background fit and quality. [T2A-Feedback](https://arxiv.org/pdf/2505.10561) distinguishes event occurrence from sequence and acoustic quality. These distinctions matter here because a well-ranked sound can still have an intrusive layer or miss part of an action.

## Reproduce

Use the [pinned offline setup](../README.md#build-the-mac-app). In a disposable private Full copy under a directory ending in `.noindex`, remove only the final `pub fn main()` function from `studio/main.blood`. Copy [ear21_export.blood](../tools/ear21_export.blood) into that copy's `studio` directory. Build the export program and keep its table private.

```sh
blood build studio.main --release -o target/export21
target/export21 > target/features21.tsv
blood run --release tools/ear21.blood -- target/features21.tsv studio/trait15_weights.blood > target/weights21.blood 2> target/validation21.log
cmp studio/ear21_weights.blood target/weights21.blood
blood run --release tools/ear21.blood -- target/features21.tsv studio/trait15_weights.blood --report-test > target/repeat21.blood 2> target/held21.log
cmp target/weights21.blood target/repeat21.blood
blood run --release tools/ear21.blood -- target/features21.tsv studio/trait15_weights.blood --plain > target/plain21.blood 2> target/plain21.log
```

To build the [blind comparison tool](../tools/ear21_pairs.blood), start with a separate disposable Core copy. Replace the final studio entry point in the same way, this time using `ear21_pairs.blood`. Build `studio.main` and pass the trusted Full executable, the private `held21.log` and a fresh private destination path in that order. Redirect stdout to a separate key file. The original recordings and matched WAVs stay outside the source repo. Keep recording credits with the private data.

In the normal project without either replacement main, run the following. The isolated Core run passed all 26 selected tests after enabling the edition guard. The Core check passed and lint reported 42 existing advisories.

```sh
blood test studio --engine native --release -k Ear21 -k Ear16 -k Ear20 -k Rank16 -k Detail20 -k Takes16 -k Review10 -k Judge9
```
