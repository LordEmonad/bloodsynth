# Bloodsynth instruments · 0.3.0 build 18

This page records build 18. The [current VST3](VST3.md) adds all 1,708 Rack choices in build 19. AU and CLAP remain at build 18.

Apple silicon developer bundles for [Audio Unit v2](AU.md), [VST3](VST3.md) and [CLAP](CLAP.md). The three formats retain their previous instrument identifiers, parameter numbering and state formats. Each provides a stereo 24-voice synth with twelve presets. Projects, recordings, Director, and standalone effect chains stay in the app. The [Mac installer](Installer.md) offers the three instruments independently of Studio.

## What changed

- **AU** remembers the controls from a recalled ClassInfo or factory preset separately from scheduled automation. Previously a later gain cut could silence the first note after recall. The new [regression test](../au/au_tests.blood) reproduced this on the earlier implementation. A note requested at frame 17 had no audible samples in the 128-frame buffer. With the fix its first nonzero sample is at frame 17 and the cut starts at 103.
- **VST3** accepts [state streams](../vst/parameters.blood) that transfer a few bytes at a time. A stopped stream fails cleanly. The instrument applies a patch only after validating the complete 80-byte record. Stream allocation stays outside the render callback.
- **CLAP** exposes [processing latency](../clap/api.blood) to hosts. At 32–192 kHz the synth runs directly and reports zero frames. At unusual rates it reports the delay to the center of the downsampling filter or the endpoint of an interpolation interval. Tests queried 7 frames at 8 kHz, 15 at 22.05 kHz, 1 at 384 kHz and 3 at 768 kHz. A separate scratch-memory probe confirmed those delays against the filter impulse peak and the interpolation endpoint. Host compensation at those rates is unverified.
- VST3 and CLAP reject misaligned output buffers before applying MIDI or parameter changes.

## Timing and recall measurements

The [AU](../au/au_tests.blood), [VST3](../vst/plugin_tests.blood) and [CLAP](../clap/plugin_tests.blood) synthetic hosts saved an Output setting of 0.75, changed it to 0.1, restored the state and scheduled MIDI note 69 at frame 17. Each trial used a 128-frame stereo buffer at 44.1, 48 and 96 kHz. The test inspects both channels in scratch memory with guard values outside the valid range. Each render has a zero heap allocation and zero buffer copy budget.

| Format | Output tested | Automation | First nonzero frame | Added onset delay |
| --- | --- | --- | --- | --- |
| AU v2 | Float32 interleaved | Gain cut at 103 | 17 | 0 frames |
| VST3 | Float32 and Float64 planar | Linear ramp to zero at 127, after seven-byte stream transfers | 17 on both channels | 0 frames |
| CLAP | Float32 and Float64 planar | Gain cut at 103 | 17 on both channels | 0 frames |

These results measure timing inside the instrument. They exclude the MIDI device, host buffering, driver, output interface and monitors. The AU host also tested planar stereo, interleaved stereo, a note carried across buffers, quarter-note sync, custom preset names and render on a separate thread.

## Local checks

The isolated bundles were built offline with Blood 0.0.23 on arm64 macOS 26.5.2 (25F84) and signed ad hoc. Source and link audits covered all six plug-in and helper link maps. The three test files passed 21 of 21 cases in both native debug and native release. No plug-in lint findings were reported. Shared audio advisories remain.

| Host or validator | Observed result on these bundles |
| --- | --- |
| Local AudioToolbox host | Cold Cocoa discovery and process-local registration passed. All three rates passed. Six editor views, eight controls with begin/value/end, twelve presets and host refresh passed. |
| Steinberg VST3 validator 3.8.1 | 47/47 regular and 537/537 extended checks passed, including all 153 parameters changing each sample. It logged setup errors at five rates outside the supported 32–192 kHz range, including 22.05 and 384 kHz. |
| Tracktion pluginval 1.0.4 | Strictness 10 and seed 4091 passed with and without GUI checks. Editor automation passed. The Blood editor probe passed with two views and 219 balanced host gestures. |
| clap-validator 0.4.1 | 36 passed, zero warnings or failures, eight skipped. Skips cover preset discovery, audio input denormals, native CLAP notes and optional port configuration. MIDI and MPE are the supported note formats. The Blood editor probe passed three view lifecycles and twelve presets. |

For a fresh private build follow `docs/release.md` in the source tree. These commands exercise the targeted test files and the extensive third-party checks when the validators are already available.

```sh
blood test au/au_tests.blood vst/plugin_tests.blood clap/plugin_tests.blood --engine native
blood test au/au_tests.blood vst/plugin_tests.blood clap/plugin_tests.blood --engine native --release
target/au-host --cold
target/au-host --check
target/au-host --editor
target/vstbundle --editor-check
target/clapbundle --editor-check
validator -e "$PWD/target/Bloodsynth.vst3"
pluginval --strictness-level 10 --random-seed 4091 --validate "$PWD/target/Bloodsynth.vst3"
clap-validator validate "$PWD/target/Bloodsynth.clap"
```

## Remaining DAW work

A separate GarageBand 10.4.8 exercise used the installed 0.2.0 build 15 AU on a copy of a one-note project. The instrument assignment was visible, the playhead advanced and the host exported a two-second 44.1 kHz WAV. The note was audible in the file. Its −6.33 LUFS, −0.06 dBTP and 0.017 DC offset failed the standard delivery gate. No clicks or clipped samples were detected. The accessibility connection timed out after export. No second export was obtained in this run. The cause is undetermined. The installed component was left intact.

Treat each host and plug-in version as a separate session. In a disposable project record the host version, format, plug-in version, rate and buffer size. Play two independent instances, record an Output ramp while changing Color on the other, loop over the transition and stop with sustain held. Save the project and bounce an unnormalized reference. Close, reopen, compare both automation lanes, bounce again and compare onset samples and the difference signal. Measure physical monitoring latency independently. A result on an installed older component applies only to that version. The bundle checks above do not establish live playing latency, DAW project recall or compatibility with an untested host.
