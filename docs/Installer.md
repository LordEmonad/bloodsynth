# Play Bloodsynth in your DAW

**Apple silicon · macOS 15 or later · Experimental**
[Download Bloodsynth.pkg](https://github.com/LordEmonad/bloodsynth/releases/download/vst3-0.4.0-mac/Bloodsynth.pkg) · [Mac first-open help](https://foundation.emonad.lol/bloodsynth/#mac) · [Windows setup](https://foundation.emonad.lol/bloodsynth/#windows)

This preview is locally signed and has no Apple notarization. If macOS blocks the first open, check the source before continuing. Open System Settings → Privacy & Security and choose **Open Anyway** only if you trust the download. Stop if macOS reports damage or malware. Use a native Apple silicon host for the plug-ins.

**Want just the VST3?** Open `Bloodsynth.pkg` and leave only **VST3** checked. Studio is optional. Uncheck **Bloodsynth Studio** to preserve a current app, including a recording edition with the same build number.

| What you want to do | What to select |
| --- | --- |
| Play all 1,708 Rack choices in a DAW | **VST3 0.4.0 (build 19)**. Includes the 12 Shape presets, a searchable Rack and a playable keyboard. No standalone app or external sample library required. |
| Play the 12 Shape presets in an AU or CLAP host | Audio Unit or CLAP 0.3.0 (build 18). These formats have no Rack browser. |
| Use Director, edit a scene or layer effects | Bloodsynth Studio Core 0.23.0 (build 45). Export a WAV to bring the exact mix into your DAW. Core contains no recording packs. |

## Install and play

1. Save your session, then quit Bloodsynth and the DAW.
2. Open **Bloodsynth.pkg**. Leave all four items checked or choose the ones you use. Deselect **Bloodsynth Studio** if you only need the instruments.
3. Install for your account. To play standalone, open **Bloodsynth** in the Applications folder inside your home folder. Studio starts muted. To use the plug-ins, reopen your DAW. Create a MIDI or software instrument track. Load **Bloodsynth** from instruments. It stays silent until it receives notes.
4. In VST3, search for **Rhodes**, click **Rhodes Mk I** and try **Dry booth**. In any format, try **Night choir** in the preset menu. Play your MIDI keyboard or draw notes in the piano roll. Save and reopen a test session to check recall. If the instrument is missing, enable the format and rescan the folder listed below.

| Choice | Typical use | Location under your home folder |
| --- | --- | --- |
| Bloodsynth Studio | Director, projects, sound design and WAV export | `~/Applications/Bloodsynth.app` |
| Audio Unit | Logic Pro and GarageBand | `~/Library/Audio/Plug-Ins/Components/Bloodsynth.component` |
| VST3 | Ableton Live, FL Studio, Cubase, REAPER | `~/Library/Audio/Plug-Ins/VST3/Bloodsynth.vst3` |
| CLAP | Bitwig Studio and other CLAP hosts | `~/Library/Audio/Plug-Ins/CLAP/Bloodsynth.clap` |

The host names are examples. See the [VST3 playback details](VST3.md), [AU](AU.md) and [CLAP](CLAP.md) guides. Live discovery, playback and project recall still need checking in each target DAW. Local bundles have ad hoc signatures and the package is unsigned. macOS may block a transferred copy.

**Updates.** Back up any installed developer bundles first. A selected item can replace its previous version in the listed location. Deselecting an item leaves the existing copy alone. To remove an item, close the DAW and move only that item from the listed folder to Trash. Keep your projects and custom presets.

## Make a development installer

Start with a fresh checkout in a directory ending in `.noindex` and the [pinned Mac toolchain](../README.md#build-the-mac-app). Put Blood on PATH and set the isolated cache and offline variables in the README. Use the commands below in place of the standalone build. Run them from the repository root.

```sh
set -e
blood run --release tools/pack12.blood -- prepare
blood test bundle --engine native --release
blood run --release bundle.main -- installer
```

The last command assembles the app and three plug-ins, signs each ad hoc, and checks their versions, Rack inventory and recording count. It expands the package to compare each payload, check its signature and inspect the update rules. It queries Apple Installer for the current account domain and previews all 15 nonempty combinations without installing anything. The output is an unsigned **target/Bloodsynth.pkg** for local testing. Building the standalone app with `target/bundle` still works independently.

For a preview of the choice list and two help screens alone, run `blood run --release bundle.main -- preview`. This writes to `target/Installer-preview.noindex`. The installer’s [choice and domain definitions](https://developer.apple.com/library/archive/documentation/DeveloperTools/Reference/DistributionDefinitionRef/Chapters/Distribution_XML_Ref.html) restrict installation to the current account. The [component policies](https://keith.github.io/xcode-man-pages/pkgbuild.1.html) request identifier and version checks and disable relocation. No install scripts run.

For release engineering, use `blood run --release bundle.main -- package` with four trusted, already built and signed bundles directly under `target`. This mode preserves the provided signatures and executes the staged Studio binary to verify Core. Do not use it with third-party bundles. The resulting product still needs separate release signing and notarization before public distribution.

## Mac acceptance

- Check the [release tests](release.md), the [three instrument checks](Plugin-030.md), and the signed app smoke test. Confirm the current account is the only install domain. Inspect the choices, destinations and package contents without installing.
- On a disposable test account with permission, try a plug-in-only install, a full install and an upgrade. Verify that deselected components, newer builds, unrelated files and relocated copies remain untouched. Check the standalone app and test instrument discovery, a first note, automation and recall in each available native host.
- Keep local signing distinct from a publicly distributable build. Record Mac and host versions, installer and bundle hashes, passes, failures and untested cases.
