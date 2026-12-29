# Creative trials for Director 0.6.0

We used the same five requests and six styles as [0.5.0](Trials-050.md). All trials ran locally on disposable material. They test one example per family across the styles. They do not establish a human preference or a success rate on unfamiliar briefs.

**Build 21 verification.** Before the fit label correction, the clean release executable `704b7e6def85` reproduced all 90 single-action prints from gamma and 15 multi-action prints from the finalist. The original and final WAVs, cue sheets, reviews and command reports matched byte for byte. The analyzer JSON also matched after replacing the output folder paths. The default analyzer passed **89/90** single-action prints and **9/15** multi-action prints. For first choices the counts were **30/30** and **3/5**. The multi-action tests exposed gaps in timing and spatial continuity that the first set missed.

The final executable `9137aadf2d63` repeated the 35 requests. All 105 take WAVs, pre-refinement WAVs, cue sheets and reviews, along with all 35 command reports, matched the previous run byte for byte. See `target/preview060.noindex/Confirmation` in the working checkout.

## Repeat the comparison

Use the installed app or a local preview. Replace the output folder for every run. Append `Duration <seconds> seconds. Hit at sample <contact>.` to each sentence. Use the default seed 41, quick search with six sketches and two refinement passes at most. Run each request once per style with `realistic`, `cinematic`, `horror`, `game`, `sci-fi` and `minimal`. The 30 commands produce three takes each.

```sh
b="$HOME/Applications/Bloodsynth.app/Contents/MacOS/Bloodsynth"
"$b" director explore "A dry timber beam cracks in a workshop. Duration 2.75 seconds. Hit at sample 31217." Impact-Realistic --depth quick --family impact --intent realistic --passes 2
"$b" analyze Impact-Realistic/Take-1/Take.wav
```

| Family | Brief | Seconds | Stereo frames at 48 kHz | Contact |
| --- | --- | ---: | ---: | ---: |
| impact | A dry timber beam cracks in a workshop. | 2.75 | 132000 | 31217 |
| steps | Fast footsteps across wet boards from right to left. | 3.5 | 168000 | 13579 |
| machine | A worn iron gate closes in a tunnel. | 3 | 144000 | 64321 |
| weather | A lightning strike through wind and rain on a tin roof. | 4 | 192000 | 88999 |
| creature | A small creature calls from behind a wall. | 3.25 | 156000 | 27611 |

An offline native Blood test reopened each saved take and compared its review with the command output. It rendered the saved cues and checked the float samples against the WAV. It recomputed the original and final measurements, listening print, critical review, [seven council opinions](Perception-060.md) and combined score. It checked the final ordering, duration, focus, distinct takes within a request, and channel energy over the first and last quarter of the moving contact. The sample number marks a cue. It does not necessarily coincide with the perceived onset or peak.

Separately, `analyze` ran on every final print using default delivery checks including −24 to −12 LUFS, −1 dBTP, quiet edges and high-frequency floor continuity. The analyzer can return a successful process status when the report says `passed: false`. Read that field.

The working checkout keeps private evidence under `target/perception060.noindex/`. Each candidate folder contains the executable hash, saved takes, analyzer JSON and timings. The native audit and HF diagnostic sources are `verify/studio/critic_matrix_tests.blood` and `verify/studio/critic_audit_hf.blood` there. The checker targets a specific local run and creates fresh `Audit.tsv` and `HF.tsv` files. These scratch files are outside the app bundle.

## Comparison

The build identifier below is the first 12 digits of the executable's SHA-256. The HF and low loudness columns count files and can overlap.

| Candidate | Exact replays | Accepted edits / tried | Highest dBTP | Passed delivery | First choices passed | HF floor | Low LUFS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.5 build 20 `0668bd501139` | 90/90 | 29/178 | −1.68 | 42/90 | 11/30 | 48 | 2 |
| 0.6 beta `e0d7a23710f4` | 90/90 | 39/180 | −1.72 | 67/90 | 27/30 | 23 | 2 |
| 0.6 gamma `18ee65b40c18` | 90/90 | 45/180 | −2.28 | 89/90 | 30/30 | 1 | 0 |

### Gamma

The new search adds a cost for delivery warnings and can try changes to the release, the surrounding layers or the way a foot lands. The analyzer thresholds stayed fixed. The audit recalculated the delivery cost from each saved print. All 90 prints were finite and distinct with zero reported clips, clicks, hard edges or council rejections. All 18 step takes moved right to left. Comparing sets of WAV hashes, 64 were shared with beta and 26 were new. No gamma WAV matched build 20.

