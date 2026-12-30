# Recording editions

The source tree includes the synthesizer, learned models, selection metadata, credits and a deterministic pack builder. New checkouts contain zero playable Field recordings. The Mac app never downloads a bank or reads pack files on its audio thread. Each executable contains the selection used at build time. Keep the matching app for old projects.

| Build | Recordings | Derived cuts | All library entries | Recording coefficients |
| --- | ---: | ---: | ---: | ---: |
| Core | 0 | 0 | 2,820 | 0 B |
| Essential | 238 | 548 | 3,606 | 22,247,051 B |
| Full | 12,587 | 28,264 | 43,671 | 1,218,505,515 B |

The current Core catalog includes 67 generated gestures, including the [latest nine](Synthesis27.md). The totals for Essential and Full are projections from Core plus the listed recordings and cuts. Only Core was verified for this update. The library counts exclude Director’s 82 additional stock sounds.

Core uses synthesis when an eligible recording is unavailable. Listen for substitutions, particularly with creatures and specific materials. The plan can mark estimates. Some choices can still be wrong without a warning.

## Build one edition

Use a fresh source tree with Blood 0.0.23 and its matching store. Run **one** preparation command at the root. No pack is required for Core.

```sh
blood run --release tools/pack12.blood -- prepare
```

For a local Essential build with a supplied pack, use these commands in a separate checkout. Replace the example path with the local folder containing your pack.

```sh
library="/path/to/Libraries"
blood run --release tools/pack12.blood -- verify "$library/Essential.bspack"
blood run --release tools/pack12.blood -- prepare "$library/Essential.bspack"
```

The privately retained Full build uses both complementary packs in one preparation.

```sh
blood run --release tools/pack12.blood -- prepare "$library/Essential.bspack" "$library/Expansion.bspack"
```

Continue with [Build the Mac app](../README.md#build-the-mac-app). Once generated, the edition is local to that source copy. The tool refuses an existing `sound/records12` folder. Keep a separate build tree per edition. The prepared folder is ignored by Git. Avoid editing it, copying it into a source release or combining partial builds by hand.

## Check a project before opening it

```sh
target/bloodsynth sound edition
target/bloodsynth sound edition ./MyScene.bloodstudio
target/bloodsynth sound edition ./MyTake/Cues.json
target/bloodsynth sound credits ./MyScene.bloodstudio
```

The first command reports a selection ID and library counts. The file forms list required Field and cut keys, including original recordings behind printed layers. A project check also visits saved takes and the previous Cues state. A missing key returns a failing status and a list. An invalid document can fail before a list is available. The check reads the selected file, leaves linked audio unopened and can flag linked layers. It does not test whether those paths resolve or validate the entire session.

If any key is missing, use the original edition or another containing those exact keys. Export a WAV there for playback in Core. A project that uses only installed keys can travel to another edition. Creating a new take in another edition may change the source selection even with the same seed. Keep the saved cue sheet for repeatability.

## Format and review

A pack is a directory. Its canonical ordered `Contents.tsv` maps fixed ordinals to keys, sizes and BLAKE3 digests from the two pinned evidence ledgers. Numbered `.bsd` files concatenate the selected codec strings for each corresponding block of at most 24 rows. Three archive notices accompany every pack. The tool checks the two ledger hashes, notices, membership, lengths, eligible characters and individual digests before publishing generated Blood files by local rename. It accepts up to eight disjoint packs. Unused files are never executed. For distribution use the separate [archive review](Distribution-0120.md), which also checks for extra files in Essential.

For an authorized local archive, `archive SOURCE NEW_PACK KEYS` reads a prepared Full `sound/records12` directory or the former source bank and writes a new pack. KEYS is one canonical parent key per line. Append `omit` for its complement. Omitting both the list and flag exports all parents. Keep the original files until both resulting packs verify and the combined edition ID agrees with the original. A failed operation can leave a private staging folder for inspection.

A matching digest confirms data identity against this checkout. It cannot determine whether sharing a selection is permitted. Preserve [the original notices](Distribution-0120.md) and any project-specific credits. Expansion stays private.

## Stereo playback across versions

New Director recordings and excerpts carry an optional `field_pan` setting. Earlier builds stored the pan control on these layers but played the direct recording centered. Build 29 keeps that behavior on recall when the flag is absent. Adjust the layer's pan in Cues to use the new stereo placement. The change applies to that layer. Keep an original copy for older builds because their strict readers may reject new fields. Update both hosts before exchanging new cue sheets.
