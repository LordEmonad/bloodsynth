# Bloodsynth Audio Unit

**Apple silicon developer build 0.1.0, build 13.** The [Audio Unit v2 instrument](../au/factory.blood) plays the [24-voice Bloodsynth engine](Voices.md) in a Mac music host. It has one stereo output, MIDI input and no audio input. The [native Cocoa editor](../au/editor.blood) provides a preset menu, an engine selector and seven continuous sliders. The same parameters remain available in a host’s generic editor. It opens silent and the host owns the audio route. The standalone Studio, Director and other editing windows run separately.

The component was built and tested in this workspace. No plug-in was installed in either Library folder. GarageBand, Logic Pro, system discovery, Apple's `auval`, distribution signing and notarization remain unverified.

## Cocoa editor

The component publishes a 580 × 374 point child view through [Apple’s Cocoa UI property](https://developer.apple.com/documentation/audiotoolbox/kaudiounitproperty_cocoaui). The host owns the window. The sliders send parameter changes through AudioToolbox, with one automation gesture per drag and discrete gestures for keyboard actions. An attached view reads back host changes on the main run loop every 60 ms. An editor instance owns its controls and timer. The runtime keeps the registered classes and a retained bundle for the lifetime of the process.

The local host resolved the published factory through the bundle’s principal class and [NSClassFromString](https://developer.apple.com/documentation/foundation/nsclassfromstring%28_%3A%29?language=objc). Direct `NSBundle.classNamed:` lookup did not resolve the dynamically registered class. Hosts that require this lookup or load views in a separate process may need their generic editor. Specific DAW support remains unverified.

## Play and automate

Try **Brass relay** for a filtered attack, **Night choir** for a wide sustained wavetable tone, **Copper tine** for an additive strike or **Bent bell** for FM. Each engine has three variations. Selecting a factory preset replaces the eight controls and resets sounding voices on the next render. A host can save and restore those controls through the Audio Unit ClassInfo dictionary.

| Parameter | Range | Effect |
| --- | --- | --- |
| Engine | 0–3 | Subtractive, wavetable, additive, FM |
| Color | 0–1 | Timbre and brightness |
| Motion | 0–1 | Attack speed and contour |
| Drive | 0–1 | Saturation |
| Release | 0–1 | Note tail |
| Spread | 0–1 | Detune and stereo width |
| Output | 0–1 | Linear stereo gain |
| Beat pulse | 0–1 | Quarter-note tremolo depth |

**Beat pulse** starts at zero. Hold a note and raise it during playback. A valid host beat and tempo anchor the pulse at each render block, so a seek or loop moves the pulse with the song. A stopped transport disables the pulse when the host reports transport state. A host that supplies only beat and tempo can drive it with those two values. Missing or invalid clock information leaves the gain steady.

The lower MPE zone uses channel 1 as master with ±2 semitones and channels 2–16 for independent ±48-semitone bends. Channel pressure, poly pressure, slide, expression, sustain and modulation use the same implementation as [live keys](Voices.md). Dynamic zone negotiation, MIDI 2.0 and SysEx are outside this build.

The component accepts scheduled immediate automation and timestamped MIDI messages with offsets from 0 to 8,191 host frames. It carries future events across buffer boundaries and preserves send order for ties. It does not advertise linear automation ramps. The 512-event queue requests a panic if a writer collides or capacity is exhausted. Render uses the negotiated host sample rate directly. Supported stereo layouts are packed Float32, interleaved or planar, at integer rates from 32 to 192 kHz, up to 8,192 frames per render. The default maximum is 4,096.

## Rebuild and verify locally

Use the [pinned toolchain](../README.md) from the Bloodsynth workspace. The bundler generates the Info.plist and copies the Blood notices. The host loads the built bundle through Core Foundation and registers its factory through [AudioComponentRegister](https://developer.apple.com/documentation/audiotoolbox/audiocomponentregister(_:_:_:_:)) for the current process only.

```sh
blood test au/au_tests.blood --engine native
blood test au/au_tests.blood --engine native --release
blood build au --emit cdylib --release --lto off -o target/au.dylib
blood build au.main --release -o target/au-host
target/au-host --bundle
plutil -lint target/Bloodsynth.component/Contents/Info.plist
codesign --force --sign - target/Bloodsynth.component
codesign --verify --strict target/Bloodsynth.component
target/au-host --check
target/au-host --editor
```

### Local results

The [host](../au/main.blood) loaded the ad hoc signed arm64 component on macOS 26.5.2 (25F84) with Blood 0.0.23. Nine AudioToolbox instances exercised all twelve factory presets, parameter discovery, ClassInfo round trips, host buffers, note on/off, channel pressure, slide, bend, an immediate scheduled parameter, decay and reset. Six instances rendered one extra block apiece on fresh pthreads. The [native tests](../au/au_tests.blood) passed 4/4 in debug and release, including a zero Blood heap allocation and zero buffer copy budget around a guarded render. These counters do not measure native host allocations or certify real-time performance.

The [editor check](../au/editor_check.blood) queried the signed component’s view property, checked `AUCocoaUIBase` conformance and created six independent views over three lifetimes, before, during and after Audio Unit initialization. It sent Cocoa actions to each parameter, observed begin, value and end events through a real AudioToolbox listener, selected all twelve presets and confirmed timer-driven host updates on a second view attached to an invisible window. It did not exercise a physical mouse drag, a visible host or a DAW automation recording.

The table shows the sum of the absolute values of both channels for a synthetic 256-frame block. The first 17 frames were silent before a deferred note. Planar and interleaved stereo sums matched exactly at each rate. The pulse comparison used a synthetic 120 BPM callback at beat 0.5 to measure attenuation near the trough. Tests wrote only to memory and involved no listening or physical MIDI device.

| Rate | Pulse off | Maximum pulse |
| --- | ---: | ---: |
| 44.1 kHz | 7.007176 | 0.004220 |
| 48 kHz | 6.143469 | 0.002732 |
| 96 kHz | 5.298613 | 0.000875 |

### GarageBand and Logic trial

The bundle identifies itself as `aumu Bsyn Blda`, with factory `BloodsynthAUFactory`. It declares sandbox support and operates on in-memory parameters and MIDI. Apple describes [sandbox requirements for Audio Units](https://developer.apple.com/library/archive/technotes/tn2312/index.html). Actual sandboxed hosting remains a separate qualification step.

For an optional local trial, use [Apple's per-user Components folder](https://support.apple.com/en-us/102239) at `~/Library/Audio/Plug-Ins/Components` and preserve any previous copy. After the system discovers the component, run `auval -strict -v aumu Bsyn Blda` and review the entire result. In a new GarageBand project with [Audio Units enabled](https://support.apple.com/en-us/102247), choose Bloodsynth in the instrument slot on a software instrument track. Confirm a preset change, tempo changes and looping, automation, transport stop, project save and reopen, and offline bounce. Record the host version and any validation messages before treating that host as supported.
