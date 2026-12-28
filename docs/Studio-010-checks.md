# Bloodsynth 0.0.10 · Mac build 11

Local Apple silicon development build, 27 December 2026. The Mac archive (`target/Bloodsynth-0.0.10-Mac.zip`) contains the standalone instrument, VST3, Audio Unit v2 and CLAP plug-ins, preset files, help and two editable examples. The bundled app and plug-ins use local ad hoc signatures. The archive has no Apple notarization. No plug-in was installed.

## Start with a sound

- **Glasshouse** opens on a three-hit FM glass Rack sketch, an edited Moonlit Glass Pulse in Forge and a 38% Sound DNA morph. In **⌘9**, the Forge signal is processed with band compression, attack shaping, tape, reverse grains, stereo echoes and a −18 LUFS target. Its quiet swell and repeating glass tone last 4.615 seconds. Hear the print (`target/QA-010/final/unpacked/Examples/Glasshouse.wav`) or open the project (`target/QA-010/final/unpacked/Examples/Glasshouse.bloodstudio`) with **⇧⌘O**.
- **Sunken Cathedral** starts with a low rumble, a metallic groan, a heavy collapse and a long tail of rising bubbles. The 7.6-second effect has 22 cues. **⌘5** opens its original and revised takes. **⌘1**, then **3**, reveals moving debris, plumes and vault echoes. Hear the print (`target/Sunken Cathedral/Take.wav`) or open the project (`target/QA-010/final/unpacked/Examples/Sunken Cathedral.bloodstudio`). [Project and recovery guide](Projects.md).

## Evidence

The verification directory (`target/QA-010/final`) holds the build logs, measurements, both unpacked project bounces and test outputs.

| Area | Result |
| --- | --- |
| Blood 0.0.23 | All 16 packages checked. Native debug and release each passed 894 of 894, zero skips. Lint returned 41 advisories and zero warnings. All project executable code, product tools and tests use Blood. The compiler, Apple SDK, native frameworks and external validation utilities remain dependencies. |
| Release provenance | Fresh source snapshot, offline cache, all 12 link maps, direct dependency audit, source inventory, real-time callback IR checks for three entries and exact CLAP data descriptor passed. All built Blood sources matched the working tree. |
| Studio | Minimum-size and accessibility drawing passed for Forge, Sound DNA and Finish. The Mac picker opened the extracted Glasshouse session as project 2 of 2 with audio off. Finish showed Forge and −18 LUFS. Forge showed Moonlit Glass Pulse and 1,000 patches. Sound DNA showed 38%. Rack showed FM glass, three cues, pitch 58, loop on. Clicking Back returned to the instrument. Keyboard switching restored the untitled project and then Glasshouse. |
| Project files | Exact re-encoding, recovery on disk, undo, redo, branching, corrupt file rejection, self-contained linked WAV restoration after removing the test source and existing output refusal passed. The background worker matched the direct render byte for byte. Invoking Bounce project through the Studio menu showed Rendering in background and then Render ready. The resulting project and all its output files also matched the direct render byte for byte. |
| Muted output | Rack completed 48 replacements, 145 callbacks and 73,728 frames with no late callbacks or device errors. Muted UI stress completed 210 updates, 31 resizes and ten seeks with zero reported callback allocations, copies, late callbacks or faults. The device matrix matched before and after. |
| [Endurance](Endurance.md) | 120.001 s of paired synthetic renders. 15,928 cycles, 352,407 blocks, 130,482,176 frames and peak 0.620302 or less. Bit-identical output while varying block boundaries. This is an offline comparison, independent of device deadlines. No 24-hour run. |
| [Forge](Forge.md) | All 1,000 generated combinations passed the bank checks. 1,000 distinct WAV digests, 122,995,200 frames, peak 0.73788 or less, minimum RMS 0.03709 or greater. With concurrent checks, the bank took 8.004 s including encoding and hashing. Synthesis p95 was 12.095 ms per complete print. The bank is algorithmic. Individual listening review remains open. |
| VST3 | Steinberg validator 47/47. Tracktion pluginval strictness 10, seed 4091, succeeded with editor automation. The local Cocoa fixture mirrored two views and matched 219 host gestures. |
| AUv2 | AudioToolbox local registration, playback and tempo checks at 44.1, 48 and 96 kHz. Six Cocoa views, eight controls with begin, value and end events, 12 presets and timer refresh passed. Principal class and runtime lookup succeeded. Direct bundle class lookup failed. Some hosts may require their generic controls. |
| CLAP | Official validator ran 44 checks, 36 passed, eight skipped, zero failures or warnings. Three Cocoa editor lifecycles and 12 presets passed. MIDI and lower-zone MPE are available. Native CLAP note expressions and host preset discovery remain open. |
| Archive | Signed copies verified after extraction. The extracted app launched silently and reproduced both complete project trees byte for byte. Glasshouse game verification passed ten assets and four emitters. Sunken Cathedral passed 28 assets and 22 emitters. Bloodshot preflight passed four, 22 and 15 clips for Glasshouse, Sunken Cathedral and Under the Ice respectively. The Under the Ice mix, game and film exports matched the previous references. |

## Sound checks

| Print | LUFS | dBTP | Clicks / clips |
| --- | ---: | ---: | ---: |
| Glasshouse · raw Forge | −16.38 | −8.47 | 0 / 0 |
| Glasshouse · Finish | −18.00 | −8.66 | 0 / 0 |
| Sound DNA · Alloy | −22.48 | −3.11 | 0 / 0 |
| Sunken Cathedral | −20.02 | −1.88 | 0 / 0 |

These prints passed strict analysis. The CLI starter is a separate example. Its original processed print measured −11.96 LUFS. The new target stage brought it to −18.00, with a high-frequency step still flagged at 300 ms. The packaged Glasshouse uses a different patch with a shaped amplitude rise, lower phase modulation and less aggressive reverse effect. Raw gesture, pattern and cue stems preserve the original levels and can fall outside the master loudness and onset criteria. Short mono listening previews were reviewed for the two main effects. Calibrated stereo and spatial monitoring remain outstanding.

## Release boundaries

The three plug-ins contain the 24-voice instrument with 12 presets and native parameter editors. The standalone project, Forge bank, Sound DNA and Finish are separate. A real DAW session must still cover plug-in discovery, automation and project recall, timeline loops, drops and offline bounces. Physical MIDI and MPE, long device stability, comparative listening, commercial signing and notarization are unqualified. Game delivery provides export files and a Godot scene. Engine runtime testing remains separate. Windows is deferred.

The [build procedure](release.md) uses the locally prepared showcase files. Archive SHA-256 is `ea7b83739d56a11cc239c07684ce7be88e14c34308d95f58e4b45529af1aeddf`.
