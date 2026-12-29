# Director 0.9 · 100 new sound requests

## What this test asks

Can local Director assemble an unfamiliar event from recorded and synthesized parts, and does the result convey the request? The five groups cover impacts, footsteps, machines, weather and creatures. Each request needs several details such as a shifting surface, a second moving part or an acoustic space. Some creatures are imaginary. Their physical plausibility and the requested action are the criteria.

[Briefs.tsv](../fixtures/Director090/Briefs.tsv) contains 100 headerless rows, each with a three-digit ID, intended family, English request and listening criterion. There are 20 requests per family. The evaluator reviewed the 0.8 catalog vocabulary while writing the requests. Each describes a combination of sounds or conditions rather than asking for an exact library key. A source recording may incidentally contain more than one of the requested details. The fixture cannot establish that an equivalent real recording is absent from the entire collection.

The set was frozen at 20:46:36 UTC on 28 December 2026, before the first 0.9 render of this test. Its SHA-256 is `c3154ec973b6a61db379d096ea72f161e05da63a06fba78d1f64130d916dcb44`. The audit also checks its exact BLAKE3 digest. Give Director only the third column. The intended family and the criterion stay out of the request. Run each once with seed 41 and up to six local refinement passes. Keep refusals in the denominator. No provider, target WAV, manual layer selection or listening notes enter the rendering process.

## What to hear

Listen to each full take with its name and cue sheet hidden, in the order produced by sorting on the digest of the canonical WAV. Record the first impression before comparing it to the prompt. On review, listen for the main event, the other physical details and how they fit together. A clean sound can be the wrong sound. The fixture author performs this review as an agent. Familiarity with the pool of requests and monitoring conditions can influence the results. This is a development assessment with no independent human panel.

| Finding | Listening criterion |
| --- | --- |
| Strong | The main cause and at least one other requested detail can be heard as a coherent event. Timing and audible space fit the brief, with no major distraction. |
| Partial | A meaningful part comes through. A key action, material, relationship or room is missing or implausible, or an artifact distracts from the event. |
| Miss | The main sound is unrelated or unrecognizable, or the result is too compromised to use. |
| Unavailable | The request did not produce a complete valid result. |

The quick reel uses IDs 003, 010, 024, 031, 045, 058, 061, 079, 087 and 097. They were selected before playback. Full reels preserve each family's original order. Each reel uses unmodified stereo samples at 48 kHz with 600 ms of silence between takes. A machine-measured difference between the starting print and the final take cannot establish that a listener prefers the result.

For those same ten requests, `Audit/Pairs` contains comparisons with 700 ms between the two versions. The tool lowers the louder print to the quieter print's integrated LUFS, then attenuates both further if needed to reserve 3 dB of true-peak headroom. The high bit of the final waveform's canonical BLAKE3 digest assigns the playback order. Compare how well each version conveys the request and mark first, second or no clear preference before consulting `Audit/Reveal.tsv`. A prominent difference can still be a tie. These paired copies only change gain. The key lists measured loudness and true peak after the adjustments.

## Technical checks

- The [audit](../tools/trial9.blood) accepts complete local Compose takes with readable cue sheets and reports. It decodes both WAVs and checks their format, length and finite samples. It reads timing from optional `Seconds.txt` files containing the wall duration of the command. An empty timing field indicates no measurement. Family agreement compares Director's inferred label with the intended group. Overlap between groups is common and a different label can still produce an appropriate sound.
- Re-encoding the stereo float samples to a common WAV layout before hashing avoids counting header changes as new performances. A distinct hash alone gives no evidence of audible novelty. For equal-length clips, a fitted positive gain is removed from the comparison. A relative RMS residual within 0.00001 counts as a level change. Identical samples are counted separately.
- The final print is independently remeasured with the shared audio package. The combined test targets −20 ± 6 LUFS, −1 dBTP or lower, stereo correlation, DC, clipping and abrupt edges. A sharp transient can trip the edge detector. Report such flags separately from listening quality.
- Each [solo render](../tools/trial9_stems.blood) keeps the cue's original time, length and controls. Its position on the full timeline stays fixed. Adding every isolated cue in order should reproduce the final print. Report exact sample matches separately from cases within one millionth of full scale. Only cases within tolerance enter the source presence counts.
- A model key is one voice even when it appears in multiple events. A Freesound ID is one recorded source even when used through several different slices. Sum those related solo waveforms before measuring their energy. A group within 20 dB RMS of the whole mix is counted as a substantial contributor. An exact zero and a weak solo are flagged separately. Weak here means below −40 dB relative to the mix or an absolute peak below 0.00001. A brief but important click can score low. A powerful sound can mask other parts. These figures measure signal contribution, not human recognition.

## Repeat locally

Start in the Bloodsynth checkout with the project's pinned Blood compiler on PATH and a private offline cache. The compiler uses only the copied audio package and the audit sources in this small workspace. Use an empty destination under a directory ending in `.noindex`. Do not run untrusted exports.

```sh
set -e
root="$PWD"
testroot="$(mktemp -d /private/tmp/bloodsynth-090.XXXXXXXX)/Test.noindex"
mkdir -p "$testroot/pkg" "$testroot/tool" "$testroot/Takes"
cp -R pkg/audio "$testroot/pkg/"
cp tools/trial9.blood "$testroot/tool/main.blood"
cp tools/trial9_stems.blood tools/trial9_tests.blood "$testroot/tool/"
printf '%s\n' 'Workspace { toolchain:"0.0.23", members:["pkg/audio","tool"] }' > "$testroot/workspace.blood"
printf '%s\n' 'Package { name:"tool", entry:"tool.main", caps:[.Fs,.Env,.Stdio], deps:[Dep {name:"audio",caps:[.Fs]}] }' > "$testroot/tool/package.blood"
cd "$testroot"
blood test --engine native --release tool/trial9_tests.blood
blood check
blood lint tool/
blood build tool.main --release -o trial9
briefs="$root/fixtures/Director090/Briefs.tsv"
synth="$root/target/bloodsynth"
shasum -a 256 "$briefs"
while IFS="$(printf '\t')" read -r id family request criterion; do
    "$synth" director new "$request" "$testroot/Takes/$id" --compose --seed 41 --passes 6 > "$id.log" 2>&1 || printf 'Review %s\n' "$id"
done < "$briefs"
./trial9 "$briefs" Takes Audit || printf 'Some results need review\n'
./trial9 "$briefs" Takes Solo --split || printf 'Some sheets are unavailable\n'
for sheet in Solo/*.json; do
    "$synth" sound sheet "$sheet" "${sheet%.json}.wav"
done
./trial9 "$briefs" Takes Presence Solo
```

Inspect the command logs for failed requests. The audit writes a row for each ID and preserves missing entries. A nonzero result signals a partial run or an audit failure. The raw `Takes` folder retains editable cue sheets, original and final WAVs and Director reports. Keep `Audit`, `Presence` and `Takes` together for local review.
