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
```

The contacts file is a JSON array of Bloodsynth session evidence. Multiple shutter observations for a single identity are folded and superseded revisions dropped. Distinct simultaneous identities survive. Choose a synthetic sound for all contacts in the command or select one in Cues before loading. This is a file exchange. A running film project is never modified.

A schema 1 sheet has an absolute signed `start` in 48 kHz samples, a positive frame count and an ordered `cues` list. Each layer has a unique `id`, a case-sensitive `sound`, an absolute `at` with signed `ticks` and positive `scale`, and a `length` in samples. Enter color, force and pitch from 0 to 1, pan from −1 to 1, gain_db from −96 to +6 and an unsigned seed. The print begins at `start` and clips overlapping tails at both edges. Preserve the JSON for its time origin.

Choose one of 53 generated effects (including Ice crack, Rumble, Rainfall, Growl, Vent, Masonry, Bubble plume, Stress, Turbine, Gale, Bellow and Vault echo), or specify `Sample` with a local WAV filename in `body`, or `Kit impact` with both `body` and `edge`. Put the stereo WAVs beside the sheet and keep them together when moving or saving the sheet elsewhere. In Cues use **+ WAV** or **W** to link the selected layer to a recording. Use **+ Edge** or **D** for a second transient from the same folder. You can use your own Bloodshot kit files directly. Pick a clean hit, then adjust its tail. A new body resets pitch, brightness, force and length. Undo restores the previous link. The entire sheet uses one media directory. Linked WAVs may be up to a minute, with 30 seconds used per layer. Use trusted local files. Limit sheets to 1 MiB, 1–512 cues, 128–1,440,000 samples per layer, 120 seconds on the timeline and ten minutes of summed layer durations. Avoid excessive peaks in layered prints.

## Continue the shot

- **Command-2** opens [Rack](Score.md). Sketch a sound with a 23-instrument palette or open a score. You can export a WAV, the score or individual tracks via the command line.
- **Command-3** opens [Mix](Mix.md). Switch Foley between Shape, Cues and Rack while keeping your voice, bed, room and fader settings. Each source starts at mix time zero. Mix uses the latest version when reopened. Use Inspect in Mix to check the measured master.
- **Command-4** opens [Scope](Analysis.md) on the current Shape draft. Examine levels, partials or timing. Mark a selection and export JSON or a spectrogram PNG.

The standalone app includes adapted Bloodshot audio code and the Blood audio packages. Timeline editing, picture rendering, project execution and live synchronization with another application remain separate. Larger offline renders and inspections can pause interaction. Check [Studio](Studio.md) for picture guides and delivery.
