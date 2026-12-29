# Creative trials for Director 0.5.0

These are private, offline release-candidate runs on a Mac. Each run starts with an empty output folder, a fixed brief, the default seed 41, and two local refinement passes at most. No imported recordings, saved projects, connected provider or account were needed.

## Reproduce a comparison

Use the same brief and contact for every style in a family. Append `Duration <seconds> seconds. Hit at sample <contact>.` to the sentence. Run `director explore "BRIEF" FRESH_FOLDER --family FAMILY --intent STYLE --passes 2` once each for `realistic`, `cinematic`, `horror`, `game`, `sci-fi` and `minimal`. The three ranked takes per run produce 90 prints from 30 runs.

| Family | Brief | Seconds | Stereo frames at 48 kHz | Contact |
| --- | --- | ---: | ---: | ---: |
| impact | A dry timber beam cracks in a workshop. | 2.75 | 132000 | 31217 |
| steps | Fast footsteps across wet boards from right to left. | 3.5 | 168000 | 13579 |
| machine | A worn iron gate closes in a tunnel. | 3 | 144000 | 64321 |
| weather | A lightning strike through wind and rain on a tin roof. | 4 | 192000 | 88999 |
| creature | A small creature calls from behind a wall. | 3.25 | 156000 | 27611 |

An independent native Blood test reopened each take, compared the saved review to the command output, re-rendered the saved cues, and compared the resulting floats sample for sample to the print. It checked the dry and processed measurements, recalculated the listening evidence, critical review and final rank loss including the explicit brief preference, and verified ranks, duration and focus frame. A scheduled contact fixes the cue clock. Preludes, perceptual onset and peak level can occur at other times.

The separate `analyze` command uses the default delivery checks, including −24 to −12 LUFS, a −1 dBTP ceiling, quiet edges, and high-frequency floor continuity. Director targets −20 LUFS and prioritizes staying below its tighter −1.6 dBTP ceiling. Its score helps compare arrangements within one request. Passing its safety checks alone cannot certify delivery.

## Build comparisons

For each candidate, the identifier is the first 12 hexadecimal digits of the executable's SHA-256. The last three columns count default analyzer failures and can overlap. Each row covers 90 prints.

| Candidate | Exact replays | Attempts / accepted | Highest dBTP | Passed analyze | Hard edge | HF floor | Low LUFS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| beta `daf712725191` | 90 | 180 / 25 | −1.72 | 31 | 12 | 53 | 11 |
| third `96313d14f312` | 90 | 178 / 25 | −1.72 | 30 | 0 | 53 | 15 |
| fifth `dac79f05279b` | 90 | 178 / 29 | −1.68 | 42 | 0 | 48 | 2 |

**Build 20 verification.** Repeating all 30 requests on build 20 (SHA-256 prefix `0668bd501139`) reproduced all 90 final WAVs, original WAVs and cue sheets byte for byte from fifth, with identical scores and rankings.

**Beta.** Twelve horror takes opened on a conspicuous metallic pickup. All twelve triggered the first 20 ms edge check. Only the six Passing by arrangements carried the requested right-to-left movement. Realistic steps ranked a nearly centered Heavy tread first. Repeating this brief into its occupied folder returned exit code 2 and all prior file hashes held. Repeating into a fresh folder produced byte-identical takes, cues, reviews and command output.

**Third.** The horror pickup softened and the edge flags cleared. All 18 step takes moved right to left. Measured over the first and last quarters of the contact cue, the normalized difference in channel energy was positive then negative on every take. All six styles ranked Passing by first. The other two arrangements also moved. The tin roof reached the Squall layer as well as Driving rain. Close sole sounded identical in realistic and game mode, confirmed by matching WAV hashes.

Ten weather takes ran out of peak headroom at −1.72 dBTP. Five steps takes hit the +6 dB source gain limit with room remaining at the output. The lightning in game Shelter sounded like a dry pop above a quiet, distant bed. The walking texture had a repeated broad hiss on heavier contacts. Those are separate balance problems that global gain cannot solve safely. The 178 local trials included 18 disallowed by peak and 14 by clipping. No unsafe version became a saved print.

A diagnostic in Blood matched all 94 HF flags by file and time on third. The detector compares pairs of 100 ms quiet windows through a 4 kHz high-pass filter. It remembers the last steady floor across louder or changing material. In 57 events a louder window intervened. In 93 the compared block starts were at least 200 ms apart. For example, realistic impact compared pre-hit silence to the clattering tail at 1.3 seconds. These flags warrant listening around the marked time. A large reported change can span an intentional foreground event. No thresholds were changed.

