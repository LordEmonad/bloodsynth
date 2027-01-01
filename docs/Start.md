# Bloodsynth 0.23.0 · Core Mac pre-alpha

Start with [Your first sound](Welcome-0120.md), [the ten-minute test](Alpha.md) or [the recording edition guide](Edition-0120.md). Read the [Build 43 checks](Build-43.md) before opening new projects in an older app. Offline Director is in early development. Complex instructions can benefit from an [optional connected model](Director-providers.md).

[Build 21](Build-21.md) · [Explore](Director-060.md) · [Blind lab](Lab-050.md) · [Direct by listening](Director-040.md) · [Rack and Mix](Workspace-030.md) · [Revise one sound](Director-030.md) · [Try Panel](Sound-030.md) · [Instrument plug-ins](Installer.md)

For Apple silicon on macOS 15 or later. Sound starts on. Nothing plays on launch. Start at a comfortable listening level. Preview buttons use the default output even while the instrument is muted. No account or microphone is needed for local sound design.

[Shared audio](Shared-audio.md) · [Build 16](Build-16.md) · [Playback](Playback.md) · [Timeline](Timeline.md) · [World voices](World.md) · [Library](Library.md) · [Recovery](Projects.md)

## A second exercise with Glasshouse

1. From a Core source build, run `target/bloodsynth project example target/Glasshouse.bloodstudio` with a fresh output name. In **Bloodsynth.app**, press **⇧⌘O** and choose the file. If your package includes **Examples / Glasshouse.bloodstudio**, you can use a copy of that instead.
2. Press **⌘7** for [Forge](Forge.md). Press Space, draw a new Scan curve, then drag the WAV button to Finder. Press Escape to return.
3. Press **⌘2** for Rack. Turn on Loop and start playback. Choose a different instrument and check that the pulse continues. Click Back.
4. Press **⌘0** for [Project Director](Director-project.md). Choose **Open plan** and select **Examples / Director / PressureGlass.json**. Press 1 and 2 to compare. Press **Use edits** to keep it, then **⌥⌘Z** to undo it from the instrument.
5. Save to a new file with **⇧⌘S**. **Studio → Bounce project** prints the available stems, MIDI and game and film assets. **Show bounces** opens the output folder.

For a build from source, use `target/bloodsynth project example target/Glasshouse.bloodstudio` and open the recipes under `fixtures/Director`.

## What to try next

- [Studio](Studio.md) covers the instrument and keyboard shortcuts. [Projects](Projects.md) covers recovery and Finish. Keep a backup when switching builds.
- [Cues and Director](Director.md) covers layer edits. [Recipes](Director-operations.md) explains the three examples. [Accounts](Director-providers.md) and [audio requests](Director-model.md) are optional.
- [Integration](Integration.md) covers MIDI and file transfer. The [Audio Unit](AU.md), [VST3](VST3.md) and [CLAP](CLAP.md) instruments are optional. Start with a disposable DAW session.

The [Mac installer](Installer.md) includes Core 0.23.0 (build 45), VST3 0.4.0 (build 19) with all 1,708 Rack choices, and AU and CLAP 0.3.0 (build 18) with the 12 Shape presets. To keep an existing app or recording edition, uncheck **Bloodsynth Studio**. Choose AU for Logic Pro or GarageBand, VST3 for a VST3 host, or CLAP for a CLAP host. Reopen your DAW, add Bloodsynth on a software instrument track and play a MIDI note. Use a plug-in rescan if needed.

This is a locally signed preview. The standalone app leaves your plug-in folders alone. Live provider quality, physical controllers, use in specific DAWs and long sessions need testing. If something fails, record the version, Mac and host, sample rate, steps, expected result and actual result. Keep recordings, project files, credentials and provider logs private.
