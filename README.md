<p align="center"><img src="https://raw.githubusercontent.com/LordEmonad/bloodsynth/39436ff5fdc284f611c0286833390baca146065e/docs/bloodsynth.png" width="64" alt=""></p>

<h1 align="center">Bloodsynth</h1>

<p align="center"><strong>Design sounds, play instruments and score scenes.</strong><br>
Written in <strong>Blood</strong> · 1,708 Rack sounds · 24 voices · Offline Director</p>

<p align="center">
  <a href="https://github.com/LordEmonad/bloodsynth/releases/download/windows-0.23.0-preview.2/Bloodsynth-Windows-x64.msi"><img src="https://raw.githubusercontent.com/LordEmonad/bloodsynth/44df97739854e0ff2a39ff6016f528a4dafe613d/docs/download-windows.svg" width="268" alt="Download for Windows x64 (preview MSI)"></a>
  <a href="https://github.com/LordEmonad/bloodsynth/releases/download/vst3-0.4.0-mac/Bloodsynth.pkg"><img src="https://raw.githubusercontent.com/LordEmonad/bloodsynth/44df97739854e0ff2a39ff6016f528a4dafe613d/docs/download-mac.svg" width="268" alt="Download for Mac with Apple silicon, macOS 15 or later (PKG)"></a>
</p>

<p align="center">
  <a href="https://foundation.emonad.lol/bloodsynth/">Install and update</a> &nbsp;·&nbsp;
  <a href="https://github.com/LordEmonad/bloodsynth/blob/windows-0.23.0-preview.2/docs/Windows.md">Windows guide</a> &nbsp;·&nbsp;
  <a href="docs/Installer.md">Mac guide</a> &nbsp;·&nbsp;
  <a href="https://github.com/LordEmonad/bloodsynth/releases/download/windows-0.23.0-preview.1/Bloodsynth-Windows-x64.zip">Portable Windows ZIP</a> &nbsp;·&nbsp;
  <a href="https://github.com/LordEmonad/bloodsynth/releases/download/windows-0.23.0-preview.2/SHA256SUMS.txt">MSI checksum</a> &nbsp;·&nbsp;
  <a href="https://github.com/LordEmonad/bloodsynth/releases">Release notes</a>
</p>
<p align="center">
  Plug-ins only &nbsp;·&nbsp; <a href="https://github.com/LordEmonad/bloodsynth/releases/download/windows-0.23.0-preview.1/Bloodsynth-Windows-x64-VST3.zip">Windows VST3</a> &nbsp;·&nbsp;
  <a href="https://github.com/LordEmonad/bloodsynth/releases/download/windows-0.23.0-preview.1/Bloodsynth-Windows-x64-CLAP.zip">Windows CLAP</a> &nbsp;·&nbsp;
  <a href="https://github.com/LordEmonad/bloodsynth/releases/download/vst3-0.4.0-mac/Bloodsynth-VST3-only.zip">Mac VST3</a>
</p>

