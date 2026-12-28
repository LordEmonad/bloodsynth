# Bloodsynth 0.1.0 · Mac preview

For Apple silicon on macOS 15 or later. The app opens muted. Start at a comfortable listening level. Preview buttons use the default output even while the instrument is muted. No account or microphone is needed for local sound design.

## First sound

1. Open **Bloodsynth.app**. Press **⇧⌘O** and choose **Examples / Glasshouse.bloodstudio** in the extracted folder.
2. Press **⌘7** for [Forge](Forge.md). Press Space, draw a new Scan curve, then drag the WAV button to Finder. Press Escape to return.
3. Press **⌘2** for Rack. Turn on Loop and start playback. Choose a different instrument and check that the pulse continues. Click Back.
4. Press **⌘0** for [Project Director](Director-project.md). Choose **Open plan** and select **Examples / Director / PressureGlass.json**. Press 1 and 2 to compare. Press **Use edits** to keep it, then **⌥⌘Z** to undo it from the instrument.
5. Save to a new file with **⇧⌘S**. **Studio → Bounce project** prints the available stems, MIDI and game and film assets. **Show bounces** opens the output folder.

For a build from source, use `target/bloodsynth project example target/Glasshouse.bloodstudio` and open the recipes under `fixtures/Director`.

## What to try next

- [Studio](Studio.md) covers the instrument and keyboard shortcuts. [Projects](Projects.md) covers recovery and Finish. Keep a backup when switching builds.
- [Cues and Director](Director.md) covers layer edits. [Recipes](Director-operations.md) explains the three examples. [Accounts](Director-providers.md) and [audio requests](Director-model.md) are optional.
- [Integration](Integration.md) covers MIDI and file transfer. The [Audio Unit](AU.md), [VST3](VST3.md) and [CLAP](CLAP.md) instruments ship separately under **Plug-Ins**. Start with a disposable DAW session.

This is a locally signed preview. No installer changes your plug-in folders. Live provider quality, physical controllers, use in specific DAWs and long sessions need testing. If something fails, record the version, Mac and host, sample rate, steps, expected result and actual result. Keep recordings, project files, credentials and provider logs private.
