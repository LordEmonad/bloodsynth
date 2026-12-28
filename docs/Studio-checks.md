# Bloodsynth 0.0.8 · Build 9

Local verification on Apple silicon with Blood 0.0.23, compiler d1b78d0b and store ce5d0f30. This is a development build. The local ZIP uses ad hoc signing. It has no distribution signature or notarization.

## Studio and Director

- Opened the packaged app with audio and History off. Inspected the Studio menu and used the keyboard to open Rack. Changing the pitch from 42 to 43 survived two trips back through Shape to the instrument. Restored the example pitch.
- Ran the built-in frozen creature brief locally. Returning to the instrument, closing, cancelling and reopening Director preserved the take. The native save panel wrote editable layers without applying them. Opened the revised sheet in Cues and confirmed all 15 layers.
- The six [regression tests](../studio/continuity_tests.blood) cover navigation, recording protection, input changes, patch undo, unsaved changes, solo timing and editable replay. The [Studio guide](Studio.md) describes in-memory state and the limits of the quit warning. No session autosave.
- Blood check passed. Lint reported 41 advisories and zero warnings. Native debug and release each passed 829 of 829 tests. During verification the source inventory caught a reserved workspace filename. Renamed the module and its tests to continuity, repeated the six focused tests and rebuilt all six release executables in a fresh source directory and compiler cache. Source, direct links, linker maps and all three callback IR audits passed.
- Verified bundle metadata, executable identity, packaged guides, smoke, worker cancellation, apply and undo, the native window check at 960 × 640, the listening fixture, PNG and H.264 probes and the frame 129 impulse. The unpacked ZIP passed signature, smoke, worker and byte-identical cue replay checks.

## Synthetic sound review

The final **Under the Ice** print lasts 5.6 seconds. The first print flagged a high-frequency level change at 4.3 seconds. A local Director edit moved only the last ice crack 90 ms earlier. The main hit remained at frame 88,320. The saved sheet recreated the final 48 kHz stereo float WAV byte for byte. Strict analysis passed at −22.76 LUFS and −1.67 dBTP with zero clipped samples and zero abrupt-step flags. A 24 kHz mono preview was heard separately. Stereo speaker translation, live MIDI, device latency and external providers were outside this pass.

A separate four-second Airlock test verified deterministic replay at sample 60,000. That unmastered diagnostic measured −24.20 LUFS and flagged two high-frequency changes. It is excluded from the demo package. Bloom on the Crossing fixture reproduced the previous build's WAV byte for byte.

Local evidence lives in `target/QA-008`. The demo, analysis, spectrum and cue sheet live in `target/Under the Ice`. Both paths are ignored build output.
