# Bloodsynth 0.10.0 · Private Mac preview · Build 25

## Listen before reading the grades

Open **⌘5 Director** and choose **Compose**. Try “A 50 g steel bolt dropped 80 cm onto oak bounces in a garage in 4 seconds”. Replace oak with carpet. Listen to the spacing, the weight of the contact and the release. Compare the draft and revision, then use **Apply** on a disposable project to inspect the score.

The private listening folder is **Documents → ChatGPT → Bloodsynth Listening Tests → 0.10.0**. Start with **Revised/Audit/Sampler.wav** for all available examples in the ten fixed slots. The first attempt in **Audit/Sampler.wav** omits one unavailable request. The five full reels and all available individual takes are in the same folder. See [how to reproduce the trial](Trial-0100.md) and [how Compose works](Compose-0100.md).

## Development observations

The following observations are from development builds, before the fresh trial.

The initial development bank changed during listening. We used separate prompts and the older 0.9 requests. The first steel-ball trial ran out of time after two clear clangs. Letting the flight calculation set the default duration made the tightening rhythm audible. Looking for a solid contact changed the bell-like ring into a heavier knock. A measured rain transition still sounded like a change of location. Weighting the similarity of the two recordings improved that example. A press sounded like several different machines until each cycle kept the same actuator and pressure release.

In the earlier challenge “a fire roars” triggered a creature vocalization. The cause now takes precedence over the verb in those cases. Bird flight improved when the scheduler kept a recorded flutter intact. Repetition and an incorrect sense of scale remain audible in some cases. A clip labeled as boots sounded like a wooden floor shifting. Comparing the uploader’s notes and the audio led to a revised catalog description. None of those development examples counts toward the 200 fresh requests.

## What is in the bank

| Library measure | Build 24 | Build 25 |
| --- | ---: | ---: |
| Recordings | 5,854 | 12,587 |
| Excerpts available as separate cuts | 14,718 | 28,264 |
| Other models | 2,753 | 2,753 |
| Total selectable entries | 23,325 | 43,604 |

The new bank contributes about five hours of prepared audio from 6,733 additional recordings. An independent ledger regenerated the [credits](licenses/field/Extended.md) exactly. Of the additions, 2,743 are listed as CC0 and 3,990 as CC BY 3.0. For the 394 additions from FoleySet, the CC0 classification relies on the collection’s documented selection and checks for conflicting evidence. We did not verify all original upload pages. See the [intake and listening notes](Archive-0100.md). Keep attribution records with anything based on these sources.

The baseline comparison uses the prepared mono excerpt at 48 kHz after trimming, conversion and level alignment. It cannot assess the omitted part of the source or recover a stereo image. [Field measurements](licenses/field/Evidence10.csv) give mean signal-to-noise ratio 34.26 dB and minimum 30.70 dB before calibration. The bounded gain adjustment improved the measured fit on 3,553 sources, subject to the separate validation check. Mean SNR became 34.28 dB. That small change is a reason to keep expectations about gain-only calibration modest.

Of the new recordings, 5,151 contributed 13,546 cuts. Replaying all 28,264 cuts with [the comparison tool](../tools/cut9verify.blood) gave distinct WAV hashes and no failed comparisons. The shortest interval was 3,328 frames and the longest was 246,016. Interior SNR averaged 34.30 dB with a minimum of 30.22 dB. This measurement excludes the first 96 and final 576 samples at the edit edges. The total 813,923,328 cut frames are parts of existing recordings. Do not add them to the independent recording duration.

## Local listening challenge

We froze [200 requests](../fixtures/Director0100/Briefs.tsv) before rendering either build. Each prompt went into local Director as written, with seed 41 and up to six passes. No provider, family hint or selected target entered the request. The test used 40 requests per family. Missing results count against the build. The listening folder keeps the first 0.10 attempt at its root. **Revised** is a regression test on known requests after listening and making changes.

On the first attempt all 197 available prints survived a second clean build byte for byte. Soloing all 1,221 cues and recombining each timeline reproduced every final print exactly. In 155 takes at least two recording IDs each contributed within 20 dB RMS of the mix. This threshold can miss short details and cannot establish that two sources are perceptually distinct.

## Connected access

