# Print, collect and transfer

The delivery tool takes a signed 48 kHz timeline and stereo WAV files. It writes an authoritative float32 master and exactly aligned dry and room stems. Optional Broadcast Wave copies use PCM24. Collection adds the editable timeline, its authorized source WAVs and named dependencies. No command starts playback or changes an audio device.

## Try a short print

Save this example as `edit.json` beside a stereo 48 kHz `chair.wav` at least 42,300 frames long. All commands use the release command line from the [build instructions](../README.md). Every new output below needs a fresh path.

```json
{
  "version": 1,
  "start": -500,
  "length": 44000,
  "head": 200,
  "tail": 900,
  "origin": 0,
  "segment": 12500,
  "bwf": true,
  "clips": [
    {"file":"chair.wav","rights":"owned","at":3,"length":39000},
    {"file":"chair.wav","rights":"owned","bus":"room","at":1010,
     "first":100,"length":41000,"gain":0.22,"latency":10,"tail":1200}
  ]
}
```

```sh
target/bloodsynth delivery check edit.json --collect
target/bloodsynth delivery print edit.json Print
target/bloodsynth delivery collect edit.json Collected
target/bloodsynth delivery verify Collected
target/bloodsynth delivery excerpt Collected master 340 36000 excerpt.wav
target/bloodsynth delivery transfer Collected Offline
target/bloodsynth delivery print Offline/timeline.json NewPrint
```

Open `excerpt.wav` to review a section of the actual delivered master. Change the bus to `dry` or `room` for comparison. The offset starts at the first handle sample. Excerpts can cross part boundaries. Transfer verifies the sender, copies only declared members into a private stage on the receiving volume, then verifies and publishes the copy. To revise a collection, duplicate its timeline under a new filename in the same directory, adjust timing or gain and print to a new destination. Keep the signed original timeline and manifest together.

## Placement rules

| Field | Meaning |
| --- | --- |
| start, length | First signed project frame and positive programme duration. The end is exclusive. |
| head, tail | Additional rendered frames before and after the programme. Both default to zero. Empty intervals stay silent. |
| origin | Sample of the broadcast day at project frame zero. Use 0 through 4,147,199,999. |
| segment | Maximum frames per file, default 172,800,000 (one hour). Midnight forces a shared boundary on every output. |
| file, version | Stereo 48 kHz PCM or IEEE float WAV. The CLI resolves relative paths beside the edit. Relative traversal and symlink escapes are refused. An optional full-file BLAKE3 hex digest pins a clip. |
| at, first, length | Absolute project placement, source in-point and selected frame count. First defaults to zero. |
| latency, tail on a clip | Read the selected source plus its recorded decay beginning at project frame `at − latency`. These are frame counts. Render enough project head and tail to retain the desired content. |
| bus, gain | Dry by default, or room. Gain is linear and can be negative. No automatic normalization. |
| rights | Supply a meaningful permission label. Only `owned` or `collect` authorizes copying. Confirm that this covers the **entire source**, including unused handles. |

For an editable patch, add an optional top-level array such as `"extras":[{"file":"patch.json","label":"shape.json","rights":"collect"}]`. Each label is a unique flat lowercase filename using letters, digits, dots, underscores and hyphens. Generated names and hidden files are reserved. The scanner pins the complete extra by digest. The collection and transfer preserve it under its label. Older timelines without extras are valid.

The engine freezes selected files in memory before writing. It mixes clips in timeline order, accumulates each stem at float64 precision and adds the two rounded float32 stems to form the master. Any upstream nonlinear effects, latency and decays must be printed into the supplied material. Routing a clip to room alone does not synthesize a room. Use a separate wet return when needed.

## File and clock checks

