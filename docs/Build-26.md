# Bloodsynth 0.10.1 · Build 26

## What failed

In build 25, Direct declined “a ufo picking up a cow in a field at night with crickets and other night sounds”. Compose rendered about 3.6 seconds of ambience. The planner found the background and missed the action.

[Director](Director.md) can now send a plain local request to the scene builder. A spacecraft scene can combine flight, a timed lift, a recorded animal and a separate night bed. A library match without a matching action gets the label **Closest recording**. A failed request keeps the previous selection and reports **No new take**. The local planner still has a limited vocabulary. For example, “a stampede of elephants” failed in a local creation test.

## Installed app check

Opened the installed app by name and pressed **⌘5** in a fresh window. No connected model was used.

| Action | Observed result |
| --- | --- |
| Submitted the original UFO request with Return | Take 1, Spacecraft, 14 layers, 8.8 s, −20.0 LUFS and −4.3 dBTP. Space started playback. |
| Used Tab and clicked Direct for “Boots crunch through gravel” | Take 2 played a sequence of crunchy footfalls. |
| Used Tab and Return for “A rubber ball bounces on concrete” | Take 3 played one short impact, about 0.3 s. |
| Pressed the left bracket key twice and played again | Take 1 returned with the original brief. The insects, rising tone and moo were audible again. |

No take was applied to the project. Auditioned the full exported scene separately. The lift uses pitch, level and stereo movement to suggest flight. The sound is stylized. There is no measured vertical position.

The installed executable also rendered the UFO request with seed 41 and six passes. Direct and explicit Compose produced identical WAV files. The listening copy, cue sheet, review and source credits are in **Documents → ChatGPT → Bloodsynth Listening Tests → 0.10.1 → UFO**.

## Regression checks and installation

- 476 native release tests passed. After correcting an unwanted motorcycle match for a running person, 15 focused tests passed. The final 200 revised [build 25](Build-25.md) Compose renders matched the previous audio byte for byte. This comparison checks for changes to existing audio. Prompt accuracy remains a separate question.
- The packaged Director check exercised successive requests, selection, failed input, project preservation, cancellation, apply and undo. The launch smoke check and strict signature verification passed.
- Launch Services listed only the stable installation in the user Applications folder. The previous build is in a private rollback directory outside search. The metadata importer read version 0.10.1 and bundle ID `local.bloodsynth.studio`. Both exact Spotlight searches returned no entries while the index reported read-only. Search visibility remains unverified.
