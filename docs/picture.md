# BS-0.08 · Native picture evidence

**Passed for the two G0 fixtures.** The standalone [picture command](../picture/README.md) materialized three timed PNGs, decoded four AVC frames, cancelled an active reader and restarted at an exact presentation timestamp. This evidence covers the test clip on one Mac. It establishes no general media import or playback guarantee.

## Reproduction and provenance

The run used Apple silicon, macOS 26.5.2 build 25F84 and Blood 0.0.23 in an isolated source archive with a private cache. The [fixture builder](../picture/fixture.blood) creates all media bytes in Blood. No source recording, audio track, downloaded bitstream or foreign project code is involved. The movie contains four independently decodable IDR pictures. Each has two 16 × 16 I_PCM macroblocks with neutral chroma and a constant luma value.

- `blood check picture` passed and `blood lint picture` reported zero findings.
- Both native test profiles passed 13 of 13 tests. The release command passed 16 consecutive runs. Each run opened separate readers for the full decode, interrupted read and restart.
- The workspace source inventory and direct-link audit passed for the release command. Direct dependencies were macOS CoreFoundation, ImageIO, CoreGraphics, CoreMedia, Foundation, AVFoundation, CoreVideo, libSystem and libobjc.
- An independent validation of the generated 3,792-byte MP4 with ffprobe reported four BT.709 I pictures with the start ticks and durations below. An FFmpeg decode to the null output completed without errors. These commands were used for validation only. The fixture SHA-256 was `6a0c17ea238f9d6e12cc19e6d98f89b96f92361343e790c9039a286055dad5ae`.

## Native movie observations

[AVAssetReader](../picture/reader.blood) read a local H.264 Constrained Baseline MP4 with a 32 × 16 progressive 8-bit picture, BT.709 transfer and video-range 4:2:0 output. The probe locked each CoreVideo buffer read-only, checked the dimensions, format and stride, and compared all 512 luma bytes in each frame. All four frames matched the independent expected levels. The movie contains no sound. The sample column gives calculated 48 kHz placement on the session clock.

| Frame | PTS at 30,000 ticks/s | Exposure ticks | Sample | Luma |
| --- | ---: | ---: | ---: | ---: |
| 0 | 0 | 1,001 | 0 | 16 |
| 1 | 1,001 | 2,002 | 1,602 | 90 |
| 2 | 3,003 | 1,001 | 4,805 | 160 |
| 3 | 4,004 | 3,003 | 6,406 | 235 |

CoreMedia supplied exact presentation timestamps. The decoded sample durations were invalid on this host. This fixture has a continuous track, so each exposure ends at the next PTS or at the measured track endpoint of 7,007 ticks. The resulting durations matched the independently observed container sample durations. This rule would conceal a gap on an unknown track. The index itself preserves supplied gaps.

In the cancellation pass a deterministic hook set the atomic flag after the first decoded sample had been checked and released. The reader reported Reading before `cancelReading` and Cancelled afterward. The operation returned a cancellation error without publishing a partial result. A new reader with its time range starting at 3,003 returned two frames with the original timestamps and luma values. A test starting at 4,004 returned only the final frame.

[Negative cases](../picture/reader_tests.blood) covered pre-cancellation, out-of-range seek, a trackless file, one altered luma pixel inside an otherwise valid movie, invalid time flags, unsupported epochs, fractional rescaling and overflow.

## Timed PNG observations

ImageIO and CoreGraphics decoded three distinct 1 × 1 grayscale PNGs with opaque alpha. The supplied table used a scale of 30,000 and input starts of 0, 3,003 and 1,001. The first component of each decoded pixel verified its identity. In presentation order the levels were 16, 90 and 160. The second presentation retained input ordinal two and mapped to sample 1,602. No image occupied the half-open gap from 2,002 through 3,003 exclusive.

[Sequence tests](../picture/probe_tests.blood) cancelled after materializing one valid image and before a malformed second packet. With cancellation off, that packet produced an image error. Count mismatch, malformed signatures and oversized dimensions also failed.

## Qualification limits

The cancellation signal is observed between reads. No in-flight OS call is interrupted, and no cancellation latency was measured. All movie frames are intra-coded. Reordered frames are covered by [index tests](../picture/index_tests.blood) only. Inter-frame seeks, variable codec profiles, audio offsets, long clips, sustained playback, dropped-frame accounting and arbitrary user media need separate qualification under the guide-picture work in G4.
