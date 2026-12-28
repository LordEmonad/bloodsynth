# Picture feasibility

Run from the workspace root on Apple silicon macOS with the pinned Blood compiler. Use an external cache as described in the [build instructions](../README.md).

```sh
blood check picture
blood lint picture
blood test picture --engine native
blood test picture --engine native --release
mkdir -p target
blood build picture.main --release -o target/picture
target/picture
```

The probe checks three timed PNGs and decodes an original four-frame H.264 SDR movie. It accepts no user paths. PNGs stay in memory. The probe creates a private temporary directory under `/private/tmp`, writes its generated 3,792-byte MP4 for AVAssetReader and schedules cleanup on scope exit. No audio device, network, external encoder or player is involved.

Exit 0 means both fixtures, the movie cancellation and the restart passed. An explicit exit of 1 identifies a PNG or index failure, 2 an H.264 parameter-set failure, 3 unexpected metadata, and 4 a movie read, timing, pixel or cancellation failure. File and console errors propagate to the Blood runtime. See [measured results and limits](../docs/picture.md).

## Index contract

`Index.build(scale, frames, cancel)` takes one stream of up to one million frames in decode order. Each Frame has a signed start tick and positive duration on a common scale of 1 through 2,147,483,647 ticks per second. Duplicate starts, overlaps, empty input and overflow are errors. Gaps remain explicit. `frame(ordinal)` uses presentation order. `at(ticks)` searches half-open intervals. Each result retains its decode ordinal.

`sample(ticks, scale)` maps an absolute boundary through the shared session clock to signed 48 kHz frames. Exact half samples round away from zero. Subtract converted endpoints to measure duration. Cancellation is cooperative during ingestion, after sorting, during validation and between image reads. An individual framework call and the sort run to completion.

## Scope

The [movie reader](reader.blood) checks this fixture's exact duration, dimensions, pixel format and color transfer. Its duration fallback applies only to a known continuous track. The [PNG reader](probe.blood) checks single-image packets of up to 64 MiB, dimensions at most 8,192 per axis, at most 16,777,216 pixels and a raster span at most 256 MiB. Both paths are short fixture probes. General file import, long-sequence streaming and real-time guide-picture playback remain separate work.