**Developer previews** · Quit Studio and your DAW before updating. Keep the defaults for Studio and plug-ins, or select individual formats. The unsigned [Windows preview](https://github.com/LordEmonad/bloodsynth/blob/windows-0.23.0-preview.2/docs/Windows.md#preview-limits) includes the playable Rack, CLAP, VST3 and a smaller Studio editor. The [Apple silicon build](docs/Installer.md) includes the full Mac Studio and Audio Unit.

**Studio** · [1,708 Rack choices](docs/Score.md#browse-the-rack) · [67 generated gestures](docs/Synthesis27.md) · [8 playable examples](docs/Showcase.md)

**[Bloodsynth VST3](docs/VST3.md)** · All 1,708 Rack choices · 12 Shape presets · 24 voices · [Mac installer and format guide](#use-bloodsynth-in-a-daw)

> Rain on a copper roof while a dog barks twice behind a closed door. Total duration 8 seconds.

Bloodsynth turns a brief into sound you can edit. Ask Director to move the second bark half a second later. Play both takes, solo the rain, then open the individual layers and see exactly what moved. The local workflow runs offline without an account.

> [!WARNING]
> **Offline Director is in early development. Expect bugs and inconsistent results.** It can miss actions, get the timing wrong or choose a sound that doesn’t fit. For best results offline, start with one action and make one change at a time.
>
> **For complex requests, we recommend trying a [connected AI model](docs/Director-providers.md).** It can help Director interpret several instructions together and revise individual layers. Bloodsynth still renders the sound on your Mac. Results vary in both modes, so preview the take before applying it.

[First sound](docs/Welcome-0120.md) · [Listening examples](docs/Showcase.md) · [Build Core](#build-the-mac-app) · [Ten-minute test](docs/Alpha.md) · [What changed](CHANGELOG.md)

![Bloodsynth Core opens with a text field and eight editable examples](docs/screens/Welcome.png)

## New in this update

[Blood Sound](https://github.com/anomalyco/blood-sound) adds **1,595 sounds and presets** to the Rack in Core. The expansion includes physically modeled instruments, choir voices, individual drum hits, alternate kit mixes and everyday Foley. No recording packs are needed.

- Press **⌘2**, choose **Sketch** and use **⌘F** to find `close grand`, `scream sax`, `thunder` or `creamy thock`. Press **P** for the suggested pitch and **Space** to play.
- Click **FX off** for 62 finishes. Compare the same sound in a dry booth, a concert hall and a spring reverb.
- [Browse every new preset](docs/Blood%20Sound%20Catalog.csv) or [use Sound Lab](docs/Blood%20Sound.md) for voice cleanup, synthesized speech and effects.

The previous 113 slots keep their order and score keys. The count includes alternate settings and kit slots that share a sound. The same bank is available in Studio, the score CLI and VST3.

## Try a first scene

1. [Build Core](#build-the-mac-app) or open your test build. Start at a comfortable volume. Choose **Behind the door**.
2. Click **Create sound**. When the waveform appears, press **Space**. Listen for the second bark.
3. Press **Y** outside the text field to load the suggested edit. Read it and press **Return**. Compare **1** and **2**.
4. Choose **Use take** to work in Cues. Save layers for another session or export a stereo WAV.

In the [Core example](docs/Showcase.md) the second bark moves from 0.724 to 1.224 seconds. The first bark and both rain layers stay put. Different recording editions can produce different results.

## Explore the studio

| Want to… | Start here |
| --- | --- |
| Direct a scene and fix an uncertain detail | [Original plan](docs/Understanding-0120.md) · [Scene editing](docs/Scene-0110.md) · [Project Director](docs/Director-project.md) |
| Perform a sound or design an instrument | [Gestures](WORKFLOWS.md#first-minute-with-the-instrument) · [Forge](docs/Forge.md) · [Voices](docs/Voices.md) |
| Time a contact to picture and shape the mix | [Cues](docs/Cinema.md) · [Timeline](docs/Timeline.md) · [Score and stems](docs/Score.md) · [Mix](docs/Mix.md) |
| Use Bloodsynth in another tool | [Bloodshot](docs/Shared-audio.md) · [MIDI and plug-ins](docs/Integration.md) · [Delivery](docs/Delivery.md) |

[Full workflow guide](WORKFLOWS.md) · [First session](docs/Start.md) · [Command-line render](#render-without-a-window) · [Code map](#code-map) · [Contributing](CONTRIBUTING.md)

![Project Director reviewing the Pressure Glass example](docs/screens/Director.png)

## Testing this build

The standalone Mac app is the focus of this pre-alpha. The app, engine, tests and tools are written in Blood. **Core** builds from this checkout. **Essential** and **Full** use separate recording banks. Read [Recording editions](docs/Edition-0120.md) before moving work between them. Connected models are optional and require separate setup.

> [!IMPORTANT]
> Use copies of important projects. This build has local signing only. AU, VST3 and CLAP are experimental. DAW recall, physical MIDI latency, independent listening and long sessions still need hands-on testing.

[Build 43 verification](docs/Build-43.md) · [Earlier build](docs/Build-29.md) · [Report a bug](CONTRIBUTING.md#report-a-bug) · [License and recording notices](docs/Distribution-0120.md)

<details>
<summary>Engine capabilities and tested limits</summary>


| Area | Mac pre-alpha · 0.23.0 |
| --- | --- |
| [Local Director](docs/Scene-0110.md) | Long-scene pilot up to 48 actions and 300 seconds in one request of up to 3,000 UTF-8 bytes. Five families cover impacts, footsteps, machines, weather and creatures. |
| [Library](docs/Edition-0120.md) | Core has 2,820 models, including 67 generated gestures. Optional private recording packs add Field performances and cuts. Director also exposes 82 built-in sounds. |
| [Timeline](docs/Timeline.md) | 48 kHz sample clock, up to 2 hours per sheet and 512 layers totaling up to 24 hours of clips. Each layer supports four inserts, gain and pan automation and up to 16 overlapping spectral masks. |
| [Synthesis](docs/Voices.md) | 24 stereo voices, two oscillators and four modulation operators per voice. Subtractive, wavetable, additive and FM/PM modes. [Forge](docs/Forge.md) has 1,000 factory patches. |
| [Project Director](docs/Director-operations.md) | 141 operations and 12 signals. A 64 KiB plan can contain up to 96 steps including up to 16 expensive renders or transfers. Locks and selection can restrict the available operations. |
| Integration | AUv2, VST3 and CLAP instruments, MIDI and MPE, a shared [Bloodshot engine](docs/Shared-audio.md), stereo float32 WAV, PCM24, stems, 5.1 and first-order AmbiX. |

The [farm and spacecraft test](docs/Build-27.md#farm-and-spacecraft-test) produced 120 seconds of audio with 166 editable layers in about six seconds on one M3 Pro run. The report includes the exact prompt and listening notes.

</details>

## Use Bloodsynth in a DAW

**Want only the VST3?** Open a trusted local build of `Bloodsynth.pkg`, leave **VST3** checked and deselect the other three items. This also keeps an existing Studio app and its recording packs intact. Reopen your DAW, load **Bloodsynth** on an instrument track and open its editor. Search for **Rhodes**, select **Rhodes Mk I** and play a MIDI note or click a key.

| Choose | For |
| --- | --- |
| [VST3 0.4.0](docs/VST3.md) | **Full Rack + Shape** in VST3 hosts such as Ableton Live, FL Studio, Cubase or REAPER |
| [Audio Unit 0.3.0](docs/AU.md) | 12 Shape presets in Logic Pro or GarageBand |
| [CLAP 0.3.0](docs/CLAP.md) | 12 Shape presets in Bitwig Studio or another CLAP host |
| Studio Core 0.23.0 | Standalone Rack, Director, projects, layers and WAV export |

**VST3** lets you search all 89 families, play up to 24 voices and shape the sound as you play. Use MIDI, the piano roll, the on-screen keys or computer keys when the host passes them through. Select a finish for any of the 1,595 Blood Sound entries. VST3 prepares notes from the Studio models when you choose a sound and transposes them for live performance. Pitch, dynamics and tails can differ from a Studio render. Use Studio to export a precise scene or mix.

**Desktop previews** support Apple silicon with macOS 15+ and Windows x64. See the [Mac component guide](docs/Installer.md) and [Windows preview limits](https://github.com/LordEmonad/bloodsynth/blob/windows-0.23.0-preview.2/docs/Windows.md#preview-limits). The host names above are format examples. See [VST3 checks](docs/VST3.md#build-and-verify) and [build 18 results](docs/Plugin-030.md).

## Build the Mac app

Begin in a fresh copy of the source. Core needs no field recordings. The preparation step builds a local availability table and empty recording slots. Run it once per checkout. To build with supplied recordings follow [recording editions](docs/Edition-0120.md). Native tests on the full archive can use tens of gigabytes of cache.

Use Apple silicon, Xcode Command Line Tools and [Blood 0.0.23](https://github.com/anomalyco/blood/tree/f3fc22cb0beab5bef698feaf274a7d472deb61af). The workspace pins the compiler. The verified build reports compiler `#d1b78d0b` and standard store `#ce5d0f30`. All build dependencies are in the workspace or the pinned toolchain. Named AI providers use external OpenCode v2 at runtime. Claude also requires Claude Code. Neither tool is bundled. With the matching compiler and store installed, run from the repository root in a new terminal.

<details>
<summary>Install the pinned Apple silicon compiler in a fresh checkout</summary>

This uses the same compiler archive and SHA-256 as the [Mac workflow](.github/workflows/mac-core.yml). Skip it if Blood and its matching standard store are already installed.

```sh
(
  set -eu
  mkdir -p .toolchain
  mkdir .toolchain/bin
  archive=.toolchain/blood-0.0.23-macos-arm64.tar.gz
  curl --fail --show-error --location --retry 3 --proto '=https' --tlsv1.2 \
    https://github.com/anomalyco/blood/releases/download/v0.0.23/blood-0.0.23-macos-arm64.tar.gz \
    --output "$archive"
  printf '%s  %s\n' f211878a859e2c230a952092a10b07979783afc18d68ab321f4ea927c3e34355 "$archive" | shasum -a 256 -c -
  tar -xzf "$archive" -C .toolchain/bin
  chmod +x .toolchain/bin/blood
  test -s .toolchain/bin/std-store/sysroot.k2
  .toolchain/bin/blood --version
)
```

</details>

Build and smoke-test Core from the repository root. This keeps the development app under `target/.builds.noindex`. If you already have a Bloodsynth session open, leave it running and skip the final `open` command.

```sh
set -e
if [ -x "$PWD/.toolchain/bin/blood" ]; then
  export PATH="$PWD/.toolchain/bin:$PATH"
fi
export BLOOD_CACHE_DIR="$HOME/Library/Caches/Bloodsynth/blood-0.0.23"
export BLOOD_OFFLINE=1
mkdir -p -m 700 "$BLOOD_CACHE_DIR"
mkdir -p target
if [ ! -e target/Bloodsynth.app ] && [ ! -L target/Bloodsynth.app ]; then
  mkdir -p target/.builds.noindex/Development/Bloodsynth.app
  ln -s .builds.noindex/Development/Bloodsynth.app target/Bloodsynth.app
fi
realpath target/Bloodsynth.app
case "$(realpath target/Bloodsynth.app)" in
  "$PWD"/target/*.noindex/*) ;;
  *) echo 'Use a private development bundle under target in a .noindex folder.' >&2; exit 1 ;;
esac
blood --version
if [ ! -d sound/records12 ]; then blood run --release tools/pack12.blood -- prepare; fi
blood build bloodsynth.main --release -o target/bloodsynth
blood build bundle.main --release -o target/bundle
target/bundle
codesign --force --sign - target/Bloodsynth.app
codesign --verify --strict target/Bloodsynth.app
target/bloodsynth --version
target/bloodsynth sound edition
target/Bloodsynth.app/Contents/MacOS/Bloodsynth --smoke
open target/Bloodsynth.app
```

The local developer bundle has no distribution signing or notarization. The ignored `.toolchain` directory can hold a private compiler installation. A fresh clone can use a matching Blood installation on PATH. The project has no sibling checkout requirement.

## Build the command line on Linux

The offline command line and local Director also build on x86-64 Linux. This is experimental. The studio, live audio and MIDI, picture decoding, AU, VST3, CLAP and connected AI models need the Mac build. Those commands name the missing feature and exit with status 1.

Install Clang 16 or newer, lld and curl. On Debian 13 use `sudo apt install clang lld curl`. The processor must support x86-64-v3. The C library must provide `arc4random`, which glibc added in 2.36. Run from the root of a fresh checkout.

```sh
(
  set -eu
  mkdir -p .toolchain/bin target
  archive=.toolchain/blood-0.0.23-linux-x86_64.tar.gz
  curl --fail --show-error --location --retry 3 --proto '=https' --tlsv1.2 \
    https://github.com/anomalyco/blood/releases/download/v0.0.23/blood-0.0.23-linux-x86_64.tar.gz \
    --output "$archive"
  printf '%s  %s\n' 22bc7b4896607dfc0d69dab91db54416b94367b81646e77d12054f682866ec9a "$archive" | sha256sum -c -
  tar -xzf "$archive" -C .toolchain/bin
  export PATH="$PWD/.toolchain/bin:$PATH" BLOOD_OFFLINE=1
  export BLOOD_CACHE_DIR="${XDG_CACHE_HOME:-$HOME/.cache}/bloodsynth/blood-0.0.23"
  mkdir -p -m 700 "$BLOOD_CACHE_DIR"
  if [ ! -d sound/records12 ]; then blood run --release tools/pack12.blood -- prepare; fi
  blood build bloodsynth.main --release -o target/bloodsynth
  target/bloodsynth --version
  target/bloodsynth director new "A glass pane shatters in three seconds" target/MyGlass --seed 41 --passes 6
)
```

The sound is written to `target/MyGlass/Take.wav`. Many tests outside the commands listed in [Platform](docs/Architecture.md#platforms) still create folders under `/private/tmp` and fail on Linux.

## Verify the build

Run these checks on any edition. The [Mac Core workflow](.github/workflows/mac-core.yml) also tests the Rack and local reviews, renders all eight examples, reproduces the two Director takes and audits the packaged app. It has no recording packs or account credentials.

```sh
blood check
blood lint
blood test cinema --engine native --release --timeout 500 -k Rack -k rack
blood test bundle --engine native --release
blood test sound --engine native --release -k Contacts27 -k Machine27 -k Fan27 -k Coin27 -k Bolt27 -k Motion
blood test studio --engine native --release -k Planner27 -k Upgrade27 -k Ears26 -k Audition25 -k Physics11
blood test sound --engine native --release -k Edition12 -k 'Gesture keys expose' -k 'Gesture engine runs'
blood test studio --engine native --release -k Edition12 -k Feedback12 -k 'Welcome ' -k 'Guide follows' -k Coverage12
target/bloodsynth director new "A glass pane shatters in three seconds" target/FirstGlass --seed 41 --passes 6
```

The remaining qualification checks use the private Full archive and a logged-in desktop. Some regression tests require specific recordings and stored reference outputs. See the [release procedure](docs/release.md).

```sh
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
target/studio --workspace-check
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
| [sound](sound/README.md) | Shared Foley and World voices for Bloodsynth and the optional Bloodshot source build |
| [engine](engine) | Reference stereo driver, bounded queues, emergency silence, clock and impulse oracle |
| [device](device) | Core Audio discovery, live output, rolling program history, replay, armed duplex API and muted checks |
| [session](session) | Linked PCM edits, signed time, marked attack placement, immutable revisions and recovery |
| [bench](bench) | Level matching, blind A/B/X and preference decisions on supplied PCM |
| [picture](picture) | Timed PNG decoding and a native H.264 SDR decode, cancel and restart probe |
| [audit](audit) and [bundle](bundle) | Package, linker map and direct dependency checks, local app packaging and generated Mac icon |

All Bloodsynth application code, tests and project tools are written in Blood. Blood calls macOS frameworks directly. The system libraries and compiler remain external. [Bloodline integration](docs/Roadmap.md#after-standalone-10) stays on the roadmap for after standalone 1.0.

## License

The [MIT license](LICENSE) covers Bloodsynth’s original code, tests and build tools. The [Blood](docs/licenses/blood/) and [Bloodshot](docs/licenses/bloodshot/) notices remain with their respective components. The Mac package includes the project license at its root and inside the app and each plug-in under `Contents/Resources/Licenses/Bloodsynth/LICENSE`.
