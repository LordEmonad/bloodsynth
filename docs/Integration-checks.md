# Bloodsynth for Mac 0.0.9 · Build 10

Local development checks on an Apple M3 Pro with Blood 0.0.23, compiler d1b78d0b and store ce5d0f30. [Use the handoffs](Integration.md) or [repeat the release checks](release.md).

## Rack and Back

- In a private build with transport output forced to zero, clicked Loop and Play, then changed Cinema drum to Bell. The playback counter continued. Reopened a two-step pattern at pitch 55. Switched from Closed hat to Bowed strings by mouse and Brass by arrow key. The counter continued across repeated playback. The test did not assess audible transitions.
- Clicked Back after opening Rack directly with ⌘2 and saw the instrument. Opened Shape, then Rack, clicked Back again and saw Shape. The next Rack visit retained the pattern and pitch. Back stops preview.
- [Rack tests](../studio/rackdesk_tests.blood) cover idle selection, active selection, step and pitch edits, slider release, loaded tracks and clearing the sketch. [Device tests](../device/rack_tests.blood) check the crossfade in scratch memory, phase mapping, retrigger, invalid samples, pending slot ownership and heap counters. The [muted output check](../device/rack_check.blood) swaps 48 times on one output unit and requires zero late callbacks. Audio device inventory matched before and after.

## Instruments, timing and files

| Check | Observed result |
| --- | --- |
| [VST3](VST3.md) | Steinberg validator passed 47 of 47 tests. Tracktion pluginval passed level 10 with seed 4091. |
| [Audio Unit v2](AU.md) | Process-local AudioToolbox registration and render checks passed at 44.1, 48 and 96 kHz. |
| [Performance](../studio/performance_tests.blood) and [transfer](../studio/transfer_tests.blood) | Synthetic clock changes, MIDI transport, expression, key releases, focus, muted parts and multi-port routing passed. Rendered a recorded final-frame attack. |
| Drag | AppKit returned the correct file URL from a private pasteboard. A silent typing exercise created a MIDI file. A fast WAV drag in Rack took the early-release path, retained the stereo print and reported its filename. The print decoded and passed analysis. |

## Under the Ice

- Rebuilt the 15-cue stereo print from the saved sheet. It matched the original WAV byte for byte. The [game package](Game.md) verified 21 assets over 268,800 samples per channel. Tests checked speaker positions, independent LFE, AmbiX order and orientation, sample offsets, motion and missing links. Godot 4.8 loaded the scene using Metal and a dummy audio driver and recorded six seconds of nonzero audio. An earlier headless attempt crashed. The Metal run succeeded.
- Bloodshot revision 77da20a validated the extracted 1920 × 1080, 60 fps project with 15 clips and markers. Rendered an audio-only project using the single print and another using the 15 exported layers. Both covered 336 picture frames. The decoded stereo 48 kHz audio streams had matching SHA-256 digests of `cd0e337315dc836db77b697d11c4862cf91aff6d58d610d2297a8f266554a2b5`. This compares two AAC decodes. The original float WAV is a separate reference.
- Compared the 57 audio package implementation files with the local Bloodshot tree. They matched. All ten files in that tree's audio module have counterparts in the standalone cinema package. Picture timelines and conversion to timeline keyframes still run in Bloodshot.

## Release checks and limits

Blood check passed. Lint reported 41 advisories, zero warnings. All 862 native tests passed in each profile. The fresh-tree source, direct link, ten linker map and three standalone callback IR audits passed. App smoke, Director worker cancellation and undo, native window and pasteboard, listening fixture comparison, picture decode and frame 129 impulse checks passed. The local ZIP uses ad hoc signatures. The extracted app and both plug-ins verified, and the extracted app opened and passed game package verification.

No plug-in was installed. Validation in a production DAW, system AU discovery, physical MIDI and MPE, cross-application drops into a DAW, calibrated speakers, headphones and listening tests remain open. The instruments expose the synth through host controls. Studio editing stays in the standalone app. No distribution signature or notarization.