The [streaming writer](../session/delivery_stream.blood) emits `master-1.wav`, `dry-1.wav` and `room-1.wav` in 8,192-frame blocks. Optional `-bwf.wav` mirrors use the [EBU Tech 3285 broadcast extension](https://tech.ebu.ch/docs/tech/tech3285.pdf#page=9), with sample counts since midnight, creation time in UTC, coding history and unknown loudness fields. Signed starts and day offsets remain in the manifest. Triangular dither is keyed to the sample offset and bus across all parts. Digital zero stays zero. Integer overload rejects the delivery. Float-only prints retain finite headroom.

Verification reopens every file and checks generated names, headers, frame counts, digests, finite float samples, sample peaks, exact stereo sums, every dithered PCM word and collected dependency versions. A collection is also remixed in 8,192-frame tiles from its local sources. Both stem payloads must match this reconstruction bit for bit, even when two revisions share an identical master. Print-only verification works without reopening any linked sources. Transfer of a Print cannot restore absent media. The hashes check integrity and do not authenticate an untrusted manifest.

## Limits and recovery

- Up to 4,096 clips, 128 extra assets, 128 MiB per input, 384 MiB total frozen assets and 1,024 parts per output. The programme can span one day plus up to one hour of handles on each side. Metadata is limited to 32 MiB per JSON file. Classic RIFF files split before their size limit.
- Check reports audio bytes and distinct source bytes. Allow both for a collection plus metadata and filesystem overhead. `--budget BYTES` on print or collect rejects excess planned media bytes. It does not reserve disk space or inspect free storage. Actual write, sync and close errors stop publication.
- Existing destinations are preserved. A matching retry verifies the complete result. A different request needs a new name. Interrupted transfers restart from the sender. Incomplete private stages cannot count as approved delivery. A killed process can leave a hidden staging folder or an empty reservation directory. Verify the named destination and choose a fresh name if needed.

[Native tests](../session/delivery_tests.blood) cover signed boundaries, intentional silence, compensated offsets, recorded tails, failed integer publication and bit-exact reassembly across forced 5,397-frame splits in both formats. The four-hour fixture maps 691,200,000 frames using real samples on either side of boundaries and proves that the intervening spans contain no clips. It avoids a multi-gigabyte disk write. [CLI tests](../app/delivery_tests.blood) transfer and reprint an offline collection after removing the source. A local release run with the example timing produced 45,100 frames across five parts. An independent ffprobe read confirmed 700 PCM24 stereo frames starting at 4,147,199,300 followed by a new part at zero. [Recovery fixtures](../app/delivery_recovery_tests.blood) reject a stale pair of stems after rerouting a contact, a same-size replacement patch on either machine, and padded or mixed-case denial markers. Calibrated loudness, true peak and audible review remain separate checks.

## Four-hour endurance run

Use the release binary, an existing writable work directory on the test volume and at least 100 MB of free workspace. This explicit check writes about **29 GB in total** and retires each batch after verification. It takes several minutes, uses no audio device and stays outside the ordinary native test suite.

```sh
target/bloodsynth delivery endurance /private/tmp > target/delivery-endurance.json
```

Progress goes to stderr. A successful command prints the final JSON receipt to stdout. Require exit zero, 691,200,000 stereo frames, 346 batches, 347 shared parts and 2,082 verified wave files. The timeline starts at −1,001 and ends at 691,198,999 exclusive. The first two parts straddle broadcast midnight. Their BWF references are 4,147,198,999 and 0. Each batch contains up to two million frames. At most about 84.01 MB of wave data is live at a time, plus metadata, filesystem overhead and the tiny source. An interrupted run may leave its uniquely named hidden work directory. A new invocation uses a fresh directory.

The [endurance command](../app/delivery_endurance.blood) uses synthetic asymmetric stereo contacts on the first and last frames of **every part**. Dry gain is unity and room gain is −0.5. The intervening silence still goes through the production writer, stable sync, reopen, per-sample float and PCM24 verification and a remix from the collected source. The sweep checks every signed span boundary, day, time reference, channel count and peak. Each batch is an independent collection with its own request and dither origin. The run exercises the full media duration with bounded storage. It leaves single-project four-hour storage capacity, continuous device playback and perceptual evaluation untested.

### Measured receipt

Local isolated release build on macOS 26.5.2 arm64 with Blood 0.0.23, compiler `#d1b78d0b` and standard store `#ce5d0f30`. The complete synthetic endurance run exited zero. It took 246.01 seconds. Byte counts include WAV headers and payloads, excluding metadata and the tiny source copies.

```json
{
  "rate": 48000,
  "first": -1001,
  "end": 691198999,
  "frames": 691200000,
  "batches": 346,
  "parts": 347,
  "wavs": 2082,
  "bytes": 29031184914,
  "max_batch_audio_bytes": 84004524,
  "elapsed_ns": 246010172125
}
```
