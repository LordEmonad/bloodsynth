# Studio projects and Finish

## Recover an edit

Use **Studio → Show recovery files** and sort by modification date. **Recover** opens a portable `.bloodstudio` snapshot alongside your working session. The instrument retains up to 64 checkpoints within a memory budget. The recovery folder rotates three snapshots per project. Use **⌥⌘Z** and **⌥⌘Y** at the instrument for session undo and redo. If missing linked media prevents a checkpoint, keep editing and relink it or explicitly restore the last valid checkpoint. Restoring discards unsaved changes since that checkpoint.

Individual editors also write local drafts after edits settle. [Cues and Timeline](Timeline.md) keep their own JSON, linked media and bounded history. [Rack and Mix](Rack-Recovery.md) keep standalone desk projects. Source and Arrange drafts are portable projects too. A recovered Arrange uses the actual input under **I → P → ⌘6**. Open Forge, Shape, DNA and Finish JSON inside the corresponding editor. A desk draft covers that editor's data. Save the full project to keep the entire session together. Recovery is best effort and cannot cover an edit still in progress.

## Work with Director

Open **⌘0** to [direct a project](Director-project.md) across desks. Unaccepted proposals live in a private worker folder. Accepting a proposal creates a checkpoint, including up to eight recent project directions. Saved sessions and recovery copies can contain your briefs and design notes. Use this build to reopen files saved with Project Director. It can read the earlier Glasshouse and Sunken Cathedral demos.

If a cached WAV is missing or damaged, opening a valid portable project restores the embedded audio in a fresh location. When Cues and Director carry different recordings with the same filename, each keeps its own audio. A separate name such as `Review-1.wav` may appear on extraction. Keep the original file until you have checked playback and saved a copy.

## Start with the example

From the main instrument, press **⇧⌘O** and choose **Examples / Glasshouse.bloodstudio** from the developer archive. Press **⌘7** to draw a different filter contour in [Forge](Forge.md). Return with **Esc**, open **⌘9** and choose **Forge**. Compare **Punch** with **Rewind**. Turn **Loop** on, press **Space** and adjust the Wet mix. The original patch stays editable. For a different source, visit **⌘8**, load two WAVs in [Sound DNA](DNA.md), then select **Sound DNA** in Finish.

For a film or game, open **Examples / Sunken Cathedral.bloodstudio**. Use **⌘5** to compare the original and revised takes. Press **Esc**, then **⌘1** for all 22 cues. Press **3** inside Cues to inspect the 3D paths. The masonry falls past the listener while bubble plumes rise behind them. Choose **Studio → Bounce project** for Bloodshot layers and the spatial game package.

| From the instrument | Action |
| --- | --- |
| ⌘K | Open Studio. The header shows the project number and an asterisk for checkpointed changes since saving. |
| ⇧⌘S / ⇧⌘O | Save a portable project / open one alongside the current session. Plain ⌘S and ⌘O handle a single gesture. |
| ⌘N / ⇧⌘] | Start a project / advance to the next open project. Up to eight may be open. |
| ⌥⌘Z / ⌥⌘Y | Undo / redo a studio checkpoint. Edits after an undo replace the redo branch. |
| Studio → Close project | Close the active project. Closing the last opens a fresh one. |
| Studio → Recover | Open a recovery image as an unsaved project. Use **Show recovery files** to inspect modification dates. |
| Studio → Bounce project | Queue the current snapshot. **Show bounces** opens the output folder. |

## Finish

The six source buttons use **1–6**. Choose Gesture, Rack, Forge, Sound DNA, Cues or Source. A sound must already exist in the relevant tool. **5** loads the entire Cues and Timeline mix, including automation and inserts, up to two hours. Source takes the edited region before the separate Source treatment. Finish accepts up to 60 seconds from its other inputs. Changing the source keeps the controls.