The connected check used a disposable example and a directed gate-and-rain request. ChatGPT returned `director.compose` and `inspect.hearing`. The saved project reopened and the original example stayed unchanged. The preview, reopened Cues print, saved-plan replay, local brief and fixture recipe all matched sample for sample. The live file retained its request while offline replay recorded “Local plan”. Inspection matched. The change to project history also changes the file length and checksum.

The provider check establishes that a connected client can call these tools for that scene. It does not test autonomous judgment across all five families or prove that a remote model heard the waveform. Local Director renders and evaluates the sound. See [operation parameters](Director-operations.md) for the physical controls and source inspection tools.

## What the agents heard on the first run

The reviewers heard full takes under shuffled IDs, in consecutive 48 kHz stereo segments at 16-bit monitoring precision. They wrote an impression before comparing it with the request. Each reviewer covered part of the set. These are development assessments. No independent human panel was involved.

| Family | Strong | Partial | Miss | Unavailable |
| --- | ---: | ---: | ---: | ---: |
| Impacts | 4 | 24 | 12 | 0 |
| Footsteps | 8 | 26 | 5 | 1 |
| Machines | 2 | 26 | 11 | 1 |
| Weather | 5 | 30 | 4 | 1 |
| Creatures | 4 | 28 | 8 | 0 |
| Total | 23 | 134 | 40 | 3 |

“Strong” means a plausible main event and at least one supporting detail. “Partial” means some part of the action came through but something important was missing or distracting. The trial falls well short of an ambition of 60 strong takes per hundred.

The marble in a lunch box (037), gravel accelerating into a sprint (056) and two wolves answering (167) conveyed their actions well. Several machine requests produced a credible motor followed by a conspicuous unrelated slam. The agent heard the same heavy footsteps for the cat on paper (066) and the frog jumping into water (198). Those files were identical. The ball drops from one and three meters (007 and 008) had the same 550 ms first gap.

A separate concealed-order comparison of 20 matched pairs favored 0.10 eleven times and 0.9 eight times, with one tie. Within 0.10 the edit beat its original twice, lost once and tied 17 times. Prior exposure to full takes may have made some comparisons identifiable. There is little evidence here that the automated score predicts creative preference. In particular, fixing loudness can improve an objective check while leaving the wrong machine or an extra footfall in place.

## Rerunning the same 200 requests

We corrected written measurements, added a swing clock and weather dynamics, and adjusted action and source selection. These changes produced 16 changed prints and three new prints. The other 181 matched the first attempt byte for byte. The team listened to each changed or new print with its request known. Keep the [trial method](Trial-0100.md) with the results.

| Measurement | 0.9 | First 0.10 | Revised 0.10 |
| --- | ---: | ---: | ---: |
| Available out of 200 | 188 | 197 | 200 |
| Matched intended family | 167 | 181 | 184 |
| Distinct WAVs | 168 | 192 | 200 |
| Distinct parent recordings used | 291 | 383 | 392 |
| Used at least two recording IDs | 188 | 167 | 175 |
| Passed combined audio checks | 180 | 190 | 192 |
| Exact peak counts at 18 dB out of 20 | 7 | 7 | 7 |
| Weather changes of at least 3 dB in requested direction out of six | 0 | 0 | 6 |
| First rebound gap from one meter | 180 ms | 550 ms | 700 ms |
| First rebound gap from three meters | 180 ms | 550 ms | 1,220 ms |

The two heights now differ by roughly the square root of three, as expected for similar contact and flight under gravity. The impacts still sound hollow. The weather check detects an energy difference and can be satisfied by a fade. The count detector can mistake echoes for actions. The church and booth energy widths of 490 and 170 ms support a difference in sustain, without establishing the acoustics of either space.

The revised arrangements included 1,248 cues. Solo renders summed exactly to all 200 prints. No cue was silent, 17 were very weak and 163 mixes contained two different recordings within 20 dB RMS of the mix. The final prints passed the combined checks 192 times, up from 103 before revision. Ninety changed from fail to pass and one (103) regressed. Check 012, 016, 026, 028, 060, 103, 129 and 198. No revised print clipped, exceeded −1 dBTP or fell below −60 dBFS RMS.

### What I would fix next

The listener should hear the same object throughout a scene. For a machine, isolate the switch, changing load and release of one mechanism. For a moving animal, match the weight and cadence of its body and the width of its flight strokes. Test whether listeners can identify the object, action and location separately on new requests. Keep an unchanged option whenever the cheaper edit just raises the level.

