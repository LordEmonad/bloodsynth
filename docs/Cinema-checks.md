# Bloodsynth 0.0.5 · local audio integration checks

Measured on this Apple silicon Mac, macOS 26.5.2 build 25F84, Blood 0.0.23. This is a developer build. See the [walkthrough](Cinema.md) and [build provenance](release.md).

## Reproduce the effect

Use a fresh output directory. The example uses 16 synthetic layers. A latch and a short air release precede the moving door. The main impact is at 1.6 seconds, sample 76,800. A pickup ends there and secondary contacts follow. The file has no recorded or third-party assets.

```sh
mkdir target/Airlock
cp fixtures/Airlock*.json fixtures/Contacts.json target/Airlock/
cd target/Airlock
../bloodsynth foley spot Contacts.json Metal > Spotted.json
../bloodsynth foley print Airlock.json Airlock-dry.wav
../bloodsynth mix print Airlock-Mix.json Airlock
../bloodsynth analyze Airlock/master.wav --strict --section seal 1.6 2.3 --at 1.6 --fps 24000 1001 --spectrogram Airlock.png > Airlock-report.json
../bloodsynth mix meter Airlock/master-24.wav
```

The original room tone tripped the start and high-frequency noise-floor checks. The revised sheet lowers that bed, extends it through the fade, and uses a felt contact for the final settling sound. The new one-shot passed strict analysis. The 279,552-frame print measures −19.04 LUFS and −1.90 dBTP with zero clipped samples and zero click candidates. Both prints replayed exactly. This is a one-shot with a room tail. It is not a seamless loop.

## Automated checks

- Native debug and release each ran 779 tests with no failures, skips or refusals. The 399 tests in the mirrored Blood packages are included. No changes to the compiler, editor or its audio source were required.
- Check passed. Lint emitted 41 advisories. Of these, 38 are in the unmodified Blood audio packages and three are the existing Body, Synth and Tone copy-size notes. Across all packages there were 31 large-copy notes, five shadowed parameters, four search loops and one indexed mutable loop.
- The source, dependency and direct-image checks passed. All six release linker maps passed. The three render-entry IR checks passed and both deliberate dependency violations were rejected. The new CLI sample path lookup and its regression test were rebuilt in the isolated tree before rerunning both test profiles.
- [All 153 factory patches](../fixtures/cinema-presets.csv) rendered the same 334,856-frame synthetic source in the exported example set. None went silent or clipped on that source. This does not predict levels on different inputs. The 102 new presets also passed JSON round-trip tests. Three older patches from each of the G3 and G5 builds matched all six earlier renders byte for byte. All eight teaching projects verified.
- The six local Bloodshot one-shots were opened privately. A two-file impact replayed exactly. Bare, dot-relative and absolute sheet paths matched. An existing output and a sample symlink outside the kit were refused. The recordings remain external.
- A temporary Blood capture harness painted the native views at 1280 × 800 and 960 × 640 points. A local event sequence first passed, then a repeat failed to reach Mix while the Rack window was inactive. The trace showed that Rack ignored key events without focus. A separate run opened Cues, added a hit, selected Cues in Mix, inspected both the mix and Shape, and confirmed that the Mix selection survived before entering Rack last. This is not a physical keyboard or accessibility acceptance test.
- The separate three-bus demonstration uses a synthetic metal latch as the voice key. The first mix measured −19.28 LUFS and −1.70 dBTP with no clipped samples. It missed the −16.5 LUFS target and triggered a floor-change flag at 3.3 seconds. Raising the bed 7 dB, extending its release to 875 ms and reducing the Foley bus clip 3 dB brought the master to −16.54 LUFS and −1.70 dBTP with no clipped samples. The revision passed strict analysis. The verification folder keeps both results. User dialogue and hands-on listening remain untested.

## Audio device

[100 muted starts and closes](../fixtures/cinema-restarts.csv) passed on the 44.1 kHz output with a 512-frame cap. There were 919 callbacks, 432,330 internal frames and a worst callback of 307,709 ns. No lateness, render allocations, copies or faults were reported. The [studio stress run](../fixtures/cinema-stress.csv) ended after 352 callbacks with zero late calls, render allocations or faults. The device inventory matched before and after.

[Allocation traces](../fixtures/cinema-allocations.csv) include control runs. The first symbol-bearing framed control was sampled too early to show its expected allocation. Its row is preserved and a later fourth observation recorded it. Instrument and transport traces showed no render allocations. These observations cover muted diagnostics on one Mac. They do not certify every hardware route, sustained UI latency or physical MIDI and monitoring.

Offline rendering, analysis and media reads can still pause the interface. Distribution signing and notarization remain open. No release was published.
