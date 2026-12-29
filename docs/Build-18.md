# Bloodsynth 0.3.0 · Build 18

Private Apple silicon preview for macOS 15 or later. This build starts muted. Preview buttons can still play through the default output. Work on copies of important sessions.

For a short listening example, open [Crossing](../fixtures/Director/Crossing.json) as a plan in Project Director. The rain rises at the window, footsteps cross the landing and the room goes quiet. Listen with headphones for the change of position. The same project printed identically in Bloodsynth and Bloodshot. The master passed strict analysis at −18.00 LUFS and −5.31 dBTP.

## Start here

1. **Hear a change in context.** Press **⌘2**, **L** and **Space**. Change the instrument, press **⌘3**, listen to the master, then return with **Esc**. [Rack and Mix](Workspace-030.md) explains which routes can share the playhead. **B** hides the bank and gives the waveform more room.
2. **Edit the scene.** Start from a copy of Glasshouse. In **⌘0** choose **Open plan** and load [Panel](../fixtures/Director/Panel.json). Listen to the glass and boards, apply the proposal and open **⌘T**. [Retouch the spectrum](Timeline.md), smooth the pan curve and undo. The cue preview is dry of the final Finish chain. Export **Finish** to hear the measured master.
3. **Protect a cue.** Try [two rain revisions](Director-030.md) on the twelve-minute [Breakwater](../fixtures/Director/Breakwater.json) session. Select only the rain. Compare **1**, **2** and **3** before accepting the change. Check the strike at 7:00.
4. **Reuse a favorite.** In [Library](Library.md), vary a Forge capture twice. Pin its recipe and apply both edits to a second patch. Verify replay on the new version.

## Evidence from this Mac

The release snapshot was built offline with Blood 0.0.23 on Apple silicon. The check passed. Native development and release profiles each passed 1,054 tests with zero skips. Lint produced 41 advisories. The standalone and plug-in builds passed twelve linker map checks and the three standalone callback checks. The existing listening fixture matched byte for byte. Glasshouse was created, reopened, bounced and checked for audio and game delivery. PressureGlass, FreightLift and NightWing reproduced their projects and previews on replay.

| Area | What was exercised | Boundary |
| --- | --- | --- |
| Workspace | Used mouse and keyboard to switch between Rack and Mix while looping. Relaunch restored the hidden bank. Also edited a spectral region and tested Project Director comparison, acceptance and session undo/redo in a separate app instance. | The interface review used a private preference domain. A saved project opens stopped. |
| Playback | The release check ran 23 edits, 23 trips through Mix, 12 comparisons and a queued transfer across two background bounces. Both WAVs matched. The muted output delivered 95,232 frames in 187 callbacks, one wrap and a final position of 16,992 in a 78,240-frame print. | Zero late callbacks and no device error in this run. A sustained voice replacing a decayed note can still produce a sudden change in level. |
| Director | Two signed-in ChatGPT requests using four calls on disposable Breakwater copies. The isolated strike was unchanged at sample 20,160,000. The final plan reproduced the complete revised master. | The model received text and measurements. The [listening notes](Director-030.md) describe a subtle change. The steps still sound masked. |
| Sound | [Listening rounds](Sound-030.md) informed changes to the footfalls and room. Six WAVs including Crossing and the complete 720-second scene matched the Mac Bloodshot source build. | Independent listener ratings remain open. Panel's rain fades triggered two quiet high-frequency warnings. |
| Library | Found a tagged Tower favorite, varied it twice and applied its steps to Glass. The five rebuilt WAVs matched their library exports byte for byte. Tower still matched the first print. | The trial used a fresh library. Keep the original WAVs, journal and recipe files together. |
| Instruments | [AU, VST3 and CLAP](Plugin-030.md) produced the requested first sample at frame 17 after state recall and automation. The three signed binaries matched the separately validated builds. | Live DAW automation, session recall and physical latency remain unverified on these bundles. Installation of the standalone app leaves existing plug-ins in place. |

## Interrupted saves

An isolated Blood test injected a pause after 1,512 of 3,024 bytes were staged for a second journal. The parent terminated its own writer there. A fresh reader found the first journal intact and the second unpublished. One hidden staging file remained. A deliberately removed recording blocked recovery until an exact original was selected. Relink refused to replace the restored file.

The reader checked two undo entries, automation, spectral masks and three positions across the recording. The second trial compared full stereo exports before the crash and after recovery, relink, undo and redo. All 16,777,216 frames matched byte for byte, including the 134,217,786-byte WAV's header. This was a synthetic linked sample and one controlled interruption point. Power loss and drive failure remain untested.

## Sustained editing

The Blood profiler drove a native 1320 × 840 drawing surface, 4,096 Timeline edits with 33 pointer positions each and 4,096 Rack voice changes. Every eighth edit exercised undo and redo. It submitted 1,024 notes to a permanently muted device while a separate 300-second offline synthesis job ran. Build 17 used the same measurement code in a private source copy. Times include rendering and drawing. They exclude input delivery and display scanout.

| Single run on this Mac | Build 17 | Build 18 release |
| --- | ---: | ---: |
| Elapsed seconds | 250.51 | 237.24 |
| Peak process memory in bytes | 251,101,184 | 170,885,120 |
| Cached audio frames after last edit | 8,372,000 | 158,800 |
| Timeline median / 95th percentile / maximum in ms | 9.69 / 11.44 / 16.85 | 8.77 / 9.75 / 16.11 |
| Rack median / 95th percentile / maximum in ms | 51.58 / 79.59 / 93.82 | 49.43 / 78.23 / 82.76 |
| Device callbacks | 23,462 | 22,220 |
| Longest callback interval in ms | 10.776 | 10.810 |
| Late callbacks, allocations, copies, faults, dropped events | All zero | All zero |

The device used 44.1 kHz with a 512-frame maximum and 470–471 frames per callback. Changing a curve now reuses processed audio before applying the new gain and pan. Peak memory fell by about 32%. Rack still takes several display frames to change sounds. An earlier integrated run while other builds were active took 266.39 seconds, with 95th percentiles of 14.70 ms for Timeline and 81.91 ms for Rack. System load matters. These short runs cannot establish all-day stability, key-to-speaker latency or physical dropout rates.

Run `target/studio --profile-session 4096` from a release build to repeat the edit sequence. Redirect standard output for the callback trace. Use `/usr/bin/time -l` to measure process memory. The profile reports microseconds on standard error. The separate `target/bloodsynth endurance 300` command exercises synthesis in memory.

[First session](Start.md) · [Shared audio](Shared-audio.md) · [Playback](Playback.md) · [Recovery](Timeline.md)
