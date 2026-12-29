# Director 0.10 · 200 new requests

## What this measures

Can local Director turn an unfamiliar English request into a plausible sequence of sounds? Can it make the result more convincing by revising it? Can it handle situations the previous build missed? The [challenge](../fixtures/Director0100/Briefs.tsv) contains 40 requests in each of five families. Impacts, footsteps, machines, weather and creatures all include timing, material, motion or acoustic details. For imaginary creatures, listen for an intelligible action and plausible physical behavior.

The four columns are ID, intended family, request and listening criterion. There is no header. Every request is unique, and none repeats a full request from the 0.9 challenge. Some actions and objects recur. A source recording may already contain a requested event. The test cannot prove that every event is new to the entire collection.

The fixture was frozen at 21:47:29 UTC on 28 December 2026, before the 0.9 baseline or the 0.10 candidate was rendered for these requests. It is 20,994 bytes. The audit checks its BLAKE3 digest before creating outputs.

- SHA-256 `aea9b7c495e2c5365699bbca39106d790a6694e8f373f887f75543ee309c471f`
- BLAKE3 `074017b6a9471cc044f4a51876606729f484e184166f9a587f90ba9bdf72eb34`

Only the request enters Director. Rendering uses local Compose, seed 41, up to six passes and no provider, target recording, hand-selected layer or listening note. Keep the first run, including refusals. Count all 200 requests in each build. An unavailable output may reflect an unsupported request, a CLI failure or an invalid print. Consult the command logs before attributing a cause. A later run of this same set is a regression test.

## Listening protocol

Play the complete 48 kHz stereo takes from `Audit/Blind` without viewing requests, families, source keys, edit reports or the order key. The tool sorts the canonical waveform digests and assigns new numbers. Equal waveforms remain separate entries. Record a first impression before checking `Audit/BlindKey.tsv`. Compare the event to the request and listening criterion. A sound can be technically clean and still fail this test.

| Grade | Criterion |
| --- | --- |
| Strong | The main cause and at least one further requested detail are audible in a plausible sequence. There is no major distraction. |
| Partial | A meaningful part comes through, with a missing or implausible detail, action or relationship, or a distracting artifact. |
| Miss | The main event is unrelated or unrecognizable, or the sound is too compromised to use. |
| Unavailable | A complete valid print is missing. |

The development reviewers are agents. They know the overall purpose, and the fixture author knows the pool of prompts. The listening conclusions have no independent human panel or calibrated monitoring. They should guide review and further work. The full reels in `Audit` use the original family order. `Sampler.wav` uses preselected requests 006, 031, 048, 072, 093, 118, 133, 157, 166 and 194. Reels preserve the original sample values, inserting 600 ms of silence after each take. A missing print is marked and skipped.

### Two listening comparisons

- [The pairing tool](../tools/trial10_pairs.blood) compares the initial print with the revised take in `Audit/Pairs`. Separately, `Comparison/Pairs` compares the 0.9 final with the 0.10 final. Read the corresponding `Pairs.md` for the request. Choose first, second or tie and note the audible reason before viewing either `Reveal.tsv`.
- The primary IDs are 006, 013, 026, 031, 048, 056, 062, 072, 083, 093, 106, 118, 123, 133, 147, 157, 166, 173, 183 and 194. Each comes from a different ten-row block. If either print is absent or a pair cannot meet the level criteria, move forward one row at a time, wrapping inside that same block. Always list the primary and actual ID. No substitution changes the full test denominator.
- Both comparisons use the high bit of a byte in the final waveform digest to choose order. The edit comparison uses byte zero and the version comparison byte one. The louder print is attenuated to the quieter integrated level. Both are attenuated further when needed to reserve at least 3 dB of true peak headroom. After measuring the adjusted copies, reject any pair with over 0.1 LU mismatch or a peak above −3 dBTP. A 700 ms silent gap separates the two prints. There is no compression or trimming. Similarity to a take heard earlier or a familiar sonic trait may still give away an identity.

## Technical checks

[The audit](../tools/trial10.blood) accepts local Compose reports with empty model names, seed 41, at most six passes, a readable score and complete finite 48 kHz stereo audio for both the first and final prints. Reported lengths must match the WAVs. Optional `Seconds.txt` gives wall time per command. An empty timing field means no valid reading.

- The shared audio package independently checks both prints against −20 ± 6 LUFS and a −1 dBTP ceiling, plus channel correlation, DC, clipping and steep edges. A sharp attack can trip an edge flag. These checks say little about physical authenticity.
- The tool hashes both WAVs after re-encoding stereo floats in one common layout. This eliminates differences due solely to headers. For equal lengths, fit a nonnegative gain. A residual RMS within 0.00001 of final RMS counts as a level-only change. Identical samples count separately. A different hash does not establish audible novelty. `Comparison/Compare.tsv` reports the same test between builds for every available pair.
- [The solo check](../tools/trial10_stems.blood) replays each cue with its time, length, controls and full timeline intact. It adds the isolated layers in score order and checks sample identity and maximum error. Only takes within one millionth of full scale contribute to the source presence counts.
- Group recorded excerpts by parent Freesound ID, including whole recordings and cuts. Group repeated synthesized voices by key. Sum each group's waveforms before comparing its total stereo energy to the mix. A group within 20 dB RMS counts as substantial. Silent cues are flagged separately from weak cues below −40 dB relative to the mix or below an absolute peak of 0.00001. A quick click may be important despite its low energy. Overlap and masking can hide a powerful layer.
- Review the [FSD50K](licenses/field/Archive.md) and [FoleySet](licenses/field/Record.md) credits and all accompanying source ledgers and extension credits before using a recording. Preserve the complete credits directories with these private listening materials.

