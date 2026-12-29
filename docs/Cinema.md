# Cinema tools

Press **P** on the main instrument or in Source to open Shape. Try **8**, choose Glass and press **6**. Press **2** to audition, then **Command-4** to inspect the print. Audio output is an explicit action. No media pack or Bloodshot installation is required.

## Shape banks

Press **7** for Core, **8** for Foley, or **9** for Studio. Switching banks leaves the current sound playing until you choose a model. Click a name or use **[** and **]**, then **4**, **5** or **6** for its presets. All three banks work with Pin B, matched comparison, difference, punch, gesture drawing, effects, save and recall. A schema 1 patch keeps its original render path. Save it before using Shift-R to start a current patch.

- Foley has impacts, anticipations, struck materials, clatter, friction, moving air, locks, stamps, low drops, ticks, pages, keys and gong.
- Studio has five ensemble voices, four synthesized gestures and eight processes for your audio. Try a pitched sample, scan grains in reverse, introduce tape drift, widen a sound with chorus, remove clicks, shift pitch through the phase vocoder, add early reflections or master a print. Vocoder needs at least 2,048 frames. Check the final rendered level in Inspect.
- The 34 additional models have three named presets each. The source determines the available duration. Use Cues to specify an independent timeline. These tools render offline. Live keyboard voices remain the original electronic group.

## Cues · Command-1

The opening example layers a pickup, an impact and a metallic resonance at the same contact, then adds a scatter of debris. The vertical playhead can also be set by clicking the ruler. **A** inserts a new hit there. Select a row with Up and Down. Drag a row horizontally, nudge by 10 ms with Left and Right or hold Shift to nudge by one sample. Brackets change the sound. Drag a control or use Tab then minus or plus. **Delete** removes a layer, **Z** undoes, **L** loops and **Space** auditions the whole sheet. Gain, stereo balance, tuning, brightness, force and length affect the selected layer.

**O** replaces the sheet with a saved sheet or timed observations. Save first with **S**. **E** writes an unmastered float WAV. A riser ends at its contact. Other sounds start there. Press **Z** to undo an open or edit. Edits persist when returning to the instrument. Save sheets and scores individually before quitting. They are separate from the Shape patch.

```sh
target/bloodsynth foley list
target/bloodsynth foley example > cues.json
target/bloodsynth foley check cues.json
target/bloodsynth foley print cues.json contact.wav
target/bloodsynth foley spot contacts.json Metal > spotted.json
target/bloodsynth foley world "Driving rain" 600 > rain.json
target/bloodsynth foley master rain.json rain.wav > levels.json
target/bloodsynth foley finish rain.json Finish.json wet.wav > wet-levels.json
```

The contacts file is a JSON array of Bloodsynth session evidence. Multiple shutter observations for a single identity are folded and superseded revisions dropped. Distinct simultaneous identities survive. Choose a synthetic sound for all contacts in the command or select one in Cues before loading. This is a file exchange. A running film project is never modified.

A schema 1 sheet has an absolute signed `start` in 48 kHz samples, a positive frame count and an ordered `cues` list. Each layer has a unique `id`, a case-sensitive `sound`, an absolute `at` with signed `ticks` and positive `scale`, and a `length` in samples. Enter color, force and pitch from 0 to 1, pan from −1 to 1, gain_db from −96 to +6 and an unsigned seed. The print begins at `start` and clips overlapping tails at both edges. Preserve the JSON for its time origin.

Choose one of 66 generated effects, specify `Sample` with a local WAV filename in `body`, or use `Kit impact` with both `body` and `edge`. Put the stereo WAVs beside the sheet and keep them together when moving it. **+ WAV** or **W** links the selected layer. Use **+ Edge** or **D** for a second transient from the same folder. Try a clean Bloodshot kit hit and adjust its tail. Undo restores the previous link.

Kit and hybrid World recordings can run up to one minute. **W** links longer stereo 48 kHz float32 WAVs as individual Sample layers, preserving the original timing. For longer sessions, read the [Timeline recording and archive limits](Timeline.md#long-recordings-and-sessions). Raw cue sheets can be up to 1 MiB. Use 1–512 cues, 128–345,600,000 samples per layer, up to two hours per sheet and up to 24 hours of summed layer durations. **⇧+** and **⇧−** adjust the sheet in one-minute steps.

The commands above use raw Cues JSON. Choose fresh output filenames. `foley print` leaves the level unchanged, so check peaks before playback. `foley master` measures the mix and applies one gain toward −18 LUFS under a −1.5 dBTP ceiling. `foley finish` requires an existing preset saved in [Finish](Projects.md#finish). It applies all ten controls and the chosen loudness target. Both commands report levels as JSON. To include Timeline inserts and automation, export directly from Timeline, use **Cues** in Finish or bounce a portable studio project.

## Continue the shot

- **Command-2** opens [Rack](Score.md). Sketch a sound with a 23-instrument palette or open a score. You can export a WAV, the score or individual tracks via the command line.
- **Command-3** opens [Mix](Mix.md). Switch Foley between Shape, Cues and Rack while keeping your voice, bed, room and fader settings. Each source starts at mix time zero. Mix uses the latest version when reopened. Use Inspect in Mix to check the measured master.
- **Command-4** opens [Scope](Analysis.md) on the current Shape draft. Examine levels, partials or timing. Mark a selection and export JSON or a spectrogram PNG.

The standalone app includes adapted Bloodshot audio code and the Blood audio packages. Press **T** in Cues to work in [Timeline](Timeline.md). Picture rendering and live synchronization with another application remain separate. Larger offline renders and inspections can pause interaction. Check [Studio](Studio.md) for picture guides and delivery.
