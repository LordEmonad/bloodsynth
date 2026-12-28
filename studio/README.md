# Bloodsynth Studio

See the [Shape and Arrange guide](../docs/Studio.md) for patch editing, electronic voices, controller learning, punch-ins, picture and delivery.

A resizable percussion instrument for performing, recording and rendering gestures. Open the [local Mac bundle](../README.md#build-the-mac-app) and press **Return**. The Spiral example moves the contact point. Choose a different surface while it plays, then drag the playhead to find a particular position. Click **Enable sound** for live output. The app starts muted and never requests microphone input. Press **D** to damp the instrument and stop transport.

At rest, move over the field. The 16 rays around the cursor show how much a strike here would excite each resonance, from low to high clockwise. Click to strike, drag for friction, hold to damp locally and release for a free tail. Tension changes the pitches. Decay displays the time for the lowest mode to fall to 1/e of its starting amplitude. Impact changes the force of each attack.

## Project Director

Press **⌘0** from the instrument or click **Project AI** inside Director. [Review edits across the project](../docs/Director-project.md), compare up to three proposals and choose **Use edits** to accept one checkpoint. **⌥⌘Z** on the instrument restores the prior session. **Open plan** runs a [local recipe](../docs/Director-operations.md) without an account.

The [project worker](pilot_work.blood) restores a separate snapshot for each candidate, validates its steps and locked layers, then renders and reopens the candidate. The [review window](pilot_window.blood) offers A/B playback and chained requests. [Preview checks](../docs/Preview-0100.md) include applying a chain, undoing it and redoing it.

## Director cue editor

Press **⌘5** from the instrument or Shape. [Director](../docs/Director.md) renders a proposal, compares the stereo measurements and lets you apply a take to Cues. **Listen** and **Refine** work locally. Use **AI models** to [connect ChatGPT, Claude or Fortytwo](../docs/Director-providers.md) or configure the [audio API](../docs/Director-model.md).

The [picker](director_picker.blood) collects the selection. A [background worker](director_job.blood) checks the request mode before calling the [engine](director_engine.blood). The [text route](director_text.blood) passes measurements and controls to OpenCode. The [audio route](director_model.blood) can include a WAV excerpt. Both use the [reply validator](director_model_reply.blood) before rendering changes. See [Director checks](../docs/Director-checks.md) for the scope of the offline tests.

## Shape the plate

Use the **Gesture** and **Material** tabs or press **M**. Drag on the pickup map to move the stereo receiver independently of the strike. Grip damps the rim. Support changes the response of the mounts. Roughness controls the relief felt while moving. Double-click a control to restore its default. The tension and decay readouts include the current fit. Switching to Gesture restores the timeline without changing these settings.

**H** starts a local one-minute exercise. Strike, keep moving across the plate for at least a second, then press **D** or click Damp. An interrupted slide starts over. The checklist follows manual inputs only. Finishing or timing out writes no data. Press **J** to export one local [exercise receipt](../docs/players.md) if desired. Press **H** to dismiss a result or retry after a timeout.

**Shift-Space** begins at full pressure. While holding Space, use Shift-Up or Shift-Down to change pressure. With a pressure-sensitive pointer, the arc around the contact shows the current value. A normal click uses the Impact setting. **V** opts into one-finger trackpad mode while the window is active. Start a touch with the pointer over the field and lift to release it. Leaving the window’s keyboard focus disables the mode.

## Record a movement

1. Press **R**, click in the field and drag. Lift, strike elsewhere and try a second movement. Space and arrows work too.
2. Press **R** again. The lower graph shows X and Y in the colors beside their axes. The dots mark contact events. Gaps separate strokes. The white playhead follows time.
3. Press **Return** to play or pause. Scrub the graph with the pointer. **L** repeats the movement. Click or use an arrow to take control.
4. Choose a built-in example, then **My take** to return to the recording. After another recording, **Command-Z** or the arrow beside the gesture name swaps the two stored takes.

**Only the latest two user gestures live in memory.** A third recording or opening a file asks before replacing an unsaved older gesture. The app warns before quitting with unsaved gestures. The gesture stores time, X/Y, contact state and normalized pointer pressure. The contact ring traces pressure where the device reports it. Pressure strengthens the attack above the Impact setting and changes friction and contact loss. Change the surface or controls to play the same take through another sound. Automation of these controls is outside the take.

Click the gesture name or press **Command-L** or **Tab** to edit. Return accepts a name and Escape cancels after composition. **Command-S** saves an editable .bloodtake file. **Command-O** opens one. You can also drop a .bloodtake on the field. Loading selects My take at its start, preserves your most recent user gesture for undo and leaves the instrument settings alone.


**Save WAV** or **Command-E** renders the entire selected gesture once, independent of the playhead and loop setting. The save panel suggests a filename. The file is stereo 48 kHz float32 by default. Use **Shift-Command-E** for 24-bit integer PCM with up to six seconds of additional tail. Stop recording before exporting. An empty take needs a strike. A WAV preserves the sound.

Each take is limited to 30 seconds or 8,192 points, including a terminal release. Losing window focus releases the current contact, stops recording and pauses playback. Opening the shortcut sheet also stops transport. A playing take stops when superseded by live input. Seeking pauses playback. Returning to a take from the library selects its start. The recording clock and display use monotonic seconds, and send events at control rate. The WAV renderer resolves contact times to individual samples.

## Keep a performance

**K** opens History. Explicitly arm it, play and press **K** to reserve what you just played. The rolling clock follows rendered audio even with transport stopped. Use **Dim** to reduce the live monitor by a factor of eight. The stereo Print is upstream of this control. Opening the panel stops transport and ends contact. Stop a gesture recording before opening it.

- Drag a new range or move a handle. Tab switches edges, the arrow keys nudge one frame, Command-Z undoes a drag and Command-A selects the full reservation. Suggest recalculates the phrase. A common peak scale fits both channels in the view without touching the samples.
- **Space** previews through the default output. **Command-E** exports a separate WAV. **Return** or **Command-S** commits the selected take to `~/Music/Bloodsynth`. Escape leaves it pending in memory. You can hold one reservation at a time. Disarming clears access to rolling History and preserves this reservation. Discard pending releases it after a second click.
- **L** toggles Library. Use the arrows to select a saved take. Verify compares a new render of the entire retained Print. Open in Source uses the stored Print, including any later trim. A missing source does not prevent editing the Print.
- If a save fails, retry the same request or export the pending audio before quitting. An uncommitted in-memory reservation cannot survive termination. See [storage and recovery](../docs/G2.md).

## Edit stereo audio

**Source** or **I** opens the WAV editor, initially with a file picker. Drag either edge or drag out a new selection. Tab changes the active edge. Left and Right nudge it by a single source frame. **Command-A** selects the original span, **R** reverses, and **B** bypasses the pan control. **Command-Z** undoes the latest edit. **Command-E** saves the selection as a new float WAV. **Command-O** chooses another source. The previous edit survives a cancelled picker. Done returns to the instrument, and the editor remembers its selection until replaced or quit.

Choose Original, Loop, Grains, Transient, Partials, Residual or Rebuild with **1–7**. The waveform shows the source, tinted for the selection. Play and Export use the same offline treatment. The [command line](../resonance/README.md) exposes detailed controls. Processing can occupy the window while a large selection renders.

**K** saves a separate take with a stereo Print and, for an imported file, the local source path, original byte digest, selected frames and processing settings. Opening an existing Print and keeping it again creates an independent audio-only take. The original take remains intact.

**Play** explicitly previews the edit through the default output even while the instrument is muted. Preview gain is capped at one quarter and is independent of the printed level. Focus loss or closing the editor ends playback. The [headless command](../session/README.md) also supports original-encoding bypass and sample placement.

## Controls

| Action | Pointer | Keyboard |
| --- | --- | --- |
| Strike and slide | Press and drag. Motion outside the playing area stops at its edges. | Hold Space and press arrows. |
| Aim | Drag X, Y or R. Positive horizontal is right and positive vertical is up. Radius preserves direction away from the origin. | Arrows move 5% of the radius per step. |
| Choose surface | Bloom, Orbit or Fold | 1, 2, 3 |
| Choose example | Spiral, Figure eight or Ripple | 4, 5, 6 |
| Recall a recording | My take | 7 |
| Record or stop gesture | Record button | R |
| Play or pause | Round play control | Return |
| Loop | Loop arrows | L |
| Seek | Drag along the graph | Option-Left or Option-Right steps 100 ms. Home or Delete rewinds. |
| Swap with previous recording | Curved arrow beside the gesture name | Command-Z |
| Dampen and stop | Damp | D |
| Tension and decay | Drag dials vertically | Comma and period for Tension, add Shift for Decay |
| Strike force | Drag Impact horizontally | [ and ] |
| Path lifetime | Drag Trail horizontally | Shift-[ and Shift-] |
| Reset dial | Double-click a dial or slider comb | — |
| Snap, path and crosshairs | Two switches and target icon | S, T, G |
| Focus | Expand icon | F |
| Center and clear strike count | Arrow beside the trace switch | Escape also stops recording. |
| Keyboard reference | Keyboard icon | ? or slash. Dismiss with a key or click. |
| Edit gesture name | Click the name | Command-L or Tab |
| Save or open an editable gesture | Drop a local .bloodtake file to open it | Command-S or Command-O |
| Blind comparison | Compare | B |
| Render selected gesture | Save WAV | Command-E |
| Close | Window close control | Command-W or Command-Q |

The shortcut mapping uses Mac key positions. The counter follows strikes up to the playhead during replay. The field visualizes the model at slowed frequencies. Its shape is independent of actual speaker output.

## Compare by ear

With the Material strip visible and a changed fit, **B** compares the original mounting with your edit on the same surface. Both clips use the same tension, decay, two attacks and pressure sweep. The revealed JSON includes the edited pickup, grip, support, roughness and protocol `bloodsynth/material/v1`. For the ordinary surface comparison, use the Gesture tab.

In the ordinary comparison **B** compares the selected surface and the next one in the catalog. This uses a repeatable pair of taps at fixed settings for both surfaces. Each round draws a fresh private seed. Letters can repeat across rounds. Click **A**, **B** and **X** or press the corresponding keys. **Each Play control requests sound on the default output**, even when the instrument is muted. Complete each two-second excerpt to enable voting. A green dot marks completion confirmed by the system player. A failed or missing completion blocks that vote. Escape closes the bench and stops playback.

Use **W** for ABX or **P** for Preference. Switching starts a new round. In ABX choose which sound matches X using **1** or **2**. In Preference choose A, B or **3** for a tie. **S** opens a save panel for the revealed JSON result. Save before leaving or starting the next round with **N**. A round records playback order, the seed, mapping, decision, source IDs, aligned frame offsets and calibrated gains. The [listening protocol](../bench/README.md) describes its limits.

## Implementation and verification

- [layout](layout.blood) defines shared geometry. The default content size is 1320 × 824 points, fitted to the available screen, with a minimum of 960 × 640. Focus hides the instrument controls and motion strip. [Input](input.blood) uses the drawing layout for hit tests and explicitly releases capture when the layout changes.
- [The field](surface.blood) animates 125 illuminated strands. [The rasterizer](silk.blood) caches projected geometry and the resting image. [The compositor](readout.blood) caches a separate surface, control regions, graph and playhead. Hover can repaint just the cursor. Strikes repaint the field while it rings. A stationary window does not continuously render. macOS Reduce Motion suppresses the strike animation and wave deformation.
- [Take](take.blood) stores timestamped inputs and interpolates within contacts. [Transport](transport.blood) manages the example library, replay, looping and the two recording slots. These are control-thread operations. Keep allocation and drawing off the audio thread.
- [The device bridge](sound.blood) delivers live contact changes and the strikes crossed by each playback interval. The [resonator](../resonance/README.md) runs on the device callback or offline. The [save panel](save.blood) writes only after the user confirms a file URL.
- [Kit](kit.blood) contains the native declarations. [The manifest](package.blood) lists host symbols. The app has no custom C or Objective-C bridge. The window check below requires a logged-in desktop and closes automatically.

```sh
blood test studio/ --engine native
blood test studio/ --engine native --release
blood build studio.main --release -o target/studio
target/studio --smoke
target/studio --window-check
```

Tests exercise locally constructed AppKit events, 16 size combinations, radial bounds, transport transitions, point limits, queued timestamps and out-of-order seeks. See [the native window checks](../docs/window.md) and [the G0 ledger](../docs/G0.md) for remaining platform work.
