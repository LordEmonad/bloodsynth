# Bloodsynth 0.9.0 · build 24

Private standalone preview for Apple silicon on macOS 15 and later. The application, shared audio engine, product tools and tests are written in Blood. Existing plug-ins were left in place. No accounts are needed for [local composition](Compose-090.md).

## Listen before reading the scores

In Director, click **Gate + rain** and press Return. For a second trial, try “Boots walk from crunchy gravel onto wooden decking.” Use **Compose** and listen for the change of surface. Compare A and B and decide whether the edits make the scene more convincing. Apply the result to work with the layers.

The local folder **Documents → ChatGPT → Bloodsynth Listening Tests → 0.9.0** contains a ten-scene sampler, five family reels, 100 individual take folders, initial mixes, review notes, source credits, measured layer contributions and five Blood instrument exports. **First-run** preserves the original trial, including the missing cases. **Extra** holds the later requests.

## What the test shows

Director received only the English descriptions in [100 frozen requests](Trial-090.md), seed 41 and a six-pass budget. It used no account or reference audio. The test author had seen the catalog vocabulary. We had not reviewed the individual requests when building the first renderer. We then used the results to improve foreground selection, footfall timing, animal actions, mechanical sequences and weather interactions. The subsequent runs are development results on known prompts.

| Observation | First run | Build 24 |
| --- | ---: | ---: |
| Completed requests | 96 | 100 |
| Family agrees with fixture | 75 | 99 |
| Distinct waveforms | 94 | 100 |
| Distinct underlying recording sets | 87 | 100 |
| Distinct recording IDs across scenes | 194 | 294 |
| Solo layers replayed | 543 | 635 |
| Exact reconstruction from solos | 96 | 100 |
| Two recordings within 20 dB RMS of mix | 92 | 99 |
| Combined signal checks passed | 91 | 97 |
| Strong / partial / miss / unavailable | 11 / 59 / 26 / 4 | 30 / 60 / 10 / 0 |

The first reviewer heard shuffled audio before matching it to the prompts. Two development agents heard the revised prints with the requests visible. The lead reviewer heard all seven prints changed in the final build again. The other 93 matched the reviewed WAVs exactly. All monitoring here was by agents, including 24 kHz mono copies. No independent human listening panel took part. The protocols and judges differ. These numbers do not establish a general improvement rate.

| Family | Strong | Partial | Miss |
| --- | ---: | ---: | ---: |
| Impacts | 8 | 9 | 3 |
| Footsteps | 6 | 13 | 1 |
| Machines | 5 | 13 | 2 |
| Weather | 7 | 12 | 1 |
| Creatures | 4 | 13 | 3 |

The keys in 001, surface change in 034 and rolling thunder in 062 read well. The chair in 009 sounds like disconnected knocks. The dog in 097 is recognizable but the barrier and room are less clear. In ten additional requests after tuning, nine printed. Slippers shuffling in a carpeted hall were refused. The winch and sewing machine had very similar sustained motor sounds.

The final run took 0.393 seconds per request at the median, with a 4.52 second maximum, including process launch and disk writes on a Mac also running other checks. Its 365.38 seconds of stereo audio had no sample clips, overs above −1 dBTP or steep-edge flags. Three requests, 011, 068 and 082, fell below the check's −26 LUFS lower bound. The new purr source reduced the absolute DC offset from 0.02959 to 0.00011. Twelve of the 635 layers were very weak. No solo was silent. Level does not establish audibility under masking.

Director accepted changes on 99 prints, including one change limited to level. The ten preselected, loudness-matched pairs yielded nine ties and one preference for the refined print of 097. In the first run there had also been nine ties and one weak preference, for 058. The [measurement loop](Judge-090.md) is useful for technical balance. Its scores have not demonstrated reliable creative judgment.

## What the library contains

The [14,718 measured cuts](Cuts-090.md) are playable intervals from 4,397 existing recordings. The catalog contains 5,854 complete recording models, 2,753 earlier library models and the cuts. That makes 23,325 keys plus 82 legacy sounds. The [field collection](Field-080.md) stores recorded information in compressed coefficients. The package decodes the relevant blocks without source WAVs and exports Blood functions with the selected coefficients. Source obligations stay with the material. This build added no newly licensed recordings.

A complete catalog sweep produced 23,708 renders and 1,423,541,981 frames, with zero near-silent or over-full-scale results. It took 57.59 seconds wall time with a peak process footprint of 640,303,104 resident bytes. The reconstruction audit compared all cuts with prepared source intervals. These are signal checks. Most recordings have not had a manual content review.

## Connected workflow and local checks

The 132 project operations include [director.compose](Director-operations.md). A live ChatGPT text request on a disposable example explicitly asked for a metal gate in a rainy alley using that operation followed by hearing inspection. The returned plan did both. The reopened project, offline replay, local brief and example recipe produced the same Cues WAV. The connected and local project histories retain different request text. The original project digest stayed unchanged. This verifies tool use under explicit instructions. It does not establish autonomous planning or audio listening by the connected account.

The combined Bloodshot source build passed eight integration tests. Both catalogs matched, as did the independent render of each of the 100 final sheets and the connected project. The native window, Director, picture and workspace checks passed. The listening benchmark matched its saved fixture. The workspace check covered 23 Rack edits, 23 Mix visits and 12 master comparisons. Glasshouse and three proposal replays passed the strict delivery and game checks. The two-minute offline endurance run covered 108,355,584 frames. It makes no claim about an overnight session.

Blood 0.0.23 passed all 1,189 native tests in debug and release. The five release inventory tests also passed after pinning the digest of the trial input. The clean check passed. Lint matched the 41 previous advisories with no new warning. Real-time call graph and link map audits passed for the standalone build.

During muted stress, 210 UI updates, 31 resizes and 10 seeks spanned 333 callbacks. The last trace recorded zero late callbacks, allocations, copies or faults. The deliberate overload dropped 192 submissions. All 80 accepted submissions retired. Recall checks passed and the device inventory matched before and after the run.

This preview does not establish human-level judgment, novel-source recognition, universal physical accuracy, real DAW recall or production hardware latency.