| Family | First choices | Accepted / tried | Peak dBTP | Passed | First choices passed |
| --- | --- | ---: | ---: | ---: | ---: |
| impact | First crack ×6 | 12/36 | −2.28 | 17/18 | 6/6 |
| steps | Passing by ×6 | 4/36 | −2.53 | 18/18 | 6/6 |
| machine | Catch ×5, Hydraulics ×1 | 4/36 | −3.82 | 18/18 | 6/6 |
| weather | Shelter ×5, Front ×1 | 16/36 | −3.57 | 18/18 | 6/6 |
| creature | Chest ×3, Breath ×2, Answer ×1 | 9/36 | −11.66 | 18/18 | 6/6 |

Nine accepted edits softened the release and overlapping textures, four changed weight transfer and sole softness, and one reinforced a lightning strike with its surrounding storm. Of the remaining 31, twelve rebalanced the lead, eleven adjusted the layer mix and controls, seven adjusted level and one changed tone and space. Three trials hit the peak limit. The three-take command ran in 0.80–10.55 seconds with a median of 2.305 seconds under concurrent load.

The one remaining failure was **cinematic impact, Cascade, rank 3**. Its high-frequency floor jumped by 7.26 dB and then fell by 6.84 dB. The native diagnostic matched both timestamps. At 1.1 seconds the analyzer was comparing against 0.4 seconds, across the main impact. The second comparison at 1.3 seconds spans a smaller trailing clink. Both attempted release changes failed to improve the combined score. The saved report retains a delivery cost of 1.25.

An agent auditioned ten gamma prints as 24 kHz mono previews, including all five first choices whose WAV changed from beta. Minimal weather stands out. Shelter now measures −20.13 LUFS, but its strike lifts only 5.2 dB over the preceding bed, down from 15.5 dB. The rolling weather sounds fuller. The strike is easier to pick out on the second choice, Open air. The third, Front, almost loses it in the wind. In the other families, horror steps retain a large metallic space, the game creature now makes a short high call followed by a distant answer, and cinematic Cascade still has a distinct clink. A better delivery score can leave the main action less clear.

The same 30 requests informed the change from beta to gamma. This comparison measures a development improvement on known material. A blind review with new requests and independent listeners is still needed to assess creative quality.

### Additional multi-action requests

To look for failures outside the original matrix, we tried five new briefs on gamma with seed 77, realistic style, quick depth and two passes. Append `Duration 5 seconds. Hit at sample 19891.` to each sentence. These 15 prints are separate from the 90 in the table above. Each trial used fresh folders.

| Family | Brief | Gamma passed | Joined passed | Finalist passed |
| --- | --- | ---: | ---: | ---: |
| impact | A thin kitchen window cracks then shatters onto the concrete. | 0/3 | 0/3 | 0/3 |
| steps | Heavy boots walk on gravel then run from left to right. | 2/3 | 2/3 | 2/3 |
| machine | An old iron gate opens then slams shut in a courtyard. | 3/3 | 3/3 | 3/3 |
| weather | Fine drizzle gives way to a gust then a downpour then lightning. | 0/3 | 2/3 | 1/3 |
| creature | A wounded beast growls then roars then howls in the distance. | 3/3 | 3/3 | 3/3 |

Gamma passed only 8/15, including 2/5 first choices. All seven failures flagged the HF floor. One was also below −24 LUFS. The **Joined** candidate `5b770d231dcb` revised the transitions and passed 10/15, including 3/5 first choices. Both candidates rendered every saved sheet exactly and scheduled the expected voices in all 39 phase slots. Every slot had measurable energy and no council veto. The native checker and its results are under `target/perception060.noindex/` in `verify/studio/compound_matrix_tests.blood`, `Compound/Phases.tsv` and `Joined/Phases.tsv`.

An agent auditioned all five first choices from both candidates in 24 kHz mono. The window split and falling fragments sounded distinct. The three creature voices were easy to separate. Two problems became obvious when the phases were measured and auditioned together.

- **Weather.** In gamma the four textures sounded disconnected. Each main weather cue ended 11,006 frames, about 229 ms, before the next. Joined overlaps the first two transitions by 18,342 frames each and sustains the downpour under the lightning. Its first choice sounds like one developing storm. The third choice, Shelter, fell to −27.18 LUFS despite available peak headroom.
- **Feet.** Gamma left a 22,011-frame gap between walk and run. The first choice crossed the stereo field twice. The opening and closing quarters of the walk went from −0.78 to +0.74, followed by a run from −0.68 to +0.67. Joined removes the gap. Its measured walk goes from −0.59 to +0.21, followed by a run from −0.22 to +0.51. There is still a smaller reversal near the center. These figures measure channel energy in the full mix, including separate impacts and reflections.

