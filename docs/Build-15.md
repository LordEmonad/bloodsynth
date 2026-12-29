# Bloodsynth 0.2.0 · Build 15

Private Mac preview for Apple silicon, macOS 15 or newer. Built with Blood 0.0.23. This is early development software. Use copies of important projects. Older builds can reject the new World fields, Timeline strips, additional analysis and frozen Mix audio. Keep your earlier originals.

## Five things to try

1. Press **⇧⌘O** and open `Cathedral.bloodstudio` in the archive’s `Examples` folder or `~/Music/Bloodsynth/Examples/0.2.0` on the test Mac. Press **⌘T** for [Timeline](Timeline.md), solo the bell, then drag the layer WAV to Finder. It includes silence up to the contact so it can be placed at the start of a session. Try drawing gain and pan, or removing a band in **Spectrum**. **⌘Z** undoes an edit.
2. In **⌘1** Cues, press **Y** to reach [Driving rain](World.md). Choose an unlinked layer, set distance, obstruction and room, then press **⇧L** for continuous playback. Editing these controls stops the audition. Press **⇧L** again to hear the change. A printed scene has a fixed duration.
3. In **⌘0** [Project Director](Director-project.md), compare proposals and follow up with a change to one layer. Inspect the saved steps, locked desks and measurements. Local preference learning is opt-in. Connected requests require an explicit send. History sharing starts off.
4. **⇧⌘L** opens [Library](Library.md). Save a Forge patch, change the sound and capture another version under the same title. Try **Versions**, **Similar** and **4 variations**. **⌘L** still names a gesture.
5. Play a Rack loop, change instruments and undo. Try **Studio → Show recovery files** after an edit. [Project recovery](Projects.md) and [Rack and Mix recovery](Rack-Recovery.md) explain the file types.

For the original rain layers, press **⌘1**, then **O**, and select `Hard Rain.json`. To replay the cathedral plan, open `Blank.bloodstudio`, press **⌘0** and choose **Open plan** → `Cathedral.json`. Both examples work offline.

## Verification on this Mac

- **Live ChatGPT** received fresh demo data with history sharing off. The cathedral request made 11 editable layers, 9 automation operations and 11 spatial paths. Both bell and lightning contacts are at sample 576,000, or 12 seconds. A follow-up reduced the first thunder layer from −10 to −13 dB and emitted exactly one step. Both original plans replayed locally with byte-identical preview WAVs.
- **Audio review** flagged the original cathedral opening on strict analysis despite zero clipped samples and zero click flags. The version supplied for listening uses a measured 120 ms fade on the first layer. It passed strict analysis at −18.01 LUFS and −1.60 dBTP. Explicit recipes preserve their steps. AI proposals can still need manual correction.
- **Cue Director** revised a separate ten-second, ten-layer rain scene with ChatGPT and rendered the result locally. Strict analysis passed at −20.03 LUFS and −2.22 dBTP. A separate project request produced glass, wood and tower-bell interpretations with Rack locked.
- **Exports** passed Bloodshot preflight at 1,080 frames, 60 fps, 11 clips, and the game verifier checked 17 assets for 11 emitters. The instrument includes adapted Bloodshot audio code. External Bloodshot was used for this preflight.
- **Regression** covered 66 generated voices and eight layered scenes, printed twice per seed. Seeds 0, 41, 42 and 999999995 all repeated exactly in the offline sweep. See [World](World.md) for thresholds. No listening panel has rated the models for realism.
- **Native tests** passed 985 of 985 in debug and release. Muted Core Audio tests covered 100 restarts, 210 UI frames across seven stress phases, rolling history and Rack replacement. The device inventory matched before and after. No microphone or controller input was used.
- **Forge** produced 1,000 distinct WAV hashes in the seed sweep. The callback audit covered the standalone, Studio and device builds. The app passed muted launch, Director cancellation and undo, keyboard navigation, fixture comparison and a 48-replacement Rack loop check. No late callbacks were reported in that Rack run.
- **Native profiling** covers 19 views at two sizes. On this Mac an initial 1320 × 840 run measured 565 ms median for Arrange and 149 ms for Source. Drawing independent peak bars brought these to 16 ms and 10 ms in a repeat run. These are painter timings with synthetic data and exclude audio rendering, model time and display presentation.
- **Plug-ins** passed Apple’s strict AU validator with no warnings, 47 Steinberg VST3 checks and pluginval at strictness 10. CLAP passed 36 checks with eight optional skips. The local AU host exercised presets, the editor and 44.1, 48 and 96 kHz. The plug-ins provide the instrument engine. Use the standalone app for the editing workspaces and Director.

## Still to qualify

No physical MIDI source was connected. GarageBand 10.4.8 discovered and loaded Bloodsynth on a software instrument track. The first trial exposed a blank editor. After a factory discovery fix, the editor opened, **Bent bell** selected FM and its settings survived a project reopen. Full GarageBand sessions, Logic, Live, FL Studio, cross-application drops and controller hardware still need hands-on verification. The [endurance procedure](Endurance.md) passed for 120 seconds on the preview engine. An eight-hour run started on build 14 with identical synth and transport sources. Overnight results are still pending. The local signature supports testing on this Mac. No public release, Developer ID signing or notarization is implied.
