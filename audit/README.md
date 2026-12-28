# Audio callback IR check

Run from the Bloodsynth root with the [pinned compiler and isolated cache](../README.md). Use fresh output directories for each release. These commands compile the programs and inspect the generated text without opening a device.

```sh
blood test audit/ --engine native
blood test audit/ --engine native --release
blood build audit.main --release -o target/audit
blood build device.main --release --emit ir -o target/device.ll
target/audit --rt-ir target/device.ll
```

For the studio and bundled app, repeat with the corresponding entry and release directory.

```sh
blood build studio.main --release --emit ir -o target/studio.ll
target/audit --rt-ir target/studio.ll
blood build bloodsynth.main --release --emit ir -o target/app.ll
target/audit --rt-ir target/app.ll
```

The `.ll` paths above are directories. The [reader](ir.blood) requires an arm64 Darwin release manifest and the complete list of IR shard names and byte lengths. It ignores the compiler's bootstrap script and never executes generated scripts. It checks digest field formatting only. Use fresh, trusted compiler output.

## Checks and limits

1. Find one concrete definition each for `bloodsynth_live_render`, `bloodsynth_keys_render` and `bloodsynth_midi_input` and traverse ordinary calls across all shards. Inspect every same-named body, including available inline copies. Require a concrete definition for each called function except the exact reviewed LLVM intrinsics and two Darwin atomic operations. The MIDI checked handler may also call `mach_absolute_time` to timestamp unstamped packets. This exception applies only in that handler.
2. Require each checked Blood implementation and its downstream processing. The plate must reach `render_span` and `Body.drive`. The keyboard must reach `key_batch` and `Synth.frame`. MIDI input must reach `midi_byte` and `midi_send`. Refuse TLS and export-frame references, ordinary allocator and runtime calls, indirect or unsupported call forms, variable-count stack allocations and unreviewed global loads. Read-only compiler math tables need constant definitions.
3. Check the plate’s deliberate negative control separately. `bloodsynth_framed_render` must reference the same checked renderer, contain thread-local access and both export-frame calls, and fail the production entry check. An AppKit control can use an exception-aware call. Such calls remain disallowed on the production path.

The check counts cold terminal bounds, division by zero, overflow and contract traps separately. A trap must resolve to a cold, nonreturning definition and be followed immediately by `unreachable`. The compiler's caller-blame diagnostic is excluded only immediately before the terminal contract trap. Failure handling can print diagnostics or access runtime state. It is outside the ordinary returning path.

This is a conservative regression check for the pinned compiler's line-oriented IR. It can reject valid new compiler syntax. It cannot prove machine-code behavior, library internals, stack bounds, absence of traps, scheduling guarantees or allocation-free native execution. Pair it with fresh-thread system allocation traces, muted hardware stress and the [release audit](../docs/release.md). The [negative tests](ir_tests.blood) use synthetic IR fragments in memory.

The report starts with the plate counts, then gives the keyboard and MIDI counts separately. Shared functions can appear under more than one root. The earlier G1 and G2 binaries predate the new callbacks and do not meet this three-root contract. Native allocation traces for the plate cannot establish allocation or timing behavior for the other entries.
