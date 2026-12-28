# Bloodsynth 0.1.0 · Mac build 13

**Private listening and workflow preview.** Tested on Apple silicon with macOS 26.5.2. The deployment target is macOS 15. The [first session](Start.md) takes you through the example. See the [changelog](../CHANGELOG.md) and [reproduction commands](release.md).

## What to try first

1. Open Glasshouse. Start a Rack loop. Switch instruments on and off the beat, move a pitch control, then try Back and Escape. Listen to both the transition and the next downbeat.
2. Open Project Director. Load Pressure Glass, compare, extend the proposal, save the plan and replay it from the original. Lock Forge before accepting an edit to it. Unlock, apply and undo. Try Night Wing for a named gesture and expressive MIDI.
3. Save to a new file and reopen it. Compare a bounce with the preview. Drag a WAV to Finder and your preferred editor. Listen at a comfortable level to the leading edge, tail and repeat point.
4. For a bug report, keep a copy of the original. Record the build, sample rate, tool, host, exact actions and what you expected to hear. Remove private material before sharing.

Return to the instrument and save after important edits. A crash can lose changes still open inside a tool. See [project recovery](Projects.md).

## Local results

The release build used Blood 0.0.23, compiler `#d1b78d0b`, standard store `#ce5d0f30`, an isolated source tree, an empty cache and offline resolution. Local test logs live under `target/QA-100/rc` outside the source archive.

| Area | Evidence |
| --- | --- |
| Workspace | 935 of 935 tests passed in native debug and again in native release. None failed, skipped or refused. `blood check` passed. Lint reported 41 advisories, including 31 large copy types, five shadowed parameters, four manual searches and one indexed mutation. |
| Provenance | All 16 package manifests, 12 linker maps, direct dependencies and the three standalone callback IR checks passed. The Blood audio tree matched the pinned upstream source. Toolchain and Bloodshot license files matched the local upstream copies. |
| Native interface | The app opened and closed. The Director worker previewed, cancelled, applied and undid edits. Minimum window size, pressure, capture beyond the window, text composition, keyboard routes, accessible values and a private file drag passed. The muted 210-update test retired all 80 admitted strikes and rejected 192 during deliberate overload. |
| Muted audio | 48 Rack replacements on a single output, transport wrapping and 100 of 100 output restarts passed at 44.1 kHz. The restart run covered 796 callbacks and 374,492 frames with zero reported late bodies, allocations, faults or nonzero output. Device inventories matched before and after. |
| History | A 62-second run crossed the 60-second ring boundary. All 62 releases were recorded. The retained 2,646,000 frames replayed exactly. Ten synthetic saves reopened in a second process. |
| Endurance | The 180-second offline run completed 23,872 cycles, 528,168 blocks and 195,559,424 frames. Peak amplitude was 0.6204 or lower. Maximum resident memory was 9.13 MiB. Timing includes concurrent local build activity. |
| Forge | All 1,000 presets produced distinct WAV hashes. Zero rejected across 122,995,200 frames. Maximum absolute peak 0.738, minimum RMS 0.037, maximum absolute channel DC 0.00487 or lower. The full run took 12.6 seconds. |
| Delivery | Generated Glasshouse and existing Sunken Cathedral bounces matched the complete build 12 export trees. Under the Ice regenerated identical stereo, game and film assets. Game verification and Bloodshot preflight passed. PNG and H.264 probes passed, including cancellation and restart. |
| Packaging | The extracted app and three instruments passed strict ad hoc signature verification. Version strings report 0.1.0 and build 13. Both sample projects bounced identically after extraction. The app includes 25 offline guides and three recipes. |

## Sound checks

These measurements use the strict stereo analyzer at 48 kHz. It reported zero detected clicks and zero clipped samples for all eight files. Loudness and peak measurements cannot establish artistic quality or live playback reliability.

| File | Seconds | Integrated LUFS | Peak dBTP |
| --- | ---: | ---: | ---: |
| Glasshouse master | 4.615 | −18.00 | −8.66 |
| Glasshouse Forge | 2.615 | −16.38 | −8.47 |
| Sound DNA | 1.752 | −22.48 | −3.11 |
| Sunken Cathedral | 7.600 | −20.02 | −1.88 |
| Under the Ice | 5.600 | −22.76 | −1.67 |
| Pressure Glass | 4.700 | −18.00 | −2.87 |
| Freight Lift | 5.774 | −19.00 | −3.90 |
| Night Wing | 3.500 | −18.00 | −4.21 |

The [three recipes](Director-operations.md) each produced a preview identical to the selected master. Replaying the saved plan reproduced both project and preview byte for byte. All three game packages verified. Film preflight passed for 8, 5 and 7 layers respectively. Three local variations matched their masters. A locked operation and an occupied destination were refused. The original project digest was unchanged.

## Instruments

- **Audio Unit v2** passed local registration, render and sync checks at 44.1, 48 and 96 kHz. The editor exercised six views, eight controls and twelve presets.
- **VST3** passed 47 of 47 Steinberg checks and pluginval at strictness 10. Two editor views produced 219 balanced gestures.
- **CLAP** passed 36 checks with zero failures and warnings. Eight skips concerned preset discovery, audio inputs, native CLAP note events and optional port extensions. The editor completed three lifecycles and twelve presets. The stop test checks silence from the exact event offset across five sample rates.

## Before wider distribution

- Judge the sounds by ear. Exercise long sessions, actual MIDI and expressive controllers, device changes, DAW recall, transport and drag-and-drop in Ableton Live and FL Studio. Check the oldest supported macOS version and other Mac hardware. A day-long soak remains open.
- Provider tests used local fixtures. Live account behavior and model quality remain open. No user credentials were required.
- Review the [MIT license](../LICENSE), dependency notices and author metadata before making a repository public. The source ZIP omits Git history. Pattern scans of the working source and 12 local commits found no matching keys. This is a limited check.
- The Mac archive is locally signed. Public distribution signing and notarization remain open. No plug-ins were installed. Windows is deferred.
