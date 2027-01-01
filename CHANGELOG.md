# Changelog

## Unreleased · VST3 0.4.0 (build 19) and Mac installer

- Added a [Mac installer build](docs/Installer.md) with independent choices for Studio Core, VST3, Audio Unit and CLAP. A VST3-only installation needs no standalone app.
- [VST3](docs/VST3.md) adds 1,708 searchable Rack choices, 62 finishes for the Blood Sound bank, an audition keyboard, source waveform and output meter. Play up to 24 voices from prepared notes with MIDI and host automation. Sessions save the Rack slot, finish and controls.
- The twelve live Shape presets remain available in all three formats. AU and CLAP stay at 0.3.0 (build 18). Director stays in Studio.
- Local builds target Apple silicon on macOS 15 or later. Public signing, notarization and installed DAW trials remain open.

## 0.23.0 · Core Mac pre-alpha · Build 45

- Added [1,595 Blood Sound presets](docs/Blood%20Sound%20Catalog.csv) to the 113 existing Rack slots. Search all eight sections with ⌘F. Large families have page controls.
- Added 62 optional finishes to Blood Sound tracks. Projects and scores retain the selected finish.
- Included the [Sound Lab CLI](docs/Blood%20Sound.md) for processing WAVs, synthesizing speech and rendering procedural effects.
- Preserved the Linux command-line changes from the previous revision.

## 0.21.0 · Core Mac pre-alpha · Build 43

**Director is experimental.** Offline mode can miss instructions, mistime events or pick the wrong sound. For complex briefs, try a [connected AI model](docs/Director-providers.md) to help plan and revise the layers. Listen before applying edits in either mode.

