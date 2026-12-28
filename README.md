# Bloodsynth

**0.1.0 · Mac preview · Apple silicon · macOS 15+**

Strike a resonant plate, shape a recording, or turn a sound-design brief into an editable scene. Bloodsynth works offline. The standalone app and the AU, VST3 and CLAP instruments are written in Blood.

> [!IMPORTANT]
> **Early development.** Expect bugs and changes between releases. Work on copies of important projects and keep backups. Test your setup before relying on Bloodsynth for a live show or a deadline.
>
> Ableton Live, FL Studio, physical MIDI controllers and long sessions still need hands-on testing. See [what we’ve tested](docs/Preview-0100.md) and [how to report a bug](CONTRIBUTING.md#report-a-bug).

[First session](docs/Start.md) · [Build from source](#build-the-mac-app) · [What changed](CHANGELOG.md) · [Test results](docs/Preview-0100.md) · [Contributing](CONTRIBUTING.md) · [MIT license](LICENSE)

![Forge editing the scan curve of Moonlit Glass Pulse](docs/screens/Forge.png)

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

The [78 operations](docs/Director-operations.md) cover gestures, recordings, synthesis, Rack, expressive MIDI, spatial paths, arrangement, mixing and finishing. Use **⌘5** for [layer-by-layer direction](docs/Director.md), solo, locks and reference matching. **⌘K** opens the [Studio menu](docs/Studio.md).

### Optional models

Local briefs use a [limited English vocabulary](docs/Director-language.md). For open-ended requests, choose **AI models** in either Director editor. [ChatGPT, Claude and Fortytwo](docs/Director-providers.md) use external account tools and receive text, controls and measurements. The separate [audio endpoint](docs/Director-model.md) also receives up to six seconds of the selected signal. Sharing recent project directions is optional and starts off. Each connected request requires an explicit send.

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

## First minute

- Click **Enable sound** when ready. Press **H** for a guided strike, slide and damp exercise. Click, drag, then press **D**. Try **Shift-Space** for a firm strike or use **V** to opt into one-finger trackpad input.
- Choose **1** Bloom, **2** Orbit or **3** Fold. **Return** plays the example. Press **M** to move the stereo pickup or adjust grip, support and roughness. The settings work during playback.
- **R** starts or stops recording. **Command-L** names a take. **Command-S** saves an editable `.bloodtake`. **Command-O** opens one. A gesture keeps its pressure and motion independently of the instrument.
- **Command-E** prints 48 kHz stereo float32 with the full modeled tail. **Shift-Command-E** selects PCM24. Both work with live output closed.
- **I** opens Source. Import a stereo WAV, drag the linked selection, nudge either edge by one frame, reverse, pan, bypass or undo. **B** on the main instrument opens a blind comparison. In Material with a changed fit, compare that fit to the original.
- **Play in Source or Compare requests sound on the default output even with the main instrument muted.** Escape stops the preview and returns to the plate.

[Studio controls](studio/README.md) · [Source and timing](session/README.md) · [Release audit](docs/release.md) · [Roadmap](docs/roadmap.csv)

## Build the Mac app

Use Apple silicon, Xcode Command Line Tools and [Blood 0.0.23](https://github.com/anomalyco/blood/tree/f3fc22cb0beab5bef698feaf274a7d472deb61af). The workspace pins the compiler. The verified build reports compiler `#d1b78d0b` and standard store `#ce5d0f30`. All build dependencies are in the workspace or the pinned toolchain. Named AI providers use external OpenCode v2 at runtime. Claude also requires Claude Code. Neither tool is bundled. With the matching compiler and store installed, run from the repository root in a new terminal.

```sh
if [ -x "$PWD/.toolchain/bin/blood" ]; then
  export PATH="$PWD/.toolchain/bin:$PATH"
fi
export BLOOD_CACHE_DIR="$HOME/Library/Caches/Bloodsynth/blood-0.0.23"
export BLOOD_OFFLINE=1
mkdir -p -m 700 "$BLOOD_CACHE_DIR"
mkdir -p target
blood --version
blood build bloodsynth.main --release -o target/bloodsynth
blood build bundle.main --release -o target/bundle
target/bundle
target/bloodsynth --version
open target/Bloodsynth.app
```

The local developer bundle has no distribution signing or notarization. The ignored `.toolchain` directory can hold a private compiler installation. A fresh clone can use a matching Blood installation on PATH. The project has no sibling checkout requirement.

## Verify the build

```sh
blood check
blood lint
blood test --engine native
blood test --engine native --release
target/Bloodsynth.app/Contents/MacOS/Bloodsynth --smoke
target/Bloodsynth.app/Contents/MacOS/Bloodsynth --director-check
target/bloodsynth proof
blood build device.main --release -o target/device
blood build picture.main --release -o target/picture
blood build studio.main --release -o target/studio
blood build audit.main --release -o target/audit
target/picture
target/studio --window-check
target/studio --bench-check > target/trials.json
cmp fixtures/listening.json target/trials.json
target/audit target/bloodsynth target/bundle target/studio target/device target/picture target/audit target/Bloodsynth.app/Contents/MacOS/Bloodsynth
```

Use a logged-in Mac desktop for the window check. `target/bloodsynth device` reads the default output configuration. `target/device --silence` runs the silent probe. `target/device --muted-instrument` drives the resonator through a hardware callback with output forced to zero. `target/device --matrix` lists output formats. `target/studio --stress` exercises the window and audio bridge together with forced mute. See [device measurements](docs/device.md) for the restart test. No microphone or route change is required.

## Render without a window

The [Crossing gesture](fixtures/crossing.json) contains two taps, a pressure sweep that crosses a groove in both directions and one last strike. These commands require fresh destination names.

```sh
cp fixtures/crossing.json target/Crossing.bloodtake
target/bloodsynth print target/Crossing.bloodtake Bloom target/Bloom.wav --rig -0.3 0.5 0.04 0.36 0.88
target/bloodsynth pcm target/Bloom.wav --place 84084 24000 --write target/Marked.wav
target/bloodsynth pcm target/Marked.wav
```

The five rig numbers set pickup X and Y (−1 to 1), grip, support and roughness (0 to 1). Omit the option to keep the launch defaults. The first sound of Crossing starts after 2,400 frames. Marking it at 84,084/24,000 seconds puts that sound at sample 168,168 and keeps the lead-in.

## Place a sound against picture

The [Porter project](fixtures/porter.json) has 576 frames of lead-in. The [command](fixtures/place.json) asks for the attack at 84,084 ticks on a 24,000 tick-per-second clock. At 48 kHz the attack belongs at sample 168,168 and the clip starts at 167,592.

```sh
target/bloodsynth place fixtures/porter.json fixtures/place.json > target/placed.json
target/bloodsynth verify target/placed.json
target/bloodsynth place target/placed.json fixtures/place.json > target/retry.json
cmp target/placed.json target/retry.json
```

The first request commits revision r18. Retrying it yields identical output and a single cue. Reusing its ID with changed inputs or sending a new request against stale revision r17 fails. The command writes to standard output and leaves the original file alone. Keep the redirected output path separate from the input.

## Code map

| Directory | Responsibility |
| --- | --- |
| [au](au), [vst](vst) and [clap](clap) | Apple silicon Audio Unit v2, VST3 and CLAP instruments, editors and local bundle tools |
| [app](app) | Studio launch, headless commands and cross-package replay tests |
| [studio](studio) | AppKit instrument, projects, Forge, Sound DNA, Finish, Shape, Director, Cues, History and Source editing |
| [resonance](resonance) | Modal percussion, pressure, mounting, linked sampler, grains and spectral separation |
| [engine](engine) | Reference stereo driver, bounded queues, emergency silence, clock and impulse oracle |
| [device](device) | Core Audio discovery, live output, rolling program history, replay, armed duplex API and muted checks |
| [session](session) | Linked PCM edits, signed time, marked attack placement, immutable revisions and recovery |
| [bench](bench) | Level matching, blind A/B/X and preference decisions on supplied PCM |
| [picture](picture) | Timed PNG decoding and a native H.264 SDR decode, cancel and restart probe |
| [audit](audit) and [bundle](bundle) | Package, linker map and direct dependency checks, local app packaging and generated Mac icon |

All Bloodsynth application code, tests and project tools are written in Blood. Blood calls macOS frameworks directly. The system libraries and compiler remain external. The roadmap puts Bloodline integration after standalone 1.0.

## License

The [MIT license](LICENSE) covers Bloodsynth’s original code, tests and build tools. The [Blood](docs/licenses/blood/) and [Bloodshot](docs/licenses/bloodshot/) notices remain with their respective components. The Mac package includes the project license at its root and inside the app and each plug-in under `Contents/Resources/Licenses/Bloodsynth/LICENSE`.
