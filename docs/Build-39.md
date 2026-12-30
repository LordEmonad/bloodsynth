# Bloodsynth 0.17.1 · Build 39

Local Full edition for Apple silicon. [Bloodhound](Bloodhound.md) runs offline and the individual layers stay editable. Normal launch enables audio output with playback, recording and input arming stopped. The smoke test intentionally uses a silent mode. This local pre-alpha has no public upload.

## What listeners heard

Two AI reviewers independently listened to anonymous Full renders of 30 prompts, in opposite orders. They used the same audible criteria. Identical WAVs played once. Each reviewer heard 41 clips. A separate agent wrote the list and criteria before rendering. One dog request was identical to an earlier test and other topics overlapped. These are diagnostics on one seed and no human listener has validated the ratings.

| Reviewer and build | Clear | Partial | Wrong | No take |
| --- | ---: | ---: | ---: | ---: |
| A · 36 | 8 | 16 | 2 | 4 |
| A · 39 | 10 | 16 | 2 | 2 |
| B · 36 | 7 | 16 | 3 | 4 |
| B · 39 | 8 | 16 | 4 | 2 |

Both reviewers called seven of the same outputs clear in Build 39, up from five in Build 36. Removing the repeated dog prompt changes the individual clear counts to 8 → 9 and 7 → 7 out of 29. A sample this small with overlapping subjects provides limited evidence about the next user's prompts. The trial compares the entire builds, including rules and new sounds. It cannot isolate the effect of training.

- The dog bark and the lock followed by an opening door improved for both reviewers. Two requests that previously failed now returned audio, a stapler and a cartoon spring. Neither reviewer found the stapler fully convincing.
- Both reviewers preferred the old car start and keyboard. The fluorescent light and deliberately delayed balloon pop produced no take. The wizard's bolt resembled a metallic impact. The rocket sequence missed most of the action.
- The simpler wording “Three knocks on the door, two quick then one late” has the desired spacing. The longer “two quick ones and then a pause before the last” put the quiet phase after all three contacts.
- Twenty-eight prompts rendered. Twenty reports explicitly mentioned Bloodhound scoring. Twenty-six flagged an unresolved description detail. There were no detected clips, click warnings or signal flags in those 28.

See the [ratings, prompts and criteria](Bloodhound-listening.csv). A score of 2 means all important details were clear, 1 means an audible partial match and 0 means the wrong sound. A missing take is separate. Within each set the reviewer numbers identify independent listening passes. The same number across different sets can refer to a different reviewer.

## Development examples

Of the 60 prompts used in [earlier trials](Build-38.md), 49 produced the same audio as Build 38, nine changed audio and two previously missing outputs became playable. A new blind review of those 11 changes found six clear, four partial, one wrong and zero missing in Build 39. The same reviewer gave Build 38 one clear, four partial, four wrong and two missing. Nine requests improved audibly, one stayed clear, and the newly playable sponge still failed. We knew these examples during development. They stay outside the final 30-prompt comparison.

Five single drops and the accelerating drip sequence now use separate small impacts. A leak sustains a fine hiss. A thump before a cat hiss disappeared. A failed motor now cranks briefly, though the performance is short. In this 60-prompt replay there were six signals to audition for starts, tails or a detected step, including the tape peel and shutter. The tape peel had the single detected step. No clipping was reported.

## Reproducing a comparison

Use the same Full recording edition and a different output directory for each render. Run the same command with each build, substituting a prompt from the CSV. The example below uses the final local executable.

```sh
target/bloodsynth director new "A motorbike zooms past me from left to right" target/motorcycle-39 --seed 41 --passes 6
target/bloodsynth sound credits target/motorcycle-39/Cues.json
```

Keep the cue sheet, original audio, final audio, review and recording credits together. Listen to Take.wav without looking at filenames or scores. Core can give different answers because it lacks Full's recordings. No ratings feed directly into the app.

## Engineering checks

The final native release runs passed 196 selected Full studio tests, 165 selected Core studio tests, five sound checks and four bundle checks. The studio selections overlap. The first Full run found a Core-specific expectation in a new test. The Full edition contains a CC0 pressure release. The revised test verifies the allowed recording in Full, the procedural fallback when absent and exclusion of an attribution-required horse recording in restricted mode. Product behavior stayed the same through the correction.

The compiler check passed. Lint reported 42 pre-existing advisories. The release checkout matched the working source inventory of 1,106 Blood files outside the separate recording pack. Full identified 12,587 recordings and 28,264 cuts. This is an ad hoc signed local build.

The 200 Core fixture prompts all rendered without clipping, detected clicks or signal flags. Of those, 185 retained one or more unresolved details. Four demonstration WAVs matched the saved examples byte for byte. The release audit covered the linked inputs, the app bundle and six linker maps. Native window, workspace, preview, cancellation, apply and undo checks ran on this Mac. The workspace check exercised all 113 Rack instruments. Forge produced 1,000 distinct WAV hashes. The listening bench matched its fixture. These checks cover execution and signal behavior. They do not establish human preference or live latency.
