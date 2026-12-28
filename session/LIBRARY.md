# Local stereo region library

Use one directory of primary recordings, with additional microphone files kept separately. Supply absolute source paths. The index is a local JSON file containing paths, full-file BLAKE3 versions, region features and the provenance you enter. Every write needs a fresh destination. No source file is modified.

```sh
target/bloodsynth library scan "$PWD/foley" foley.json field personal --window 48000
target/bloodsynth library extend foley.json "$PWD/studio" expanded.json stage review
target/bloodsynth library search expanded.json chair.wav --origin field --rights personal --weights 1 3 4 2 1 1 --limit 8
```

Scan walks non-hidden folders through depth 12 and reads regular stereo `.wav` and `.WAV` files in sorted path order. A malformed recording stops publication. Identical file versions are skipped. Without a window each primary recording gives one region. Windows divide original frames into adjacent half-open ranges, including a shorter final range. The example uses one-second windows only for 48 kHz sources. Limit 100,000 regions, 16 microphones per group and 128 MiB serialized metadata.

Search reads the query WAV. Indexed recordings may be offline. Results include the region ID, group, native interval, microphone paths and supplied rights. Apply the two exact-match provenance filters before ranking. These labels are declarations by the index author. Confirm permission before using any recording.

Weights follow **duration, brightness, attack, tone, release, motion**. Each runs from 0 to 1,000 and defaults to one. At least one must be positive. The [exact search](library_search.blood) uses weighted squared distance on bounded descriptors. Duration is seconds divided by one plus seconds. Brightness uses scaled first-difference energy. Attack and release compare the first and last eighth with the whole. Tone takes the largest positive normalized lag correlation in a short center window. Motion measures 10 ms energy variation. These are similarity cues. Equal scores retain ascending region IDs.

## Add or recover a linked microphone

Use the returned group number for attach or relink and the returned region ID for print. This example assumes group 0 contains region 0.

```sh
target/bloodsynth library attach expanded.json 0 room "$PWD/room/chair.wav" linked.json
target/bloodsynth library print linked.json 0 main close.wav
target/bloodsynth library print linked.json 0 room room-cut.wav
target/bloodsynth library relink linked.json 0 room "$PWD/recovered/chair.wav" recovered.json
```

Attach requires identical sample rate and frame count. Align microphones before import. All members use the same region boundaries, preserving recorded arrival offsets. Relink requires the exact previously indexed bytes for that label, even if the old path is gone. Print checks the selected member again and copies the native interval. Only print from a trusted index, since it chooses the local source path.

## Search benchmark

Run `target/bloodsynth library benchmark` on a release build. The deterministic fixture contains 1,000 groups of 100 synthetic region descriptors each. Five warmups precede 100 timed top-eight searches with known exact first hits. One local Apple silicon run yielded 193,791 ns median, 208,042 ns p95 and 214,750 ns maximum with checksum 5,232,933. This times a resident search, excluding file scanning, decoding, index validation and launch. [Library tests](library_tests.blood) exercise weighting, ties, provenance and malformed ranges. [File tests](../app/library_tests.blood) cover duplicate input, offline lookup and recovery of the named microphone.