## Independent timing checks

The [timing check](../tools/trial10_timing.blood) uses the rendered stereo samples alone. Its requests and thresholds were specified before checking the results. The 0.9 final, 0.10 initial and 0.10 final prints are measured separately. Keep the following checks separate from listening grades.

- Requests 001, 002, 020, 021, 023, 028, 038, 041, 047, 054, 059, 068, 071, 090, 099, 120, 161, 162, 166 and 191 ask for a specific number of primary contacts or calls. Four are single-event controls. Count prominent peaks of a 30 ms moving stereo energy sum every 10 ms. Require a rise from a trough within 100 ms to at least four times the energy. Treat the region before the clip as silent. Merge peaks closer than 100 ms, retaining the stronger one. The nominal count uses peaks within 18 dB of the strongest. The sensitivity check also requires the correct count at 12 and 24 dB.
- For 121, 129, 150 and 160 the weather should build. For 142 and 149 it should subside. Compare equal length windows approximately 10–40% and 60–90% through each print, using complete tenths rounded down to 10 ms. Count changes of at least 3 dB in the expected direction.
- Compare the first two detected peak times in 007 and 008. For a similar bouncing object, a greater initial drop suggests a longer first rebound. For 020 and 021, compare the interval between 10% and 90% of accumulated energy. Expect a longer interval in the church than the booth.

These are coarse observations. An echo can create an extra count. A sustained tone can mask a second hit. A fade can dominate an energy trend. A wider energy distribution need not be reverberation. Report these limitations even when the measurements agree with the request.

## Repeat locally

Use a private workspace ending in `.noindex`, the pinned Blood compiler and an isolated offline cache. Set `old` and `new` to the absolute paths of the verified local 0.9 and 0.10 CLI builds with their corresponding libraries. Start in the Bloodsynth checkout. Preserve raw takes, logs, credit records, audit outputs and version identifiers together.

```sh
set -e
root="$PWD"
briefs="$root/fixtures/Director0100/Briefs.tsv"
work="$(mktemp -d /private/tmp/bloodsynth-0100.XXXXXXXX)/Trial.noindex"
mkdir -p "$work/pkg" "$work/tool" "$work/Final/Takes" "$work/Baseline/Takes"
cp -R pkg/audio "$work/pkg/"
cp tools/trial10.blood "$work/tool/main.blood"
cp tools/trial10_*.blood "$work/tool/"
printf '%s\n' 'Workspace { toolchain:"0.0.23", members:["pkg/audio","tool"] }' > "$work/workspace.blood"
printf '%s\n' 'Package { name:"tool", entry:"tool.main", caps:[.Fs,.Env,.Stdio], deps:[Dep {name:"audio",caps:[.Fs]}] }' > "$work/tool/package.blood"
cd "$work"
export BLOOD_OFFLINE=1 BLOOD_CACHE_DIR="$work/cache"
blood check
blood lint tool
blood test --engine native tool/trial10_tests.blood
blood test --engine native --release tool/trial10_tests.blood
blood build tool.main --release -o trial10
shasum -a 256 "$briefs" "$old" "$new"
for run in Baseline Final; do
    synth="$old"
    if [ "$run" = Final ]; then synth="$new"; fi
    cp -R "$root/docs/licenses/field" "$run/Credits"
    while IFS="$(printf '\t')" read -r id family request criterion; do
        "$synth" director new "$request" "$work/$run/Takes/$id" --compose --passes 6 --seed 41 > "$run/$id.log" 2>&1 || printf 'Review %s %s\n' "$run" "$id"
    done < "$briefs"
    ./trial10 "$briefs" "$run/Takes" "$run/Audit" || printf 'Inspect %s\n' "$run"
done
./trial10 "$briefs" Final/Takes Final/Comparison --compare Baseline/Takes || printf 'Inspect comparison\n'
./trial10 "$briefs" Final/Takes Final/Timing --timing Baseline/Takes || printf 'Inspect temporal checks\n'
./trial10 "$briefs" Final/Takes Final/Solo --split || printf 'Inspect solo export\n'
for sheet in Final/Solo/*.json; do
    "$new" sound sheet "$sheet" "${sheet%.json}.wav"
done
./trial10 "$briefs" Final/Takes Final/Presence Final/Solo
```

Each output directory must be new. A nonzero exit can mean missing takes or a failed audit. Confirm file counts and inspect the rows before quoting results. Neither the authoring process nor this tool needs an external provider.

### Combine listening notes

[The ratings tool](../tools/trial10_ratings.blood) accepts four headerless tab-separated files in a notes folder. `First.tsv` covers masked numbers 001 through 100. `Second.tsv` covers 101 through the last available print. Each row gives the three-digit masked number, first impression, lowercase grade and rationale. `Edits.tsv` and `Versions.tsv` use the actual three-digit ID of each played pair, a choice of `first`, `second` or `tie`, and an audible reason. Commit the choices before checking the order. The tool validates the keys and keeps absences in the table.

```sh
./trial10 "$briefs" Final Final/Listening --ratings Notes
```

Keep `Listening/README.md`, `Results.tsv` and `Votes.tsv` with the original notes and audio. A repeated run with the same listeners or material cannot establish generalization to unfamiliar requests.
