# Project Director

Use **⌘0** from the instrument, **Studio → Project AI**, or **Project AI** inside Director. The original **⌘5** page is still available for cue-by-cue editing, layer locks, solo, takes and local reference matching.

## Try it in a minute

1. Open **Glasshouse.bloodstudio** from the examples with **⇧⌘O**. Press **⌘0**.
2. Choose **forge** so the A side represents the current patch. Choose **Variations**, leave the example direction in the field and press **Propose**. Local processing needs no account.
3. Use **Space** to audition. Use **1** and **2** for A and B. Try the brackets or click **Proposal** to switch between results. The display reports the measured loudness and peak of each unattenuated render. Playback turns the louder signal down for comparison when both are above the loudness gate. Preview gain never changes an export.
4. Select **From project** to change the next request to **From proposal**. Try “Rewind finish” locally. Compare the new print against the selected proposal. **Measure locally** adds feedback while retaining the editable proposal. The arrow buttons scroll through the review. **Save plan** writes the steps from every round in the selected branch to one reusable JSON file.
5. **Use edits** or **⌘Return** accepts the chosen project. **Use + bounce** also queues a render. A chain of edits counts as one session undo. Try **⌥⌘Z** and **⌥⌘Y** on the instrument. Save the project with **⇧⌘S**. Back closes the temporary review and discards unaccepted proposals.

**Open plan** always runs locally. In the Mac package, choose a JSON file in `Examples/Director`. Each example also has an editable `.bloodstudio` file and a WAV preview. For a fresh reproduction, start each plan from Glasshouse.

| Example | What to try |
| --- | --- |
| PressureGlass | Open Cues and explore the two embedded renders, generated cracks and spatial paths. Open Finish for the stereo master. |
| FreightLift | Open Arrange for the motor movement, then Mix to hear the arrangement with the mechanical contacts. The film and game packages contain the cue sheet. |
| NightWing | Inspect the expressive performance and the gesture, or solo the wing beats in Cues. |

## Direct a connected model

Open **AI models**. Use **Refresh** to discover models or **Connect** to set up a provider. See [named accounts](Director-providers.md) for ChatGPT, Claude and Fortytwo and [audio model setup](Director-model.md) for a configured audio endpoint. Select an available model and choose **Use**. Pick a focus that already exists in the project. Press **Tab** to select the text field.

Try this on Glasshouse with a connected model.

> Make a pressure tank buckle. Analyze the current Forge patch and Cues with DNA. Blend their timbres and fit the result to Forge. Print it into a new cue sheet. Add a metallic crack at 1.5 seconds moving left to right. Finish at −18 LUFS. Give me a second version with a shorter tail.

Turn on **Variations** to request up to three choices. Every choice begins from the same snapshot. The model may return fewer. No remote request is triggered by Return. Click **Send** for each request. Provider availability, credit usage and model quality depend on your account. You can continue working locally after an error.

- **Focus** selects the input for measurement and comparison. The plan may select a different output or use other tools. If a focus is empty, select an existing signal, such as gesture. Audio mode keeps the focus under your control. Confirm any excerpt from a pending proposal before it is sent.
- **Freeze focus** protects a desk from direct edits in this review window. Select other desks to freeze more. If you freeze a desk after a proposal edits it, that proposal cannot be applied or continued until you unfreeze it. A frozen desk can still be read as input. Changing an upstream source can affect what you hear through it. Existing locked cue layers are protected individually, including spatial paths.
- **From project** starts independent attempts. **From proposal** makes the next request from the selected working copy. A successful editing request replaces the previous set. Save plans you want to reuse before trying a new direction. A saved plan replays the entire selected branch against its starting project. Combined branches must fit the same 96-step, 16-render and 64 KiB plan limits.
- **Recall** cycles through up to eight recent directions stored with the session. Accepted project history includes the brief, note, output, operations and loudness. Treat shared project files and recovery copies accordingly. A plan file includes the design note and editing operations.
- **Share history** starts off. Turn it on to include up to four recent briefs, notes, outputs and loudness values. While continuing from a proposal these can include earlier rounds. You can still explicitly send a recalled brief through the text field.

## What leaves the Mac

Local processing, opening a plan and measuring do not contact a provider. Named accounts receive text including the brief, editing vocabulary, selected controls, locks and numerical measurements. They receive no waveform file. The optional audio endpoint also receives up to six seconds of the selected stereo signal near its peak, which may include recordings. The project file, linked media paths, project title and picture frames stay local. A brief or shared note can include details you type. Check these before sending. Provider software can maintain its own history.

The model returns a typed proposal. Bloodsynth checks the request ticket, fields, ranges, locks, render and project restoration locally. A rejected choice cannot partly apply. The app never lets a plan select a file path, open a device, execute arbitrary code, approve recording rights or drive another app. Exports require your choice. The AU, VST3 and CLAP instruments are separate from this standalone project editor.

## Automation

Use [the operations reference](Director-operations.md) for the controls, limits, recipes and frame conventions. From the checkout, generate a starter project and use a fresh destination for each run. You can also set `base` to your copy of Glasshouse and skip the `project example` command.

```sh
base=target/DirectorStarter.bloodstudio
target/bloodsynth project example "$base"
target/bloodsynth director project guide
target/bloodsynth director project inspect "$base"
target/bloodsynth director project run "$base" target/Review \
  --focus forge --brief "Forge glass pulse with cassette finish" --variants --bounce
target/bloodsynth director project run "$base" target/Pressure \
  --plan fixtures/Director/PressureGlass.json --bounce
```

For another AI or local workflow, give it the guide, a suitable subset of the inspection and a brief. Have it return a plan with zero or omitted ticket, then run `--plan`. You control what that external workflow sees. The built-in connected workflow requests a fresh ticket automatically. Use `--provider chatgpt`, `--provider claude`, `--provider fortytwo` or `--provider audio` with a brief to send once. An optional `--model-id` selects a named account model. Add `--history` only to share recent directions. Repeat `--lock` for multiple desks.

The CLI leaves the input file intact. It writes `Before.wav`, `Result.json` and a numbered directory per valid choice containing `Project.bloodstudio`, `Preview.wav` and `Plan.json`. With `--bounce`, each choice also gets `Prints` with available project outputs. The first valid candidate is numbered 1 even if the original first choice failed. Check the rejected list in the report.

## Current boundaries

Offline briefs use a small English vocabulary for scenes, cue refinement, Forge, DNA and Finish. JSON plans expose more operations. Free-form cross-tool requests need a connected model. A plan can contain up to 96 steps with up to 16 expensive renders or transfers and has a 64 KiB limit. A model gets selected state, including up to 64 cue controls and 32 score track summaries. A project can hold more than the model sees. For very large projects the review screen refuses to apply when the current and proposed snapshots together exceed the undo budget of 192 MiB. The CLI can still produce a separate project within the file limits.

The measured preview is stereo. Use the exported game package for spatial channels and Bloodshot for the film edit. Human listening, timing against the picture, physical MIDI, live AI accounts and the intended DAW still need separate review.
