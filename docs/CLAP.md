# Bloodsynth CLAP for Apple silicon

[Developer build 0.3.0, build 18](Plugin-030.md) reports sample conversion latency to the host. Use a native Apple silicon host with [CLAP 1.x](https://github.com/free-audio/clap) support on macOS 15 or later. Add the folder containing `Bloodsynth.clap` to the host’s scan paths, or place the bundle in `~/Library/Audio/Plug-Ins/CLAP/`. Rescan and insert Bloodsynth on an instrument track. Local builds are ad hoc signed. Installation and a DAW session are separate steps.

Open the fixed 580 × 374 point Cocoa editor and choose a sound from **Load preset**. The twelve starting sounds change the engine, color, motion, drive, release and stereo spread together. Output, beat pulse and bypass keep their previous settings. All nine parameters are also available through the host’s parameter panel and persist in versioned session state.

- One stereo output accepts 32-bit and 64-bit sample buffers. The 24-voice engine runs directly from 32 to 192 kHz. Unusual rates use an internal rate converter.
- Route MIDI or lower-zone MPE to the single input. Channel 1 bends by ±2 semitones. Member channels bend by ±48. Channel pressure, sustain, expression, modulation and CC74 reach the shared synth. The plug-in accepts MIDI messages rather than CLAP note-expression events.
- Raise **Beat pulse** and start host playback with tempo and beat position available. Gain pulses once per quarter note. MIDI, parameter values and transport changes take effect at their event offsets. Stopping the transport clears held voices.

## Local release check

From a fresh build tree with the pinned Blood compiler, set `MAPS` to an absolute directory without spaces or commas. Keep the relative path to the descriptor exactly as shown. The compiler’s cached link artifacts may predate a change to linker options.

```sh
mkdir -p target "$MAPS"
export BLOOD_DIRECT_LD=0
CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$MAPS/clapbundle.map" blood build clap.main --release -o target/clapbundle
target/clapbundle --entry
CCC_OVERRIDE_OPTIONS="#+-Wl,-map,$MAPS/clap.dylib.map,target/clap-entry.o,-exported_symbol,_clap_entry" blood build clap --release --lto off --emit cdylib -o target/clap.dylib
target/clapbundle --bundle
codesign --force --sign - target/Bloodsynth.clap
codesign --verify --strict target/Bloodsynth.clap
blood test clap/plugin_tests.blood --engine native --release
target/clapbundle --editor-check
blood build audit.main --release -o target/audit
target/audit --clap "$BLOOD_CACHE_DIR" /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk "$MAPS"
```

CLAP discovers a data symbol. The Blood bundler generates a deterministic 1,488-byte arm64 object with a data section and relocations to three local Blood functions. It has no executable code. The CLAP audit verifies the exact descriptor digest, requires one such linker input for the plug-in and checks both link maps and dylib dependencies. No CLAP SDK runtime is bundled.

With [clap-validator](https://github.com/free-audio/clap-validator) available, run `clap-validator validate "$PWD/target/Bloodsynth.clap"`. The offscreen Cocoa check exercises three attach and destroy cycles, the preset menu, a slider and host updates. For DAW acceptance, record automation while playing chords, save and reopen the session, compare offline bounces and verify two open instances can be edited independently.
