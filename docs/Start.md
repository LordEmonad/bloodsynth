# Bloodsynth 0.12.0 · Mac alpha candidate

Start with [Your first sound](Welcome-0120.md), [the ten-minute test](Alpha.md) or [the recording edition guide](Edition-0120.md). Review [build 29](Build-29.md) before working with an older project.

[Build 21](Build-21.md) · [Explore](Director-060.md) · [Blind lab](Lab-050.md) · [Direct by listening](Director-040.md) · [Rack and Mix](Workspace-030.md) · [Revise one sound](Director-030.md) · [Try Panel](Sound-030.md) · [Instrument plug-ins](Plugin-030.md)

For Apple silicon on macOS 15 or later. The app opens muted. Start at a comfortable listening level. Preview buttons use the default output even while the instrument is muted. No account or microphone is needed for local sound design.

[Shared audio](Shared-audio.md) · [Build 16](Build-16.md) · [Playback](Playback.md) · [Timeline](Timeline.md) · [World voices](World.md) · [Library](Library.md) · [Recovery](Projects.md)

## A second exercise with Glasshouse

1. Open **Bloodsynth.app**. Press **⇧⌘O** and choose **Examples / Glasshouse.bloodstudio** in the extracted folder.
2. Press **⌘7** for [Forge](Forge.md). Press Space, draw a new Scan curve, then drag the WAV button to Finder. Press Escape to return.
3. Press **⌘2** for Rack. Turn on Loop and start playback. Choose a different instrument and check that the pulse continues. Click Back.
4. Press **⌘0** for [Project Director](Director-project.md). Choose **Open plan** and select **Examples / Director / PressureGlass.json**. Press 1 and 2 to compare. Press **Use edits** to keep it, then **⌥⌘Z** to undo it from the instrument.
5. Save to a new file with **⇧⌘S**. **Studio → Bounce project** prints the available stems, MIDI and game and film assets. **Show bounces** opens the output folder.

For a build from source, use `target/bloodsynth project example target/Glasshouse.bloodstudio` and open the recipes under `fixtures/Director`.

## What to try next

- [Studio](Studio.md) covers the instrument and keyboard shortcuts. [Projects](Projects.md) covers recovery and Finish. Keep a backup when switching builds.
- [Cues and Director](Director.md) covers layer edits. [Recipes](Director-operations.md) explains the three examples. [Accounts](Director-providers.md) and [audio requests](Director-model.md) are optional.
- [Integration](Integration.md) covers MIDI and file transfer. The [Audio Unit](AU.md), [VST3](VST3.md) and [CLAP](CLAP.md) instruments are experimental and provided separately in developer builds. Start with a disposable DAW session.

This is a locally signed preview. No installer changes your plug-in folders. Live provider quality, physical controllers, use in specific DAWs and long sessions need testing. If something fails, record the version, Mac and host, sample rate, steps, expected result and actual result. Keep recordings, project files, credentials and provider logs private.