## Fifth candidate

All 90 prints were finite with zero reported clips, clicks or edge warnings. All 18 step takes traversed the stereo field correctly. In realistic Passing by, right minus left energy divided by their sum went from +0.54 to −0.66. No two takes from the same run were identical. Close sole in realistic and minimal shared a WAV hash, leaving 89 distinct prints overall. The repeat and occupied-folder tests both passed again.

| Family | First-ranked arrangements | First-ranked loss range | Accepted / tried | Peak dBTP | Max sustained edge | Passed analyze |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| impact | First crack ×5, Aftershock ×1 | 0.00–0.54 | 5 / 34 | −1.68 | 4.0% | 2 / 18 |
| steps | Passing by ×6 | 0.89–4.46 | 4 / 36 | −2.84 | 6.4% | 7 / 18 |
| machine | Hydraulics ×4, Catch ×2 | 0.53–2.97 | 1 / 36 | −3.90 | 0.4% | 9 / 18 |
| weather | Shelter ×4, Front ×2 | 0.01–4.92 | 8 / 36 | −1.72 | 7.6% | 16 / 18 |
| creature | Answer ×4, Breath ×1, Chest ×1 | 0.29–2.24 | 11 / 36 | −7.17 | 2.1% | 8 / 18 |

The final loss combines the creative target, measurements, critical review and a 1.35 penalty where a take misses an explicit arrangement preference. Every accepted edit reduced the measured loss before this fixed role adjustment. Of 29 accepted trials, 15 changed layer mix and controls, four changed attack and color, four rebalanced the lead, two changed tone and space, and four adjusted level. Eleven rejected trials crossed the peak limit and five would have increased clipping. Sustained edge is the critic's short-term fatigue proxy. These clips cannot establish long-session listening comfort.

**Delivery check.** Only 11 of the 30 first choices passed the full default analyzer. Across all ranks, 48 prints had high-frequency floor changes. The diagnostic matched all 88 timestamps, with 58 spanning a louder window. Two minimal weather takes also fell below −24 LUFS. Front measured −28.67 and Shelter −27.10, each already at −1.72 dBTP. With the same brief, Open air reached −19.96 LUFS and passed. Try shaping the transient and checking the bed under dialogue before choosing the delivery version.

**Speed.** Wall time per complete three-take command ranged from 0.42 to 6.56 seconds, with a median of 0.745 seconds. The five horror commands were the five slowest at 3.63–6.56 seconds. These are local observations during development. Profile the cost of extra sustained layers before increasing the draft count.

## Listening notes

I auditioned 22 final prints from fifth across the five families through 24 kHz mono previews, including two comparisons against the original after matching integrated level. Stereo movement was measured separately at full resolution. These are observations from an agent review. No human preference votes were recorded.

- **Timber.** Realistic First crack has a distinct initial break, then a hard metallic clatter. The game second take exaggerates the rattle. Try shortening the high ringing partials or varying the smaller debris impacts on wood.
- **Wet boards.** The revised strikes have a clearer wet contact and much less broad hiss. Some landings sound almost like bubbles. Blend the splash with more dry board resonance when the surface is wet but not submerged.
- **Gate.** Realistic has a long metallic pickup and a second catch. Minimal gets to the close much faster. Ten machine prints prompted the same 85% focus note. Check whether the return sound reads as a latch before adding gain.
- **Storm.** The bed is much clearer. The strike recedes under the rain in realistic Shelter, with only 2.6 dB local contrast at the scheduled hit. Minimal Front gives it 25.2 dB and leaves the overall level low. Consider a brief dip in the competing rain at contact. The largest score improvement in the whole batch was a level-only move on minimal Shelter. It sounded essentially unchanged after compensating the 5.47 dB gain.
- **Creature.** The reply in cinematic Answer is easy to pick out. The obstructed call still sounds large and throaty for the requested small creature. The mix change reduced the measured loss by 0.089. At matched level I heard little difference. Compare against a lighter chest layer and shorter vowels in a blind listening session.

The strongest open question is whether listeners prefer the selected take in context. Use the [listening lab](Lab-050.md) to compare alternatives at matched level in an actual edit. Keep the HF and loudness warnings visible alongside the [critic's evidence](Critic-050.md).