The revised rain build (121) and wall trickle (157) are useful. The cat (066) pounds through the paper. The swing (097) has hinge squeaks after an extraneous low sound. The creek (150) and flood (160) have almost the same scale. The chicken (178) and raven (199) have very similar wing noise. The frog (198) now makes a small click before the splash, without a convincing croak. Two different waveforms can still convey the same wrong idea.

## Engineering checks on this Mac

Blood 0.0.23 checked a clean source snapshot. Lint returned the same 41 existing advisories. Native tests passed in debug and release in package groups. The main run covered 414 Studio, 52 app, 61 sound and 686 other cases in each mode. After the listening changes the Studio run passed 415 in each mode. The compiler checks used isolated caches. The toolchain remains outside source control.

Six release maps and three real-time IR checks passed. The native app smoke test, Director worker, cancel, apply and undo, window and picture checks passed. The listening benchmark matched the saved fixture. The workspace check ran 23 Rack edits, 23 visits to Mix and 12 master comparisons. Glasshouse plus three proposal workflows passed project reload, strict analysis and game verification. Each proposal replay reproduced its project and WAV. Two minutes of silent offline endurance covered 127,541,248 frames. This is a short stress test.

The bank audit rendered 43,987 examples across all 43,604 keys (2,710,392,912 frames) with zero near-silent or over-full-scale results. The report matched the pre-revision audit exactly. The final process reached 1,276,936,192 bytes maximum resident size as measured by macOS. In a separate check, we exported five instruments as Blood, compiled the code and compared their WAVs with direct model renders. All matched byte for byte. See **Instruments** in the listening folder for the code and prints.

The five local structured examples used model search, composition, layer inspection and mix inspection. Each saved project reopened with identical audio. Each saved plan replayed to the same project and WAV. The CC0-only steps example listed no CC BY recording. Keep the saved project’s attribution records with its renders.

The [Bloodshot checks](Shared-audio-checks.md) covered the legacy inventory, all models, the saved connected example and 397 trial renders. Both applications produced identical audio on every comparison. Separate work in the film checkout invalidated the first attempts at rebuilding the tools. We verified in an isolated snapshot of the generated combined source.

### Performance and scope

The median revised command completed in 0.31 seconds. While compiling in parallel, request 112 (a sewing machine) took 23.38 seconds. After compilation three retries took 0.54, 0.55 and 0.34 seconds and reproduced the same WAV. This does not establish why the outlier happened. An additional moving motorcycle scene took 0.50 seconds with 56,967,168 bytes maximum resident size. Six accelerating boot steps took 0.44 seconds with 45,858,816 bytes. These timings cover CLI creation and writing the output folder on this Mac.

This preview changes the standalone app. Installed AU, VST3 and CLAP builds are unchanged. It does not establish independent listener preference, all-night stability or production readiness. Narration remains deferred.

### Muted device tests

At 44.1 kHz with 512-frame buffers, the history check crossed the one-minute wrap, replayed exactly and reported zero late callbacks, allocations, copies or faults in 5,344 callbacks. All 100 restarts passed. Ten synthetic recall requests reopened correctly. The 210-update window stress test included 31 resizes and ten seeks. The deliberate queue overload rejected 192 commands, retired the accepted commands and acknowledged the cutoff. There were no late callbacks during this run. Device inventories matched before and after. No microphone was used.

The larger catalog comes with a storage cost. The release executable grew from roughly 575 MiB to 1.2 GiB. A fast warm search does not measure the first launch, macOS verification time or memory use during a long session.

## Local installation

The installed ad hoc signed bundle is **~/Applications/Bloodsynth.app**, version 0.10.0, build 25, identifier `local.bloodsynth.studio`. Its 74 help documents, fixture directories and recording credits were checked before installation. The previous signed build 24 is in **target/preview0100.noindex/delivery.noindex/Build-24**. The installed binary reproduced the saved gate example, full catalog and all four artifacts (draft, print, cues and review) for 007, 008, 052, 097, 157 and 198. Launch by name opened the installed executable. We inspected Director’s waveform, layer list and meters, and left the active unsaved session open. The interactive gate example was not repeated in that session.

Launch Services resolved the stable bundle only. The Spotlight importer read the correct identifier and version. The live volume index reported read-only and neither exact filename nor identifier query returned the application. The rollback was absent from both queries. Keep BS-X.97 in progress until both Spotlight searches resolve the stable app. No system indexing settings were changed.