**Finalist** `483c31686bda` kept the overlaps and revised the path and lightning dynamics. It reproduced all 15 saved performances and 39 expected phase slots. See `Finalist/Phases.tsv` in the same private evidence folder. The first walk now goes from −0.59 to +0.01, with the run from −0.01 to +0.52. The two phases meet near the center. The top storm has an audible rolling low end behind the strike. Shelter rose from −27.18 to −22.62 LUFS, moved from third to first and passed delivery. An agent auditioned all three storms and the first two gravel runs in mono. The gravel still has a pronounced brittle crunch.

The finalist passed **9/15** including **3/5 first choices**. The low loudness warning cleared. Six prints still raised HF warnings, with 13 marked times between them. These include all three window takes, the first gravel take and the second and third storms. The latter two had both passed on Joined. The edits addressed the spacing and direction of actions and traded one delivery pass for a clearer primary storm. Final delivery still deserves a scene-by-scene check.

### Beta

All 90 prints were finite, with zero measured clips, clicks or hard edges. All 18 step takes moved from right to left. In realistic Passing by, right minus left energy divided by total energy went from +0.49 to −0.54. No final WAV matched any of the 90 build 20 hashes. Across styles, realistic and minimal Close sole were byte-identical, leaving 89 distinct prints. Repeating the realistic steps request in a fresh folder reproduced all three original and final WAVs, cues, reports and command output byte for byte. Reusing the occupied folder failed with exit 2 and preserved every file hash.

| Family | First choices | Accepted / tried | Peak dBTP | Passed | First choices passed |
| --- | --- | ---: | ---: | ---: | ---: |
| impact | First crack ×6 | 12/36 | −1.72 | 10/18 | 5/6 |
| steps | Passing by ×6 | 0/36 | −3.75 | 11/18 | 5/6 |
| machine | Catch ×5, Hydraulics ×1 | 4/36 | −3.82 | 17/18 | 6/6 |
| weather | Shelter ×5, Front ×1 | 16/36 | −1.72 | 16/18 | 5/6 |
| creature | Chest ×4, Breath ×2 | 7/36 | −11.66 | 13/18 | 6/6 |

Of the 39 accepted edits, 14 changed layer mix and controls, 13 adjusted level, 11 rebalanced the lead layer, and one changed tone and space. Three rejected trials crossed the peak limit. No take triggered council dissent. The first choices with delivery warnings were cinematic impact, horror steps and minimal weather. The native diagnostic reproduced all 36 HF timestamps across 23 prints. In 24 cases the detector compared two quiet intervals separated by a louder one. Check the actual transition before changing an intentional break.

The three-take command took 0.82–11.21 seconds, with a median of 1.865 seconds. The five horror requests were slowest. These are observations from concurrent family runs on a development machine.

### Listening notes from beta

An agent auditioned 16 final WAVs as 24 kHz mono previews. Stereo measurements used the full 48 kHz prints. These are impressions from that review, with no human votes.

- **Lightning.** Minimal Shelter and Front give the strike a clear, abrupt pop with little rolling thunder. They measured −24.68 and −28.29 LUFS respectively, both already at −1.72 dBTP. Third-ranked Open air passed delivery but its rushing bed almost swallows the hit. The council measured 15.5, 25.1 and 3.8 dB of band lift respectively. In realistic Shelter the 4.2 dB lift also sounded weak. Try shortening the peak and building a lower following rumble.
- **Wet boards.** Realistic Passing by has a fast, uneven tread with several hollow plops. The council measured 12 rises spaced around 267 ms apart. The horror version gives the impacts a much larger metallic space. Blend more dry wood into the heaviest contacts.
- **Timber.** The first realistic break is sharp and hollow, with a metallic edge. Cinematic adds a short high pickup before the main hit. The third cinematic take adds conspicuous small trailing impacts. Check whether the support rings too long for dry timber.
- **Gate.** Realistic starts with a resonant pickup. Minimal goes straight to a convincing heavy slam with a smaller catch. In the third cinematic take a series of pitched taps draws attention away from the final movement.
- **Creature.** The high, smooth rising howl suggests a lighter source than in 0.5, but it can sound like a siren. The third realistic take has a distinct quieter reply. The council counted 13 spectral rises in the first realistic take, which sounded like a single flowing call. Treat rises as spectral changes, never a count of animals.

### Preference replay

A separate scripted check set `size` to 0.32 for realistic steps, then recorded a test comparison on `variety` between two disposable reports. The new file showed the new target at 77% and the prior size at 32%. Reloading both preferences changed the measured gaps. Reversing the same comparison was refused, as was using the file with game style. No personal preference file or human ballot was involved.
