# Bloodsynth VST3 for Apple silicon

**[Developer build 0.3.0, build 18](Plugin-030.md)** · One instrument track, sixteen MIDI channels, stereo output. The plug-in plays the same [24-voice engine](Voices.md) as live keys in Shape. It starts silent. The host controls playback, sample rate and audio routing. Opening the plug-in does not start a standalone audio device.

## Play it

1. In a native Apple silicon VST3 host, scan the folder containing `Bloodsynth.vst3` if the host accepts custom locations. The conventional user location is `~/Library/Audio/Plug-Ins/VST3/`. The build leaves the plug-in in `target` and does not change the installed plug-ins.
2. Insert **Bloodsynth** as an instrument. Open the plug-in editor or use the host’s parameter panel. The initial sound is Brass relay. Try **Engine** for Subtractive, Wavetable, Additive or FM / PM. Shape the note with **Color**, **Motion**, **Drive**, **Release** and **Spread**. **Output** sets the level and **Bypass** silences the instrument.
3. Hold a note while the project plays and raise **Beat pulse**. The gain peaks on quarter notes and reaches its minimum halfway through each beat. At full depth the minimum is zero. Loop or seek to hear the phase follow the host playhead. A stop transition clears playing voices and allows fresh live input. If tempo or musical position is unavailable, pulse is inactive.
4. Choose **Load preset** in the editor. Each of twelve sounds changes the engine and five timbre controls while preserving output, beat pulse and bypass. To load a preset file instead, use Finder’s **Show Package Contents** on the plug-in and open `Contents/Resources/Presets`. The twelve `.vstpreset` files include Night choir, Copper tine and Bent bell. Use a host that imports VST3 presets. These files can be copied out of the bundle. Keep the signed bundle itself unchanged.

The 580 × 374 point Cocoa editor embeds in the host’s NSView. It sends parameter gestures to the host and reflects automation and state changes in each attached view. Session state covers the nine named parameters. Standalone Cues, Director, sample layers and effects stay in the app. Use the app’s rendered WAVs for those sounds.

## Performance and automation

The host sends note on, note off and polyphonic pressure through one VST3 event bus. In a host that honors `IMidiMapping`, wheel, expression, sustain, slide, channel pressure, pitch bend, all sound off, reset controllers and all notes off are mapped independently for all sixteen channels. Channel 1 uses ±2 semitone pitch bend. Channels 2–16 use ±48. The engine identifies notes by channel and key. Give overlapping copies of the same pitch separate member channels. This build uses a fixed lower MPE zone. It has no RPN zone negotiation or VST3 Note Expression interface.

The component requests transport state, tempo and musical position through `IProcessContextRequirements`. Continuous controls follow linear segments from the previous sample value. Engine, bypass and MIDI messages switch at their sample offsets. The [render path](../vst/process.blood) accepts stereo float32 or float64 host planes at 32–192 kHz, with internal synthesis at the nearest whole hertz. It reports zero processing latency and a nine-second tail. Each instance reserves capacity for 65,536 frames, 8,192 automation points and up to 4,096 events per block. Overflow silences the voices to avoid stuck notes. Parameter-only flushes are supported. No sample files or host objects are held by the audio thread after a block.

## Build and verify

Use the [project toolchain](../README.md) from the repository root. The [package manifest](../vst/package.blood), [factory](../vst/native.blood), [interface tables](../vst/interfaces.blood), [controller and state](../vst/parameters.blood), [Cocoa editor](../vst/editor.blood), [view callbacks](../vst/view.blood), [bundler](../vst/main.blood) and [tests](../vst/plugin_tests.blood) are Blood. They use the macOS arm64 ABI documented by [Steinberg’s public interfaces](https://github.com/steinbergmedia/vst3_pluginterfaces). The plug-in links directly to Apple system libraries, AppKit and Foundation. There is no compiled SDK shim or external audio framework dependency.

```sh
mkdir -p target
blood test vst/plugin_tests.blood --engine native
blood test vst/plugin_tests.blood --engine native --release
blood build vst --release --lto off --emit cdylib -o target/vst.dylib
blood build vst.main --release -o target/vstbundle
target/vstbundle
target/vstbundle --editor-check
plutil -lint target/Bloodsynth.vst3/Contents/Info.plist
cmp target/vst.dylib target/Bloodsynth.vst3/Contents/MacOS/Bloodsynth
codesign --force --sign - target/Bloodsynth.vst3
codesign --verify --strict target/Bloodsynth.vst3
otool -L target/Bloodsynth.vst3/Contents/MacOS/Bloodsynth
```

The developer signature is ad hoc. The module is local, unnotarized and not installed by the build. When the external [Steinberg validator](https://github.com/steinbergmedia/vst3_public_sdk/tree/master/samples/vst-hosting/validator) and [Tracktion pluginval](https://github.com/Tracktion/pluginval) are available, run them separately.

```sh
validator "$PWD/target/Bloodsynth.vst3"
pluginval --strictness-level 10 --random-seed 4091 --validate "$PWD/target/Bloodsynth.vst3"
```

### Local checks on build 13

| Check | Result |
| --- | --- |
| Native Blood fixtures | 7 passed in debug and 7 in release. Included instance isolation and rejection of a missing channel before consuming events. Included guarded stereo buffers, sample-offset note events, a reference gain ramp, transport stop, negative preroll, overflow, all 144 controller mappings, invalid state rejection, class lifetimes and the 12 generated presets. |
| Cocoa editor | Two offscreen views mirrored all twelve starting sounds, a slider and host parameter updates over three lifecycles. The test counted 219 balanced gestures through a reentrant component handler. |
| Render budget | Synthetic 32-bit and 64-bit host calls passed the zero Blood heap allocation and zero buffer copy budget in the tested body. |
| Steinberg SDK 3.8.1 build 84 validator | 47 passed, 0 failed. Both precision runs logged rejected sample rates of 1,234.568, 12,345.678, 22,050, 384,000 and 1,234,567.8 Hz. These are outside the supported range. |
| Tracktion pluginval 1.0.4 | Level 10 passed with seed 4091 at 44.1, 48 and 96 kHz, block sizes 64–1,024. Included opening the editor during playback, editor automation, state restoration, thread checks and fuzzing. The SDK validator ran separately. |

Validation used the local Mac bundle with its twelve presets. These are automated, offline tests. Specific DAW sessions, import behavior in each host, physical controllers, audio-thread first-entry allocation, deadline performance and listening quality still require separate checks.
