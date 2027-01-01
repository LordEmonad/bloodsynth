# Bloodsynth VST3

**0.4.0 · Build 19 · Mac · Experimental · macOS 15 or later**

The [Windows x64 preview](Windows.md) uses the same Rack and Shape controls. Select **VST3** in the Windows installer and rescan `%LOCALAPPDATA%\Programs\Common\VST3` in a 64-bit Windows host. The build and measurement notes below describe the Apple silicon version.

Play **all 1,708 Rack choices** and the original twelve Shape presets in one 24-voice stereo instrument. Leave only **VST3** checked in the [Mac development installer](Installer.md). Studio and external packs are optional. The host supplies the audio device, timing and MIDI. The instrument starts silent.

## Play it

1. Open a native VST3 host. Create a MIDI or instrument track, insert **Bloodsynth** and open its editor. On Mac, rescan `~/Library/Audio/Plug-Ins/VST3/`. Enable input monitoring for a live MIDI keyboard.
2. Search **Rhodes** and select **Rhodes Mk I**. Use the family menu to narrow the results, then use the arrows to change pages. Typing or changing pages keeps your current instrument. Clear the search and choose **All families** for the whole list.
3. Play your MIDI keyboard, draw notes in the piano roll or click the on-screen keys. The octave starts at C4 (MIDI 60). The key strip and output meter show activity. Click **Panic** to silence every voice.
4. If your DAW sends computer-key events to the focused plug-in, hold **A W S E D F T G Y H U J K** for the chromatic notes from C to C. Use **Z** and **X** to change octave. Leave the search field before playing. Hosts may reserve these keys. For recording, send MIDI through the DAW. The editor keys audition sound internally.
5. Try **Dry booth** or another finish on any of the 1,595 Blood Sound choices. **FX off** keeps the source dry. Slots 1–113 have no finish selector. Use **Shape synth presets** for the twelve live synth patches. Choose any Rack row to return.
6. Save and reopen a test session. Each instance stores its own instrument, finish and nine controls. Browsing, held notes and preview keys are temporary. The original 80-byte Shape states and twelve bundled `.vstpreset` files remain readable.

## Shape the sound

| Control | In the Rack |
| --- | --- |
| Attack | Instant, Soft, Bloom and Swell set the rise time. This uses the original Engine automation lane. In Shape, it selects Subtractive, Wavetable, Additive or FM / PM. |
| Color and Motion | Open the filter and increase vibrato. |
| Drive and Spread | Adjust saturation, stereo width and note placement. |
| Release | Change the fade after key-up. Hits play through the initial transient. |
| Output and Bypass | Set final level or silence the instrument. |
| Beat pulse | Raise the depth during playback for a quarter-note pulse. It follows the host playhead through seeks and loops. It needs valid tempo and musical position. |

The 920 × 614 point Cocoa editor shows the selected source, octave and output activity. Parameter gestures go to the host. Sound and finish are saved as project state. They are selected in the editor, outside the audio callback. Switching sounds ends the previous voices and may briefly pause the editor while the new sound is prepared.

## What the Rack plays

The browser reads the same ordered [score bank](../pkg/cinema/rack_bank.blood) as Studio. It contains 89 families including alternate settings and kit slots with shared sources. A slot can represent a single hit. Select one sound per instance and layer instances on separate tracks.

On selection, the [Rack builder](../vst/rack_bank.blood) renders 2.5-second stereo notes at 48 kHz in memory with the Studio score renderer. It prepares three pitch zones for 352 entries and one for 1,356, including hits and effects. The graph shows the reference note before live controls. The [voice player](../vst/rack_play.blood) transposes the nearest prepared note, responds to velocity and expression, and crossfades selected sustaining families while held. Preparing notes this way keeps synthesis jobs and file access out of the audio callback.

Pitch extremes, dynamics, repeated hits and long effects can sound different from rendering each note separately in Studio. Short sources can decay while held. Use Studio for exact score renders, Director, recording layers and the standalone mix. The plug-in includes no recording packs.

## Performance and automation

The host sends note on, note off and polyphonic pressure through one VST3 event bus. In a host that honors `IMidiMapping`, wheel, expression, sustain, slide, channel pressure, pitch bend, all sound off, reset controllers and all notes off are mapped independently for all sixteen channels. Channel 1 uses ±2 semitone pitch bend. Channels 2–16 use ±48. The engine identifies notes by channel and key. Give overlapping copies of the same pitch separate member channels. This build uses a fixed lower MPE zone. It has no RPN zone negotiation or VST3 Note Expression interface.

The component requests transport state, tempo and musical position through `IProcessContextRequirements`. Continuous controls follow linear segments from the previous sample value. Engine, bypass and MIDI messages switch at their sample offsets. The [render path](../vst/process.blood) accepts stereo float32 or float64 host planes at 32–192 kHz, with internal synthesis at the nearest whole hertz. It reports zero processing latency and a nine-second tail. Each instance reserves capacity for 65,536 frames, 8,192 automation points and up to 4,096 events per block. Overflow silences the voices to avoid stuck notes. Parameter-only flushes are supported. No sample files or host objects are held by the audio thread after a block.

## Build and verify

Use the [project toolchain](../README.md) from the repository root. The [package manifest](../vst/package.blood), [factory](../vst/native.blood), [interface tables](../vst/interfaces.blood), [controller and state](../vst/parameters.blood), [Cocoa editor](../vst/editor.blood), [view callbacks](../vst/view.blood), [bundler](../vst/main.blood) and [tests](../vst/plugin_tests.blood) are Blood. They use the macOS arm64 ABI documented by [Steinberg’s public interfaces](https://github.com/steinbergmedia/vst3_pluginterfaces). The plug-in links directly to Apple system libraries, AppKit and Foundation. There is no compiled SDK shim or external audio framework dependency.

```sh
mkdir -p target
blood test vst --engine native
blood test vst --engine native --release
BLOOD_DIRECT_LD=0 blood build vst --release --lto off --emit cdylib -o target/vst.dylib
blood build vst.main --release -o target/vstbundle
target/vstbundle
target/vstbundle --editor-check
target/vstbundle --editor-preview
target/vstbundle --rack-check 1 1708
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

The editor preview uses a native offscreen host and writes a new `target/Bloodsynth-VST3.png`. Move an existing image first. It checks the controller attached to the processor, search, family filtering, paging, finish selection, keyboard events, audio output and display feedback. The range check renders each slot with finishes off. It requires finite, non-silent output in the first second of every zone. It does not measure musical quality.

### Local checks on build 19

- The Rack scan exercised 1,708 ordered slots and 2,412 zones. The editor check exercised two simultaneous views and 219 balanced parameter gestures.
- [Native tests](../vst/rack_tests.blood) cover MIDI frame offsets, stereo float and double processing, key holds, sustain, pitch bend, voice stealing, panic, instance isolation, safe sound replacement and short stream transfers. Synthetic host calls use a zero Blood heap allocation and buffer copy budget.
- Automated validation cannot establish real DAW discovery, project compatibility, physical MIDI latency or sound quality. Verify those with a disposable session before using this build on a project. See the [earlier Shape checks](Plugin-030.md) for build 18.