- Compared with the public 0.12.0 source, the [Rack](docs/Score.md#browse-the-rack) expands from 23 to 113 instruments across 14 families. The original 23 retain their slots.
- The generated gesture bank grows from 28 to 67 voices over the same period. The [latest nine](docs/Synthesis27.md) include a hollow panel, loose stones, glass fragments, a can tab, carbonation, a DC motor, a fan, a sliding bolt and a settling coin.
- [Local ears](docs/Director-project.md#local-ears) can give a connected ChatGPT planner a shortlist of voices, individual layer measurements and results from up to two local trial renders. Audio stays on the Mac in this mode. The planner can use its second request to fix an invalid draft or review a valid one.
- [Eight Core examples](docs/Showcase.md) now include four editable effects refined after listening. See [Build 43 verification](docs/Build-43.md) for tests and limits.

## 0.20.0 · Local Mac pre-alpha · Build 42

- Director checks whether a recording contains the action within the time available. It handles some implied actors, overlapping actions, material changes and listening positions.
- Six [learned gesture voices](docs/Learn22.md) generate paper, typing, knocking and glass sounds. Three [contact voices](docs/Contact22.md) add impact and bursting options. Existing keys retain their renderers.
- The [new comparison](docs/Build-42.md) includes failures to render, reserved requests and repeat seeds. The [Listening Room](tools/room20/README.md) uses its own ratings file.

## 0.19.0 · Local Mac pre-alpha · Build 41

- Director now chooses usable phrases within recordings and protects evidence of the requested object during later mix edits. New editable performances cover impacts, rolling, motors, friction and designed effects.
- Bloodhound learns time-varying spectra and compares recordings within related groups. The [controlled listening comparison](docs/Acoustic21.md) found little benefit from changing this scorer alone. Core retains its earlier broad scorer.
- The [Listening Room](tools/room20/README.md) starts with the request hidden. Press **P** to read it after writing down a guess. Versions have a separate reveal. The new room uses its own ratings file.
- [Build 41](docs/Build-41.md) reports comparisons with Build 40 on familiar and reserved requests, including different seeds, wrong objects and incomplete scenes.

## 0.18.0 · Local Mac pre-alpha · Build 40

- Bloodhound adds 58 action categories and learns more timing phrases, including a delayed last hit and a pause before the first sound.
- Director compares related sounds with boosted trees and 20 action-specific scorers. Car starts and typing have additional recorded performances when eligible.
- The separate [Listening Room](tools/room20/README.md) saves a score or note per take on the Mac. It runs offline.
- In [blind listening](docs/Build-40.md) both AI reviewers found improvements on familiar prompts. Neither found more clear matches on the fresh set. One bowling scene got worse.

## 0.17.1 · Local Mac pre-alpha · Build 39

- Bloodhound now checks for an unwanted bump before a single sound. Director can space repeated sounds progressively closer or farther apart and delay the final contact in a group.
- Added performances for pressurized leaks, snorts, electrical charging, spring recoil and squeezing water. A failed starter and individually timed drops can use isolated portions of eligible recordings.
- The [listening report](docs/Build-39.md) compares the result with Build 36. Complex scenes and unfamiliar descriptions remain unreliable.

## 0.17.0 · Internal comparison · Build 38

- [Bloodhound](docs/Bloodhound.md) adds trained models for machine actions, attack counts, stereo motion, dynamics and continuity. Offline auditions score the rendered waveform. Playback stays stopped until requested.
- Repeated sounds can follow explicit intervals or leave a pause. Director checks final cue times, distinguishes a failed start from an engine running, and has more specific performances for handling objects.
- See the [blind comparisons, known misses and build checks](docs/Build-38.md). Exact prompt matching remains an open problem.

## 0.16.0 · Internal comparison · Build 37

- Added an [event classifier](docs/Plan16.md), [neural acoustic taggers](docs/Ear16.md) and [alternate source auditions](docs/Takes16.md). The first blind set showed no overall improvement, so this build stayed in testing.

## 0.15.0 · Local Mac pre-alpha · Build 36

- An [offline listening model](docs/Offline-0150.md) trained in Blood scores relevant acoustic traits in candidate renders. Its weights ship with the app.
- New local descriptions can include more casual wording, common spelling mistakes, adjacent repeated sound words and counted intervals. The original request stays intact.
- Director can compare alternate performances when measurements disagree with the request. Related library sources are labeled as estimates. Timing, signal checks and edit locks remain independent.
- See the [listening results and remaining limitations](docs/Build-36.md). This is a local standalone build.

## 0.14.0 · Local Mac pre-alpha · Build 35

- Offline Director understands more everyday requests, including polite introductions, repeated sounds, actions on the same object and pauses between events.
- New local sound choices cover passing vehicles, fire, household objects, animal calls, short effects, flybys and water impacts. Core and Full can sound different.
- The [build notes](docs/Build-35.md) separate listening judgments from automated measurements. The [original plan](docs/Understanding-0120.md) identifies more estimates and missing sounds.

## 0.13.4 · Local Mac pre-alpha · Build 34

- [Offline Director](docs/Understanding-0120.md) separates more actions performed by the same actor, tracks a destination across a pronoun and checks individual events against the generated layers.
- Mechanical footfalls, articulated landings, structural breaks, falling contents and repeated library sounds have independent timing. The original plan identifies approximate or unsupported details.
- The Mac app opens with live sound enabled. Playback, rolling history and MIDI input remain off until requested.
- This build includes the concurrent Rack update. See the [local verification notes](docs/Build-34.md) for the tested editions and remaining limitations.

## 0.12.0 · Mac alpha candidate · Build 29

- Start in [Describe a sound](docs/Welcome-0120.md) with eight editable examples. Compare a suggested revision, inspect the initial plan, move between uncertain details and export optional local feedback.
- [Director](docs/Understanding-0120.md) records mapped, estimated and unresolved details with the original take. It can retain supported actions around a gap. This is still a bounded offline interpreter.
- [Core](docs/Edition-0120.md) builds without the recorded library. Separate, verified packs enable Essential and Full. Check a cue sheet or project with `sound edition FILE` before moving it.
- Three new generated voices cover rain, gravel and a single bark. Source selection accounts for held recordings, animal family, foot contact and changing weather texture.
- Added a contributor build, a Mac Core workflow, feedback templates, private reporting guidance and a [distribution review](docs/Distribution-0120.md). See [build 29](docs/Build-29.md) for the evidence and remaining risks.

## 0.11.0 · Private Mac preview · Build 28

- New scenes have independent mixer and spatial settings. Revisions carry the chosen take’s processing. Changed source projects invalidate pending applications.
- [Director](docs/Scene-0110.md) keeps an editable action plan. Overlapping performers, actor and room references, rests, exclusions, named contacts and measured findings travel with saved projects.
- In ⌘5 choose **Continue** or **Revise**. G switches between plan and layers. F moves to a finding. 3 auditions a difference. Cues retains the accepted score and one portable undo checkpoint when the previous score has no linked WAVs.
- Long-scene pilot up to 48 actions, 300 seconds and 512 layers. Eligible long directions expose a provisional opening. Full playback uses short device windows.
- The [shared engine](docs/Physics-0110.md) adds 25 original procedural gestures, controlled performance changes, motion and source filtering. Existing recording keys remain available.
- New rendered cues retain their built-in recording credits through repeated prints. Project Director declines transfers into snapshots that cannot preserve required attribution.
- [Project Director](docs/Director-operations.md) adds nine operations for scene inspection and revision. See [build 28](docs/Build-28.md) for measured comparisons, listening and limits.

## 0.10.2 · Private Mac preview · Build 27

- Local Direct, Compose and the Project Director compose operation accept [sequences](docs/Director.md) with up to 24 actions and up to 120 seconds of playback. One take holds the entire editable score.
- Director carries a spacecraft and its passenger across a pickup, launch, laboratory scan, return flight and drop-off. The landing can bring back the original field ambience.
- Long scenes share a review budget across sections. Preview and export use the same edited faders and clock. Invalid lengths and impossible time marks get separate guidance.

## 0.10.1 · Private Mac preview · Build 26

- **Direct** and **Return** can create local scenes in the Director window without a command prefix. A new result becomes the selected audition. The cue sheet changes only on **Use take**.
- Added editable spacecraft, flight, lift and night layers. A rural abduction can include a recorded animal call during the lift and insects that stay on the ground.
- Director can search the field library by object when it has no matching action. A fallback is labeled **Closest recording**. Failed requests keep the previous audio and display **No new take**.
- The app’s native check now submits a series of briefs through one Director room and verifies the selected audio and the unchanged project. See the [installed app check](docs/Build-26.md).

## 0.10.0 · Private Mac preview · Build 25

- Specify [mass, drop height, cadence or shaft speed](docs/Kinetic-0100.md) in a brief. Place successive actions on a clock and change the room or listener perspective between them.
- [Compose](docs/Compose-0100.md) compares recorded events with related sources, checks the solo layers and mix, and can replace a weak recording during revision. Both local and connected plans can request the same physical controls and inspect the results.
- Search 6,733 additional recordings and 13,546 cuts of those recordings in the [expanded field library](docs/Archive-0100.md). Use **CC0 only** to filter BY sources in Compose. Inspect current source credits with `sound credits FILE`.
- See the [200-request trial](docs/Trial-0100.md) and [build results](docs/Build-25.md). Installed plug-ins are unchanged.

## 0.9.0 · Private Mac preview · Build 24

- Use **Compose** in Director to build editable sounds from whole performances, individual events and procedural layers. The local reviewer checks each part and the mix.
- Search and export 14,718 measured [cuts](docs/Cuts-090.md) from 4,397 of the existing recordings. The app needs no source WAVs to play them.
- Use [director.compose](docs/Director-operations.md) in a local plan or authorized connected proposal. Pin a lead, choose the seed, control the room and supporting layers, then reopen the saved result.
- See the [100-request trial](docs/Trial-090.md) and [build results](docs/Build-24.md). Existing plug-in installations are unchanged.

## 0.8.0 · Private Mac preview · Build 23

- Search real recorded effects by name or by playing an example into the local comparison engine. Find by WAV uses an existing file. It never opens a microphone.
- Open a field result in Models to audition, compare a tested Director adjustment, add an editable cue or export the actual coefficients in Blood.
- Use `sound compare`, `sound refine` and `sound calibration` to measure and replay matches. Project Director can search by example with `cue.fit` and refine with `cue.match`.
- Read the [field library](docs/Field-080.md), [comparison method](docs/Match-080.md) and [build results](docs/Build-23.md). The standalone Mac app and shared offline engine changed. Installed instrument plug-ins are unchanged.

## 0.7.0 · Private Mac preview · Build 22

- Open **⇧⌘L → Models** to search materials, objects, interactions, generators and references. Change the performance, audition it, export WAV, JSON or Blood, or add an editable layer.
- Fit a local mono or stereo WAV as resonances or an evolving texture. A saved fit plays without the input recording.
- Use measured reference takes, simulated resonances and procedural effects in both hosts. Ask local Director for a sound, a sequence or a comparison. Project Director gains `inspect.models` and `cue.fit`.
- See the [model guide](docs/Models-070.md) for sources and the [build report](docs/Build-22.md) for limitations. Existing instrument plug-ins are unchanged.

## 0.6.0 · Private Mac preview · Build 21

- [Director](docs/Director-060.md) can plan up to five ordered actions across impact, footsteps, mechanisms, weather and creatures. The shared Bloodshot engine adds [11 voices](docs/Physics-060.md). Storms overlap across gestures and successive gaits can follow one crossing.
- Press **D** in Explore to compare up to 6, 24 or 108 arrangements. The winning three remain editable. Seven [reviewers](docs/Perception-060.md) measure the stereo render. Delivery warnings can trigger changes to the performance and supporting layers.
- Load a [room or recording](docs/Environment-060.md) and attach preferences specific to the project, family and style. Numerical recording fits stay local unless explicitly shared. Profiles can be edited directly or updated from a chosen comparison.
- Project Director has 128 operations, two new recipes and replayable numerical controls for connected exploration. [Build 21 verification](docs/Build-21.md) includes live reviews and offline replays. [Trials](docs/Trials-060.md) show lower delivery reliability for multi-action scenes. Independent listening results remain open.

## 0.5.0 · Private Mac preview · Build 20

- Explore in Director compares three arrangements from six local sketches across five families and six creative directions. The separate critic measures the rendered result at several time scales.
- Fracture, Footfall, Mechanism, Squall and Vocal tract join the shared Bloodshot sound engine. A weather bed can continue across an early strike. Directed footsteps move across the stereo field.
- Project Director can open space before a contact using three reversible regions. Connected reviewers can request exploration, inspect the result and compare local mix changes.
- The listening lab randomizes matched pairs, keeps voting local and exports per-family preferences. No independent preference rate is established.
- Playback now accounts for device and client sample rates when bounding a callback. The instrument plug-ins remain at build 18. See [Build 20](docs/Build-20.md).

## 0.4.0 · Private Mac preview · Build 19

- [Director](docs/Director-040.md) compares up to 96 measured trials, protects timing and explains the winning edits, rejected trials, unmet goals and stopping point. Switch between level-matched takes at the same position when their lengths match.
- [Listening](docs/Listening-040.md) adds timing, repetition, resonance, stereo and speaker checks. Reference comparisons include spectral shape and how the sound evolves. A stored reference uses numerical measurements.
- [Masking](docs/Masking-040.md) compares three ways to clear space around a sound, then offers editable spectral regions. [Taste](docs/Taste-040.md) learns from explicit choices and respects pinned controls.
- Project Director exposes 123 operations, including `inspect.hearing`, `director.search` and `director.unmask`. Connected reviewers can use the locally measured results. Profile sharing requires an explicit choice. The [Airlock](fixtures/Director/Airlock.json) recipe runs offline.
- [Build 19](docs/Build-19.md) updates the standalone app. The instrument plug-ins stay at build 18.

## 0.3.0 · Private Mac preview · Build 18

- [Rack and Mix](docs/Workspace-030.md) identify the playing source and Back destination. Rack remembers its bank layout. Compatible loops keep their position through a change of instrument, a mix comparison and a queued handoff.
- [Project Director](docs/Director-030.md) can constrain a chain of edits to one layer. It compares isolated levels with overlapping cues, flags masking and monitor gain changes, and prints a difference signal for aligned previews.
- [Sound](docs/Sound-030.md) adds sheet metal, glass panes, boards, two rooms and changing drips and footfalls. Try the new Panel example in both Bloodsynth and Bloodshot.
- [Timeline](docs/Timeline.md) can smooth curves and change a single spectral region. Reuse processed audio during curve edits. Stream long linked recordings into recovery and repair missing copies from an exact match.
- [Library](docs/Library.md) retains up to 16 steps per variation. Verify the result, pin the steps and apply them to another compatible sound.
- [Instruments](docs/Plugin-030.md) fix AU recall under automation, handle partial VST3 state transfers and report CLAP sample conversion latency.
- [Verification and limitations](docs/Build-18.md) include connected ChatGPT trials, crash recovery, matching prints, callback timings and a build 17 memory comparison.

## 0.2.0 · Private Mac preview · Build 17

- Bloodsynth and the Mac Bloodshot source build can now compile the same [audio engine](docs/Shared-audio.md). One package supplies 66 generated voices and two recording modes. Existing projects keep their sound settings.
- Render 19 project signals, a Timeline or a Foley sheet offline. Convert signed sample events from a film into editable cues. The app and the film build share the same readers and signal paths.
- Fixed a delay-line indexing error for extreme stereo positions in the cavern environment. The instrument plug-ins are unchanged.

## 0.2.0 · Private Mac preview · Build 16

- Timeline supports two-hour scenes and generated clips, bounded playback windows and full-length Finish processing. Try the twelve-minute [Breakwater](docs/Build-16.md) project.
- A running preview can follow you between workspaces. A visible title identifies which editor owns playback. Press Space to stop it. See [Playback](docs/Playback.md) for the exceptions.
- Project Director supports 120 operations, including sampler and graph processing, layer measurement, staged stems, spatial deliveries and library matches. Named text models can review measurements in up to three calls per Send. One is the default.
- A selected cue now receives subsequent layer edits when the index is omitted. An explicit zero still targets the first layer. Saved plans resolve selections before execution.
- Added wet and dry material contacts, evolving weather, travel, early reflections, lightning strokes and bronze partials. Earlier voices keep their baseline controls.
- This is a standalone Mac preview. The plug-ins remain at the previous instrument build.

## 0.2.0 · Private Mac preview · Build 15

- Project Director can compare alternatives, revisit earlier proposals, measure and refine drafts and recall accepted preferences locally. Timeline and World controls are available to connected providers. History sharing stays off by default.
- Added 13 World voices, recording blends, distance, obstruction, room response and continuous audition of four weather and fire generators.
- Added **⌘T** Timeline with layer waveforms, automation, spectral gain masks, four inserts, solo, mute and aligned layer export. Cues, Mix, Finish, Director, game and film deliveries use the processed sound.
- Added **⇧⌘L** Library with capture, label and acoustic search, favorites, collections, version recall, WAV drag and variation batches.
- Opening a new cue sheet during playback starts the new scene at frame zero. Canceling or opening an invalid file leaves the current preview playing. Timeline honors the saved loop setting when switching sheets.
- Added editor recovery, Rack and Mix undo and redo, and Source-backed Mix recall. Improved waveform redraws and updated Audio Unit parameter and preset names.
- Added a 74-case sound sweep, native workspace profiling and new regression tests. See [build notes](docs/Build-15.md) for the limits of the evidence.

## 0.1.0 · Local Mac app · Build 14

- Local Director recognizes rain and thunder in follow-up edits. Asking for a quieter rain layer preserves the rest of the storm. Thunderstorms include rainfall, and “Distant thunder” stays dry.
- Project Director keeps local questions and explicit requests to leave controls alone read-only. Try “A rainstorm with a cassette finish” to build a scene and finish it in one proposal.
- Director exposes its limits, synthetic sounds and supported project operations through `director capabilities`. Connected requests use the active capabilities. Oversized new synthetic scenes can fit the shared render budget locally while retaining contact times. Review identifies shortened layers as a group.
- Sustained Rainfall cues ease in and fade more gradually. Rendering an existing Rainfall cue longer than one second can sound different. Saved WAV files are unchanged.
- This update covers the standalone app. The plug-ins and the original build 13 archives retain their existing versions.

## 0.1.0 · Mac preview · Build 13

Private test build for Apple silicon on macOS 15 and later. The standalone app, Audio Unit, VST3 and CLAP instruments report the same release version. Use `bloodsynth --version` to check the standalone binary.

### Playing and navigating

- Switching Rack instruments keeps a running loop in motion. Loop crossfades respect the actual remaining frames, including short sounds. Rapid pitch changes keep retriggers bounded.
- Back and Escape return from Rack during a drag. Studio shortcuts remain available when moving between tools. The AI models tab is reachable from Project Director.
- The CLI starter reproduces the Glasshouse master, including its drawn volume curve and finishing chain.

### Project Director

- Save plan records the edits leading up to the selected proposal. You can replay the whole chain from the same original project.
- Review displays preset names, values and units. A lock set after generation also protects against accepting or extending conflicting edits.
- Named gesture paths work with the Night Wing recipe. Invalid fields, oversized branches and edits in a read-only critique are rejected.
- Three offline JSON recipes and 25 guides are available inside the app. The Mac archive also includes editable example projects and previews.

### File recovery and plug-ins

- Opening a project can recover embedded files when the local cache is damaged. Cues and Director can retain distinct recordings that share a filename.
- Invalid checkpoints preserve the previous recovery data and redo branch.
- CLAP clears delayed samples when transport stops, including mid-block stops at resampled rates. VST3 rejects incomplete stereo buffers before consuming pending events.

### Test scope

No plug-in is installed automatically. Check your own host, controller, monitoring chain and session copies before using this preview for production. The developer package uses local ad hoc signing. It has no notarization.
