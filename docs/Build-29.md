# Bloodsynth 0.12.0 · Build 29

Apple silicon Mac standalone alpha candidate. These checks used one M3 Pro with 18 GB, Blood 0.0.23 and the local audio engine. The [ten-minute test](Alpha.md) is a good starting point. Keep the app and a backup of any session created with an earlier build.

## What a new user can do

[Describe a sound](Welcome-0120.md) offers eight editable ideas. Make a take, hear it, load a suggested change, compare versions and put the chosen one into Cues. **Original plan** shows evidence and open questions for each event. **N** steps through uncertain details. A [mapped note](Understanding-0120.md) is a claim about an assignment. Check it against the audio.

**⇧⌘I** in Director saves a local Markdown report. Its generated fields use counts, fixed labels and the recording edition. The test checks that user text, take names, linked filenames and provider details stay out of it. No automatic submission is connected.

## Core and Essential checks

- The Core rehearsal used the pinned local compiler and an isolated source tree without recordings. The final check passed. Lint returned 42 advisories. Five sound tests and 18 Studio tests passed in native release mode. The Crossing print had 334,856 stereo frames at 48 kHz. The hosted CI job has yet to run.
- All eight Core examples returned editable takes at seed 41 with six passes. No clipping or ceiling flags were reported. The highest true peak was −1.604 dBTP. A missing-library check identified all 17 unavailable keys in an older project without changing the file.
- Essential has 238 performances and 548 cuts. All eight examples returned editable takes. The local Director diagnostic compared two routes, applied an edit, checked undo and project recall, and exercised cancellation. Five further create, apply and reopen cycles covered the five families.
- The [edition builder](Edition-0120.md) rejected a changed byte, truncated block, altered manifest, symlinked block, altered notice, overlapping selections and an existing destination. The two disjoint packs together verified all 12,587 performances. The [distribution review](Distribution-0120.md) documents the outstanding source questions.
- A stereo check found that the original decoder duplicated mono into both channels even after an explicit pan instruction. New recorded cues and pan edits now apply placement in the shared decoder. A native test covers a full voice, an excerpt, the center setting and legacy playback. In a separate set of 12 Essential prints, opposing static directions changed the louder side and opposite walks reversed their progression.

## Listening and limitations

The generated rain and two barks make the exercise possible without a pack. The synthetic dog still sounds stylized. A recorded bed originally switched from sheltered rain to windier drizzle midway. Matching those conditions more carefully made the transition less conspicuous. Counted footsteps can sound repetitive, and a source labelled with the right animal can include a second call.

Use Director's open take or a Studio project to revise an event by name. A bare cue sheet lacks the saved interpretation needed for some conversational edits. Number words, exact times, pronouns and negative instructions are still fallible. A whole unsupported request can be declined. The app may preserve parts of a mixed request but miss details. This is experimental sound design. Judge the result with your ears.

The standalone build is locally signed. Distribution signing, notarization, public availability, independent first use, live provider quality and real DAW recall remain outside this qualification. No plug-in is installed with the standalone app. See the [private full-build procedure](release.md) and the previous [build 28 report](Build-28.md).
