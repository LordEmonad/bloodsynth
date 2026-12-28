# Director 0.0.7 · verification

Tested on Apple silicon with macOS 26.5.2 (25F84) and Blood 0.0.23. The recorded build is `8b8610a`. See the [walkthrough](Director.md) and [provider setup](Director-providers.md) for controls and privacy.

## What passed in 0.0.7

| Check | Result |
| --- | --- |
| Native tests | 823 of 823 passed in debug and again in release. The 47 focused Director tests are included in that total. |
| Compiler and audit | All six release targets built from a clean source archive. Blood check passed. Lint reported 41 advisories and no warnings. Dependency, direct link, linker map and real-time IR checks passed. The app linked 171 Blood objects. |
| App and archive | The local bundle and the extracted, ad hoc signed ZIP passed launch, worker, preview, cancellation, apply and undo checks. The developer build has no distribution signature or notarization. |
| Rendering | The packaged Glacier print and local Bloom print matched their previous WAVs byte for byte. |
| Native provider picker | With simulated accounts, each provider handled an unfamiliar design brief, a refinement and a read-only critique. The picker also ran at 1280 × 800 and 960 × 640. |
| Packaged CLI | Scripted replies created an editable layer at −8 dB, changed it to −14 dB and returned critiques for both a WAV and a cue sheet. Pairing a Fortytwo model with ChatGPT failed without creating an output folder. |
| Account tools | The three Terminal sign-in paths used test executables. With a clean profile, OpenCode 2.6.7 listed no connected models. Director refused an unconnected request. |
| OpenCode transport | A temporary build pointed the Fortytwo endpoint at a local test server. The real OpenCode client passed a measured critique request and returned a scripted response with the expected ticket. |

These checks covered routing and reply validation. No live account was connected or charged. Model access, latency, billing and creative quality remain unverified. The three named providers receive text and measurements. The [audio API](Director-model.md) has a separate WAV transport.

## Repeat the offline checks

Use the [pinned compiler](../README.md#build-the-mac-app) and the built Mac app from the repository root. These commands require no provider account.

```sh
blood test --engine native --release -k Director
target/Bloodsynth.app/Contents/MacOS/Bloodsynth --director-check
```

The focused tests cover account filtering, model IDs, request contents, response parsing, locks, the local engine and CLI options. The external account simulations and OpenCode exercise were separate integration checks. See [release verification](release.md) for the full build and test sequence.

## Under the ice · 0.0.6 listening baseline

The following measurements and hardware checks were recorded on 2026-12-27 for the earlier Director build. The 0.0.7 regression check repeated Glacier. The wider listening and device results below belong to 0.0.6.

From the repo root with a fresh output path, run the following to reproduce the listening sequence.

```sh
target/bloodsynth director new "A colossal mechanical creature waking under a frozen lake" target/Glacier --seed 41 --passes 6
target/bloodsynth director edit target/Glacier/Cues.json "Keep the initial impact but make the decay more organic" target/Breath --seed 42 --lock contact --passes 6
target/bloodsynth director edit target/Glacier/Cues.json "Make it wider, brighter and more aggressive" target/Edge --seed 42 --lock contact --passes 8
target/bloodsynth director refine target/Edge/Cues.json target/Balanced --seed 43 --passes 6
target/Bloodsynth.app/Contents/MacOS/Bloodsynth --director-check
```

- Glacier generated 15 editable layers. The first render measured −31.24 LUFS and −10.80 dBTP. Two of six candidates improved the measured score and passed the guards. The final print measured −22.86 LUFS and −1.674 dBTP. It fell short of −20 LUFS. The first rejected trial would have reached −0.39 dBTP.
- Breath and Edge both began with the exact Glacier print. Both preserved the entire locked contact at sample 88,320. Breath changed four later layers. Edge increased the measured width and brightness. Its true peak reached −1.588 dBTP with that lock. Review flagged the overage even though a one-decimal readout shows −1.6.
- Balanced began from Edge with no lock. The search kept two of three trials, moved the main impact gain from +4.05 to +3.92 dB, preserved its time, and brought the peak to −1.715 dBTP. It reached −21.25 LUFS.
- All ten example prints, including Airlock, Crystal, Flyby, Storm, Blast and Laser, matched byte for byte when the unpacked app rendered their saved cue sheets. Fresh WAV analysis reproduced every final report. No printed example had clipped samples or abrupt-step flags. The Airlock contact landed at 60,000 samples. Source material was synthetic. Mono preview excerpts were reviewed separately. The sound has a designed, synthetic character. Blind preference, speaker translation and physical device latency remain unqualified.

## Archived 0.0.6 build and regression checks

- Built all six release targets in an isolated source archive and fresh compiler cache. Source, dependency, direct-link, linker map and real-time IR checks passed. The app linked 167 Blood objects with platform SDK libraries. Product and test sources in this change are Blood. The host APIs include AppKit, Foundation and Core Audio.
- Blood check passed. Lint produced 41 existing advice entries, no warnings. All 815 native tests passed in each of debug and release. The native window smoke test opened the same executable as a background worker, read a source and take, replayed audio, checked cancellation, applied a proposal and undid it. No listening hardware was enabled by this check.
- Verified the locally signed archive after extraction, including a second worker check, an exact repeat of Glacier, icon decoding and the saved examples. No notarization or distribution signature.
- The transport tests used an ephemeral loopback peer and synthetic WAVs. The peer returned a scripted gain correction. The next render measured the 6 dB change and a second request sent the revised signal. No external model was called. Live service reliability, creative quality and cost remain untested.
- During the 0.0.6 run, the device path passed 100 muted restarts at 44.1 kHz with zero late buffers, counted callback allocations or faults. The 24 allocation traces and stress exercises preceded the last offline texture edits. Final source and IR audits were repeated after those edits.