- Drag a slider and release to hear the new print. Double-click restores a single default. Tab and the arrows edit by keyboard. **Z** steps back through up to 64 local edits.
- The first three controls compress stereo-linked bands split at 160 Hz and 3 kHz. Attack responds to transient energy. Drive adds soft saturation. Tape flutter uses a modulated delay. Reverse grains overlaps two 100 ms windows. Stereo echo adds two seconds of cross-fed repeats. Width starts at 50% for the original stereo image. With Target off, Wet mix at zero returns the input exactly.
- Click **Target** or press **M** to cycle Off, −18, −23 and −14 LUFS. Enabling a target applies loudness matching and a −1.5 dBTP ceiling after the wet mix, including when Wet mix is zero. Very short or quiet signals can miss the target. Check the measured **Finish levels.txt** in the bounce. Raw instrument stems keep their original levels.
- **Space** starts or stops, **L** toggles loop and **B** compares the dry signal. Preview level is reduced. Bypass affects audition only. **E** or a click on WAV saves the processed signal. Drag WAV to Finder or a receiving app. Use **S** and **O** for reusable JSON effect settings. Loading settings keeps your chosen source. A project stores both.
- The source print stays separate from the processed print. Finish is an offline editor. Long clips take longer to refresh. Inspect loudness and true peaks before delivery.

For Cues over one minute, Finish displays the first eight seconds and plays the full mix with its effects. Playback previews the sound before the final loudness adjustment. Changing controls mid-play can rebuild the effect history from up to two seconds before the playhead. Offline export processes the whole mix in order, preserving filter, echo and dynamics state between sections. With Target on, it measures the processed signal, applies one gain within the true-peak ceiling and verifies the result. Sharp transients can leave a master quieter than the target. A long Cues bounce also includes **Finish levels.json**. The [Foley command line](Cinema.md#cues--command-1) accepts saved Finish presets.

## What travels with a project

The file stores the current, kept and previous gestures, material and rig, Source recording and edits, both Shape patches, shot ranges and proxy frames, additional audio and automation, Rack pattern or score, Mix settings and audio, Cues and spatial paths, Director takes, stopped MIDI capture, Forge, Sound DNA and Finish. Linked cue samples travel with their original leaf names. A project containing recordings or a Director brief may contain private material.

The format is versioned and checksummed. Maximum file size is 512 MiB, including up to 32 MiB of JSON and up to 128 MiB per WAV. Linked cue samples must be regular local files with simple filenames in a shared folder. Reopening extracts them under **~/Music/Bloodsynth/Project Media**. Picture proxies do not include the original movie. Preserve the originals and keep collection rights records separately.

For recordings that exceed archive limits, **⌘S in [Timeline](Timeline.md)** saves the editable JSON beside the WAVs. Keep those files together. Export stereo audio directly from Timeline or Finish. Automatic recovery, project bounces and workspaces requiring a portable checkpoint are unavailable while the session exceeds the limits. Before restoring an earlier checkpoint, save linked edits separately.

Audio device state, account credentials, temporary auditions, most tool undo histories, active jobs and collection authorization stay outside the project. Save a reserved **Keep** phrase separately. Restored sessions open silently.

## Recovery and bounces

A checkpoint follows a return to the instrument or an idle pause after an edit there. Work still open inside a tool can be lost in a crash. Return and save after an important change. Three rolling copies per session live under **~/Music/Bloodsynth/Recovery**. The newest copy is the one with the latest modification date. In-memory history holds up to 64 snapshots per open project within a 192 MiB budget, always keeping the current one. Large projects may retain just one checkpoint.

Bounces are independent snapshots under **~/Music/Bloodsynth/Bounces**. One worker runs at a time with up to eight more waiting. A running worker can finish after the app closes. Queued snapshots remain on disk and can be reopened. A successful job creates **Prints** with the available stereo renders, MIDI, game and spatial assets and separate Bloodshot layers. The selected Finish source is recomputed for the stored settings. Use **Project.bloodstudio** beside Prints to revise that specific bounce. Check storage before rendering many takes. Recovery, media and bounce folders may contain copies of source recordings.

Long projects include full-length **Cues.wav** and Bloodshot layers. Game and multichannel exports require sheets up to 120 seconds with clips up to 30 seconds. The Mix desk can use a live Cues input up to 120 seconds. If either limit prevents delivery, **Long timeline.txt** lists the omitted outputs.

## Command line

From the workspace root, choose a fresh output name for each command that writes files. The example command creates a general starter. The archive’s Glasshouse project has its own edited Moonlit Glass Pulse patch and finishing settings.

```sh
target/bloodsynth project example Starter.bloodstudio
target/bloodsynth project check Starter.bloodstudio
target/bloodsynth project bounce Starter.bloodstudio Starter
target/bloodsynth game verify Starter/Game
```
