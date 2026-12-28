# Sound to picture

Start with a local guide and a separate cue sheet. Work in signed 48 kHz stereo frames, including pre-roll. Keep picture timestamps as signed integer `ticks` and positive integer `scale` per second. The clock rounds to nearest, taking exact half samples away from zero. Intervals include the start and exclude the end.

## Inspect a shot

```sh
target/bloodsynth conform guide shot.mp4 0 4812 seek 11211
target/bloodsynth conform detect shot.mp4 shot-A 1 > proposals.json
target/bloodsynth conform detect shot.mp4 shot-A 1 80 28 30 > tracked.json
target/bloodsynth conform audio reference.wav recorder-A 1 > rises.json
```

The first command lists exact presentation timestamps and the corresponding session intervals, then looks up each sample. In the included native test movie, frame 1 starts at 1,602 and frame 2 at 4,805. A display that jumps from 0 to 4,812 skips one exposure and lands seven samples into frame 2. At 11,211 the movie has ended. Gaps give an empty frame. Use `seek` before intentional forward jumps to avoid counting them as playback drops. Backward movement starts a new counting interval. The cumulative total persists. Display offsets describe timeline position within an exposure. Measuring sound at the speakers against light from the display requires physical calibration.

The macOS reader decodes the first local H.264 `avc1` video track through AVFoundation. Each review frame holds a letterboxed 160 × 90 grayscale proxy of the encoded raster. Use SDR with orientation baked in. Track transforms, HDR interpretation and embedded audio extraction are outside this path. A missing duration uses the next PTS or the track end. The reader orders presentations, rejecting duplicates, overlaps and zero-length exposures. A cancellation flag is checked between decoder calls. An in-flight native call can still block.

For a PNG sequence use a sibling `.json` file and simple local filenames. Here the two images leave a 2,000-sample gap.

```json
{"scale":24,"frames":[{"file":"a.png","at":0,"duration":1},{"file":"b.png","at":2,"duration":1}]}
```

Keep each guide within 7,200 frames. Proxy pixels alone use about 104 MB at that limit. Movie rasters are capped at 8,192 per edge and 16,777,216 pixels. PNG manifests are limited to 1 MiB and individual files to 64 MiB. The Studio shot editor also limits the end to 120 seconds.

## Recut a cue

```sh
target/bloodsynth conform example > original.json
target/bloodsynth conform request > move.json
target/bloodsynth conform preview original.json move.json
target/bloodsynth conform commit original.json move.json > revised.json
target/bloodsynth conform undo revised.json undo-wide 1 > restored.json
```

These commands use a separate conform document. Write each result to a new file so shell redirection preserves the previous revision. The example follows a contact at 1,001/24,000 seconds. Its anchor falls at sample 2,002. A signed offset of −240 moves the attack to 1,762. The selected audio contains 120 lead samples, so playback starts at 1,642. The request moves the occurrence forward 48,048/24,000 seconds. The new start is 97,738.

| Anchor | Rule |
| --- | --- |
| `Sequence` | Use the absolute rational time. |
| `Cut` | Follow the first pin of the named cut. Use offset for a relative nudge. |
| `Source` | Match both source and occurrence ID. Solve the media time between pins. |

Pins map increasing sequence `at` ticks to `media` ticks in the separate source scale. A hold fires once on entry. Reverse traversal reports direction −1 and plays the selected sound forward. When a recut crosses the target twice, preview lists both unnudged attacks. Choose explicitly with a request link such as `{"id":"contact","cut":"wide","crossing":2}`. A changed cut ID also needs a link. An orphan or unresolved ambiguity blocks the whole transaction. A protected cue retains its previous resolved placement. Set `ring` false to trim the selected body and tail at the cut end.

A request replaces the cut list when supplied. Its `expected` value must equal the history length. Retrying an identical request ID and payload leaves the document unchanged. Reusing an ID with different content fails. Undo appends a revision. The document retains its base and replays active edits. Checked integer arithmetic rejects unrepresentable maps. Limits include 16 MiB per input document, 512 revisions, 4,096 spots, 4,096 cuts and 32,768 pins.

## Review evidence

The shot detector combines luminance histograms and pixel change, suppressing an isolated flash. Optional X, Y and line Y are zero-based proxy coordinates. Tracking starts on the first frame with a 7 × 7 patch, searches ±5 pixels, reverse-checks the match and stops at gaps, cuts, edges or ambiguous texture. The stereo WAV detector compares both channels against a 25 ms decaying peak and suppresses repeats for 60 ms. Rapid contacts can merge. Strength is detector-specific. Image uncertainty spans the current exposure. A transient reports its exact source sample with a one-sample marker. Check that guide and recording origins agree before approval.

Native producers can supply the same evidence array. Assign distinct stable IDs to simultaneous contacts. Repeated shutter observations of one contact and revision retain the lowest shutter number. Use distinct IDs across sources, including when merging detector outputs with generated IDs like `shot-3`. Give each reanalysis a higher revision. For example, save this as `contacts.json`.

```json
[{"id":"heel","source":"shot-A","detector":"contact","kind":"Native","revision":1,"shutter":0,"time":{"ticks":1,"scale":2}}]
```

Save a decision as `approve.json`. This sample places a new cue with its attack at sample 24,000. It leaves media permission unresolved.

```json
{"request_id":"approve-heel","expected":0,"reviews":[
  {"id":"heel","revision":1,"verdict":"Accept","spot":{"id":"step","kind":"Sequence","file":"step.wav","rights":"unknown","length":12000}}
]}
```

```sh
target/bloodsynth conform evidence original.json contacts.json > pending.json
target/bloodsynth conform preview pending.json approve.json
target/bloodsynth conform commit pending.json approve.json > approved.json
```

Importing evidence places no sound. Accept uses the observation time. Correct requires a rational `correction` and a sequence spot. Reject omits the spot. Decisions archive the reviewed evidence so subsequent analysis leaves approved cues intact. For delivery, supply the actual 48 kHz stereo file paths, available frame ranges and truthful rights in the spot definitions. Unknown or denied rights block export. Then generate a two-second delivery plan with one second of pre-roll and check the media.

```sh
target/bloodsynth conform delivery approved.json -48000 96000 > edit.json
target/bloodsynth delivery check edit.json
```

## Reproduce the Picture load

```sh
target/bloodsynth conform bench 1 128
target/bloodsynth conform bench 1 64
```

Use a release build. Defaults are one second and 128 frames. The range is 1–1,800 seconds at either period. One second runs 375 or 750 blocks. Deterministic inputs exercise 24 scheduled dry sources, eight props with two 16-mode bodies apiece, four resident stereo streams, 128 grains, two masked room buses and a 60-second stereo history ring. Setup and graph compilation precede timing.

Each synthetic exposure lasts 1,600 or 2,400 samples in alternation. The serial model charges measured audio wall time first, then offers the current picture and copies a full-HD luma plane on each new exposure. Excess work carries into the next block. `required_lead_frames` is the largest accumulated deficit rounded up. `dropped` counts unoffered exposures. CPU headroom is fractional. Signal headroom is in dB below full scale. Inspect late counts and headroom even on exit zero. The allocation and implicit-copy counters exclude setup. The explicit picture transfer is measured in guide time.

A one-second native release smoke at both periods measured peak 0.11576233, RMS 0.02535796, 18.73 dB signal headroom, no observed heap allocations or implicit copies, and 24 of 24 presentations. The test also forces a skipped exposure. This workload models presentation on resident media. It excludes disk I/O, video decoding, display scanout, device callbacks and listener review. The smoke leaves the three 30-minute qualification runs outstanding.
