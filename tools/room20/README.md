# Bloodhound Listening Room

This local Mac companion compares pre-rendered Director effects. Open **Bloodhound Listening Room** from Applications. The 0.20.0 session has 107 trials and 138 playable files. Trial order and A/B assignment are randomized. Some requests recur with different seeds. Neither the request nor the version appears when a trial opens. The first trial has identical audio. Score A once for both versions. There are 31 trials where the versions produced different audio.

- Press **A** or **B** to hear a take. Click its waveform to replay or stop. **Space** stops playback when the note field is inactive.
- First write what you think made the sound and what happened. Press **Return** to leave the note field. Press **P** to show the prompt. **1** is a miss, **3** is recognizable but flawed and **5** means it sounds real and fits the request. Click a selected score again to clear it. Both takes may receive the same score.
- A note alone counts. Specifics help, for example “I hear three knocks but the third needs a longer pause.” Press **Return** to leave the field. Notes stay independent for A and B. If the versions produced identical audio, A covers both.
- **Reveal versions** shows which build played. The labels hide again on the next request. Left and right arrows move between prompts. Select a segment in the progress bar to jump.
- Each available take needs a score or a note for that prompt to count as reviewed. The green progress markers show completed prompts. Partial work saves as you go. **⌘S** retries a failed save.

**Ratings folder** shows the local file in Finder. It lives at `~/Library/Application Support/Bloodsynth/Listening Room/Bloodhound-42.json`. Builds 40 and 41 keep their own filenames. The file stores the prompt, listening criterion, take identifiers, build labels, scores, notes and current position. No server or account is needed. The app never uploads notes, fits weights or changes a Director project. A missing or mismatched session cannot overwrite previous results. A score of zero in JSON means unrated.

## Build and check a private copy

Keep the main Studio source intact. Start with a disposable Core copy under a directory ending in `.noindex`, using the [pinned offline setup](../../README.md#build-the-mac-app). In **that copy only**, remove the final `pub fn main()` function from `studio/main.blood`. Leave the namespace and preceding functions in place. Place [room20.blood](room20.blood) and [room20_window.blood](room20_window.blood) in the copy’s `studio` directory. The listener has its own main function.

```sh
blood check
blood lint
blood build studio.main --release -o target/listener
```

Package that binary as `Contents/MacOS/ListeningRoom` with identifier `local.bloodsynth.listeningroom`. Copy the icon, licenses, credits, WAVs and `Session.json` into Resources. Keep the WAVs at the root of Resources and use 48 kHz stereo. Each trial contains two clip entries. Use an empty filename when no take exists. For an identical pair set both versions to `Both versions` and provide just the first file. Start all ratings at zero and all notes empty. The session and WAVs for this local listening round are separate from the source. Sign and verify the complete app. Run the packaged executable with `--room-check NEW_SCRATCH_DIRECTORY` before installing it. That command decodes the set, exercises a muted play and stop, writes test feedback, reloads it and saves a proof image. Use a fresh directory.

## Assemble and review paired renders

Use a separate Core copy with [match21.blood](match21.blood) and [room20.blood](room20.blood) in place of the window entry point. Build it as `target/match`. In the private study folder, run `/absolute/path/to/target/match Study.tsv Blind 9879701` with a new destination. Each input row has six tab-separated values in order. Supply the group and case ID together, seed, prompt, criterion, old directory and new directory. Each render directory contains `Take.wav`. A dash marks an absent side. Keep pairs missing both sides in `Missing.tsv` and count them in the end-to-end results. Retain the original WAVs separately. Package only the new audio, blank session, required credits, icon and licenses.

Reviewers receive only the filenames in `Blind.txt` and audio under `Audio/` until they have written their guesses. Each guesses file contains filename, guess and naturalness from 1 to 5. Then give each reviewer `Reveal.tsv` and collect filename, final score from 1 to 5 and a reason. Use tab-separated rows without headers for both files. Keep the key private until scores are locked. Run the following from the source root with `B` set to the absolute private Blind directory.

```sh
blood run --release tools/room20/report21.blood -- "$B/Key.tsv" "$B/ScoresA.tsv"
blood run --release tools/room20/report21.blood -- "$B/Key.tsv" "$B/ScoresA.tsv" "$B/ScoresB.tsv" "$B/ScoresC.tsv"
blood run --release tools/room20/debrief21.blood -- "$B" > "$B/Notes.md"
blood run --release tools/room20/identity22.blood -- "$B" > "$B/Identity.tsv"
```

The second report uses the median score per file. In Build 42, D covers 48 familiar prompts, H and V cover 52 new requests, and S repeats 12 H requests at another seed. Five runs failed on both versions. Include those when reporting success over all 112 runs. An identical pair counts once for each build. On a changed pair, two ratings at or below 2 count as both weak, including a 1 versus 2. The debrief joins all three sets of first guesses and comments to the private version key. It contains spoilers.

The [paired analysis](identity22.blood) counts playable takes with at least two votes for each criterion. `natural4` uses the first naturalness ratings. `joint4` uses the final ratings after prompt reveal. `paired4` and `paired5` require each qualifying listener to clear the threshold twice. `natural4jointLow` requires each qualifying listener to give at least 4 initially and at most 2 after reveal. Only the joint rating includes fidelity to the request. Keep this interpretation separate from exact verbal identification.

## Optional research build

In another disposable copy as above, include [room20.blood](room20.blood) and [confidence20.blood](fit/confidence20.blood) without the window entry point. The research binary takes four explicit paths. It can read the room format, and the rating field is its sole feedback input. It skips unrated clips and ignores note contents. Use separate data with shared prompts and exact WAV duplicates removed across the split. Keep notes and ratings private.

```sh
blood build studio.main --release -o target/confidence
target/confidence FIT_LOG FIT_WAV_FOLDER EVAL_LOG EVAL_WAV_FOLDER
```

The tool fits an intercept, a language model with three predictors and a model that adds four measurements of the audio. It prints coefficients and evaluation results. No weights are installed. The [Build 40 study](../../docs/Build-40.md) used only prior AI judgments for training.
