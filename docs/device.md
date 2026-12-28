# Core Audio evidence at G0

**Historical measurements.** G0 passed the bounded restart test. The system allocator recorded one 1,024-byte thread-local allocation at the production symbol in each successful direct capture. See [RT-01](RT-01.md) for the corrected entry and the [G1 tests](G1.md) for current results.

The measurements below came from one arm64 Mac on macOS 26.5.2 build 25F84 with Blood 0.0.23, compiler d1b78d0b and store ce5d0f30. The release build used the device changes on workspace revision 3327de9. No microphone, volume adjustment, route selection or hardware format write occurred. Only zeroed host buffers were exercised on the device. No listening or loopback test took place.

## Reproduce

Use the isolated cache and toolchain in the [workspace instructions](../README.md). Keep new measurements outside the published fixtures.

```sh
blood test device/ --engine native --release
blood build device.main --release -o target/device
target/device --matrix > target/before.csv
target/device --restarts 100 > target/restarts.csv
target/device --matrix > target/after.csv
cmp target/before.csv target/after.csv
```

## Read-only discovery

The [output matrix](../fixtures/output-matrix.csv) was identical before and after the run. [Discovery](../device/matrix.blood) enumerates system devices and asks each for output streams. Devices with no output streams are skipped. The probe queries actual property sizes and checks aligned payload lengths before decoding. It rejects tables above 1 MiB. The CSV preserves decimal Core Audio codes, flags, current physical and virtual stream descriptions, their advertised rate ranges, and nominal device rate ranges. Device and stream IDs are transient.

| Device | Stream | Transport | Default | Nominal rates advertised |
| --- | --- | --- | --- | --- |
| 55 | 56 | Virtual | No | 12 from 8 to 768 kHz |
| 95 | 96 | Built-in | Yes | 44.1, 48, 88.2 and 96 kHz |
| 51 | 52 | Aggregate | No | 44.1, 48, 88.2 and 96 kHz |

All three reported a current stereo 32-bit float PCM format, 48 kHz and 512 frames per period, approximately 10.667 ms. The advertised 15–4,096 frame bounds do not prove every intermediate size works. Only the default unit ran. The probe never requests a new period. Neither 128 nor 64 frames was qualified.

Missing defaults produce an `error_no_default` row and exit 1 after enumerating remaining outputs. A default missing from the visible outputs produces `error_default_missing`. Other failures include the property, status and byte count. Status zero alongside an error row can indicate an invalid value or size. [Tests](../device/trace_tests.blood) inject zero IDs, short replies, platform errors and malformed lengths. The live default was never removed.

## One hundred muted restarts

The [instrument capture](../fixtures/muted-restarts.csv) records a fresh output unit on each row. One process opened, struck, held, damped and closed each unit. All 100 rows passed. The [observer](../device/trace.blood) counted 964 callbacks and 453,480 client frames through the pre-close snapshots. Each unit delivered 470 and 471 frames at 44.1 kHz, starting with 471. The client's maximum span was 512. At the hardware period the expected client count averages 470.4 frames.

| Quantity per unit, nanoseconds | Rank 50 of 100 | Rank 95 | Largest |
| --- | ---: | ---: | ---: |
| Open through start | 7,051,875 | 8,982,833 | 204,278,958 |
| First measured render | 25,459 | 75,542 | 203,916 |
| Largest subsequent render | 170,750 | 179,791 | 238,917 |
| Close including fade handshake and disposal | 59,016,042 | 60,308,208 | 84,111,125 |

All observed render threads differed from the owner. Within each unit the identity stayed constant. Core Audio may reuse a thread across units. All units produced internal activity, retired one strike, acknowledged the cutoff and completed a full quiet internal span. No observed host output contained nonzero samples. No dropped pulses, layout faults or teardown errors were reported. Successful teardown requires stop, uninitialize and dispose. A failure retains the slab and stops the restart loop.

Timing encloses the production C ABI call from the diagnostic callback, including Blood entry and return. It excludes the outer observer, its initial thread setup, the post-render silence scan, scheduling and host conversion. `gap_min_ns` and `gap_max_ns` compare consecutive starts. No measured call exceeded its client span duration. This cannot establish absence of missed host callbacks or audible dropouts. The timing rows end before shutdown. The close duration and final status are collected separately.

## Native first-entry allocation

Per-thread Blood heap and buffer-copy counters stayed zero on both first and subsequent measured calls. The release IR contains a real call to `bloodsynth_live_render`. Both exported symbols access thread-local storage before the Blood function body, so the outer diagnostic can warm that storage before the inner timer runs.

For the [separate system allocation capture](../fixtures/callback-allocations.csv), each fresh process registered the ordinary production symbol directly with immutable mute enabled. The macOS profiler inspected only this test process. Repeat with a fresh process for each sample.

```sh
MallocStackLogging=1 MallocStackLoggingNoCompact=1 MallocStackLoggingDirectory="$PWD/target" target/device --muted-instrument &
probe=$!
sleep 0.17
malloc_history "$probe" -allEvents -noContent > target/allocations.txt
wait "$probe"
grep bloodsynth_live_render target/allocations.txt
```

Three successful snapshots each captured the same 1,024-byte allocation under `HALC_IOThread → bloodsynth_live_render → _tlv_get_addr → dyld::ThreadLocalVariables::instantiateVariable → _malloc`. One additional attempt missed the short-lived process and has blank allocation fields. The first three inspections used a 220 ms delay and the retry used 170 ms. The stack snapshots cover only the events visible at inspection. Diagnostic callback counts cover the full pre-close window. Profiler overhead invalidates timing comparisons.

Ordinary `Live.open()` withholds input until a validated, forced-silent span finishes rendering. A stalled startup fails closed after the bounded control-thread poll. [Synthetic tests](../device/trace_tests.blood) force a pre-start strike and verify silent first output, continued next-span activity and timeout handling. In the G0 build a new HAL thread could still initialize thread-local storage mid-session. This motivated a compiler-supported entry path and direct cold-thread remeasurement.
