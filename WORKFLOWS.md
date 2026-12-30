# Bloodsynth workflows

[Start here](README.md) · [Reproduce the eight Core examples](docs/Showcase.md) · [Studio controls](studio/README.md) · [Build and verify](README.md#build-the-mac-app)

These are independent exercises. Start from the instrument with **Esc** on the welcome screen. Some exercises use a separate recording bank or an optional provider. Check the [edition guide](docs/Edition-0120.md) before comparing results.

## Direct an editable scene

Press **⌘5**. Try “Rain on a copper roof while a dog barks twice behind a closed door. Total duration 8 seconds.” Press **Return**. Use **G** to switch from the plan to its layers. Type “Move the second bark half a second later. Keep the rain unchanged.” Compare the takes, then press **⌘Return** to apply.

[Scene editing and continuity](docs/Scene-0110.md) · [Source and motion controls](docs/Physics-0110.md) · [Verification and known limits](docs/Build-29.md)

## Build a new scene from the library

Open **⌘5 Director**, type a scene and press **Return**. Try “A UFO picking up a cow in a field at night with crickets and other night sounds”. Press **Space** to play, then **Tab**, type “Boots crunch through gravel” and press **Return**. Switch between takes with **[** and **]**. **Use take** puts the selected result into Cues. You can audition as many new ideas as you like without applying any of them.

[Compose](docs/Compose-0100.md) runs locally without an account. Give it a weight, a surface, a distance or a pace. It plans [physical actions](docs/Kinetic-0100.md), measures each layer and auditions alternative recordings. Listen to the results of the [200-request trial](docs/Build-25.md) before relying on the automatic choices.

The [expanded bank](docs/Archive-0100.md) includes recordings that require attribution. Say **CC0 only** in a Compose brief to exclude BY recordings. Use `sound credits FILE` on the saved cue sheet or project after editing. The repository license covers code. Recordings and their encoded forms retain their [source terms](docs/licenses/field/Extended.md).

## Find or capture a sound

With a recording pack, open **⇧⌘L → Models** and search for `field` or choose **Find by WAV…**. Try a single clear sound. The search auditions six candidates locally and keeps the closest editable match. Compare a [recorded gesture](docs/Field-080.md) with its measured calibration or [refine a cue](docs/Match-080.md) against your own example. See [build 23](docs/Build-23.md) for coverage and limits.

Press **⇧⌘L → Models**. Search for **door**, try the different takes with **V**, then click **+ Cues**. Or use **Fit WAV…** to capture a ringing object or a short changing texture. The controls and analysis run locally in Blood. [Five sections and examples](docs/Models-070.md) · [Evidence and limits](docs/Build-22.md)

## Explore three interpretations

Press **⌘5 → E**. Choose a family and direction. **D** cycles through 6, 24 or 108 sketches. **S** loads a room, **F** fits a recording and **M** loads a scoped preference. Press **Return** to keep three editable takes. Use **[** and **]** to compare. Try [a wounded creature that growls and lunges](docs/Director-060.md). Read about the [physical actions](docs/Physics-060.md), [local review](docs/Perception-060.md), [rooms](docs/Environment-060.md), [trial results](docs/Trials-060.md) and [blind listening lab](docs/Lab-050.md).

## Direct by listening

Press **⌘5**, leave the provider off and create a four-second airlock with a hit at 1.25 seconds. Set **Depth** to 64. Ask “Make it darker, wider and heavier.” Compare **1** and **2**, then read **Critique** and **Trials**. [Walk through the experiment](docs/Director-040.md) or run the [editable Airlock recipe](fixtures/Director/Airlock.json).

Use **⌘0** in Crossing and ask “Make the footsteps clearer.” Director can [edit the rain around the steps](docs/Masking-040.md). [Your preferences](docs/Taste-040.md) are optional. [What the measurements mean](docs/Listening-040.md) explains how to judge the results. A connected model can request the same local searches and review their results.

## Explore the workspace

Open [Rack](docs/Workspace-030.md) with **⌘2**. In Sketch, use **⌘F** to search [113 instruments across 14 families](docs/Score.md#browse-the-rack). Try `kalimba` and press **P** for the suggested pitch. Press **L** and **Space**, then use the arrow keys to change sounds. Press **⌘3** to compare the master. The transport shows which print is playing. **Esc** brings you back to the selected instrument. **B** gives the waveform more room and the app remembers your choice.

![Forge editing the scan curve of Moonlit Glass Pulse](docs/screens/Forge.png)

## More editing workflows

- [Revise one layer with Director](docs/Director-030.md). Choose the rain, ask for a softer texture and press **3** to hear the difference. The rest of the project and the timing stay protected under this restriction.
- Load [Crossing](fixtures/Director/Crossing.json) in Project Director to hear rain on a window and footsteps on boards. Compare the [atrium and booth](docs/Sound-030.md) with [Panel](fixtures/Director/Panel.json).
- Smooth a gain or pan curve, retouch overlapping spectral regions and repair a missing recording in [Timeline](docs/Timeline.md).
- Create a variation and pin its recipe in [Library](docs/Library.md). Apply the same edits to a second sound, then replay both versions.
- [Plug-in fixes](docs/Plugin-030.md) cover AU note onset after recall, incomplete VST3 state reads and CLAP latency reporting.

## Other workflows

- [Use the same sounds in Bloodshot](docs/Shared-audio.md). Open a film’s contacts in Cues and send a saved mix or layer back to picture.
- [Play a loop across workspaces](docs/Playback.md), then return to the previous tool with **Esc**.
- [Breakwater](fixtures/Director/Breakwater.json) is a twelve-minute sound-design session. The lightning strikes at 7:00. Try the [walkthrough](docs/Build-16.md) to render it with Director and Finish.
- **⌘T** opens [Timeline](docs/Timeline.md) for layer edits, sample nudges, spectral regions, insert effects, automation and aligned WAV drags.
- **⇧⌘L** opens [Library](docs/Library.md). Capture a patch, import a recording, search by sound or description and print variations.
- **⌘1** opens Cues. Press **Y** for [World voices](docs/World.md). Try **⇧L** on Driving rain to hear an evolving generator.
- **⌘0** opens [Project Director](docs/Director-project.md). Compare alternatives, revisit earlier rounds and inspect measured corrections before applying edits.

## Make a sound

Open **Bloodsynth.app**. It starts muted, with history and MIDI input off. Set a comfortable listening level before you press Play. Preview uses your default output even when the instrument is muted. The app never requests microphone access.

- **Play** · Click **Enable sound** and strike the surface, then drag across it. Press **D** to damp it. **H** starts a guided exercise.
- **Explore** · **⌘7** opens [Forge](docs/Forge.md). Search 1,000 patches, draw a wave or modulation curve and drag the WAV button onto a track. **⌘8** opens [Sound DNA](docs/DNA.md). **⌘9** opens [Finish](docs/Projects.md#finish).
- **Loop** · Press **⌘2**, then **L** and **Space**. Change the Rack instrument while the loop runs. Drag WAV or MIDI to a track. **Back** returns to the previous workspace.
- **Save** · **⇧⌘S** saves the studio project. **⌘S** on the main instrument saves a gesture. **Studio → Bounce project** exports the available stems, MIDI, game and film assets.

Open **Examples / Glasshouse.bloodstudio** with **⇧⌘O** in the developer package. In a source checkout, run the following after building.

```sh
target/bloodsynth project example target/Glasshouse.bloodstudio
target/bloodsynth director project run target/Glasshouse.bloodstudio target/PressureGlass \
  --plan fixtures/Director/PressureGlass.json --bounce
```

The new folder contains the original focus in `Before.wav`, an editable project and a preview under `1/`, and the available exports under `1/Prints/`. Choose a fresh destination for each run. Try [Freight Lift](fixtures/Director/FreightLift.json) or [Night Wing](fixtures/Director/NightWing.json) next.

## Direct a project

![Project Director reviewing Pressure Glass and its 40 proposed edits](docs/screens/Director.png)

Press **⌘0** to open [Project Director](docs/Director-project.md). Choose **Open plan** for an offline recipe, or try “Forge glass pulse with cassette finish” with **Variations** enabled. Press **1** and **2** to compare the input and proposal. Turn on **From proposal** to build on a result. **Save plan** keeps the whole selected chain. **Use edits** accepts it as a single session change. **⌥⌘Z** undoes it on the instrument.

The [141 operations](docs/Director-operations.md) cover gestures, recordings, synthesis, Rack, expressive MIDI, spatial paths, arrangement, mixing and finishing. Use **⌘5** for [layer-by-layer direction](docs/Director.md), solo, locks and reference matching. **⌘K** opens the [Studio menu](docs/Studio.md).

### Optional models

Offline Director is experimental. If a complex direction misses an action or gets the timing wrong, try a [connected model](docs/Director-providers.md). [Local ears](docs/Director-project.md#local-ears) is an optional short-effect workflow with a connected ChatGPT account. It sends text and measurements and leaves the audio on the Mac.

Local briefs use a [limited English vocabulary](docs/Director-language.md). For open-ended requests, choose **AI models** in either Director editor. [ChatGPT, Claude and Fortytwo](docs/Director-providers.md) use external account tools and receive text, controls and measurements. The separate [audio endpoint](docs/Director-model.md) also receives up to six seconds of the selected signal. Sharing recent project directions is optional and starts off. Send authorizes one call by default. Named text models offer up to three calls for measured review.

### DAWs, games and film

The [AU](docs/AU.md), [VST3](docs/VST3.md) and [CLAP](docs/CLAP.md) instruments share the 24-voice synth. The standalone editor handles projects and Director. See [recording, MIDI Clock and drag-and-drop](docs/Integration.md). In Cues, press **3** to edit spatial paths, **G** for [game assets, 5.1 and AmbiX](docs/Game.md) or **B** for a layered Bloodshot project.

See the [dependency inventory](docs/release.md#license-inventory-and-operating-system-boundary) and [architecture](docs/Architecture.md).

## Cinema tools

Press **P**, then **7**, **8** or **9** for Core, Foley and Studio. Open [Cues](docs/Cinema.md) with Command-1 to build an effect around a contact. Use Command-2 for the [instrument Rack](docs/Score.md), Command-3 for the [three-bus mixer](docs/Mix.md), and Command-4 for [analysis](docs/Analysis.md). The native app and the `foley`, `score`, `mix` and `analyze` commands run independently of Bloodshot.

## Shape and Arrange

Press **P** on the main instrument or in Source. Choose a model with brackets. Try **4**, **5** or **6** to load a preset, then pin B and try Vary. **/** opens the keyboard guide. Press **1**, **2** and **3** to hear both versions and the difference. **N** opens Arrange. Use **G** there to load a guide, **M** to place the contact, **A** to add an offscreen sound and **E** to print the shot. Playback and live keys use the default output when explicitly requested.

[Cinema checks and Airlock example](docs/Cinema-checks.md) · [Studio walkthrough and shortcuts](docs/Studio.md) · [Timing, sound and G5 checks](docs/G5.md) · [Synth voices](docs/Voices.md) · [G3 evidence](docs/G3.md) · [Sound models](resonance/WORLD.md) · [Signal graphs](engine/G3.md) · [Picture and delivery](docs/Delivery.md) · [Teaching projects](docs/Lessons.md) · [Listening and workflow review](docs/Review.md)

```sh
target/bloodsynth lessons target/Lessons
target/bloodsynth lessons verify target/Lessons
target/bloodsynth print fixtures/crossing.json Bloom target/Source.wav
target/bloodsynth shape presets
target/bloodsynth shape preset 16 2 > target/Creature.json
target/bloodsynth shape render target/Creature.json target/Source.wav target/Creature.wav
target/bloodsynth shape plan target/Creature.json > target/Graph.json
target/bloodsynth graph check target/Graph.json
```

## Catch a sound

1. Press **K** and choose **Enable sound + arm**. If sound is already on, choose **Arm history**. Only the last 60 seconds of the instrument are held in memory.
2. Play. Try a strike, a slow scrape and a second strike after a pause. Press **K** again. Drag the handles to refine the suggested phrase, or use Undo or Select all. **Esc** returns to the plate while the reservation stays pending.
3. Press **Return** to save the selected stereo Print and available replay data under `~/Music/Bloodsynth`. Use **K**, then **L** to browse saved takes. Click Verify to check a new render against the saved audio. Use Open in Source to edit the surviving Print.
4. In **Source**, try **Grains** or solo **Transient**, **Partials** and **Residual**. Press **K** there to save the edited result. A linked take stores the original local file path, a content digest and the applied settings, including the grain seed. A moved or changed original leaves the Print playable.

[Keep and replay](docs/G2.md) · [Sampler and decomposition](resonance/README.md) · [Project recovery](session/README.md) · [Player and listener protocol](docs/players.md)

## First minute with the instrument

- Click **Enable sound** when ready. Press **H** for a guided strike, slide and damp exercise. Click, drag, then press **D**. Try **Shift-Space** for a firm strike or use **V** to opt into one-finger trackpad input.
- Choose **1** Bloom, **2** Orbit or **3** Fold. **Return** plays the example. Press **M** to move the stereo pickup or adjust grip, support and roughness. The settings work during playback.
- **R** starts or stops recording. **Command-L** names a take. **Command-S** saves an editable `.bloodtake`. **Command-O** opens one. A gesture keeps its pressure and motion independently of the instrument.
- **Command-E** prints 48 kHz stereo float32 with the full modeled tail. **Shift-Command-E** selects PCM24. Both work with live output closed.
- **I** opens Source. Import a stereo WAV, drag the linked selection, nudge either edge by one frame, reverse, pan, bypass or undo. **B** on the main instrument opens a blind comparison. In Material with a changed fit, compare that fit to the original.
- **Play in Source or Compare requests sound on the default output even with the main instrument muted.** Escape stops the preview and returns to the plate.

[Studio controls](studio/README.md) · [Source and timing](session/README.md) · [Release audit](docs/release.md) · [Roadmap](docs/Roadmap.md) · [Acceptance tests](docs/roadmap.csv)
