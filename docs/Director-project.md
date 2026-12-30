# Project Director

For local scene inspection, pins, placement, obstruction, level and repair controls, see [the scene operations](Director-operations.md#read-and-revise-a-scene-in-011). [Director](Scene-0110.md) also offers these editing workflows without an account.

Try [searching and inspecting an airlock](Director-040.md) or [clearing space for footsteps](Masking-040.md). **Profile** can enable [personal targets](Taste-040.md) on a request. With a named model, include targets explicitly for the next Send. The render, search and evaluation run on the Mac.

For precise revisions, use the arrows beside **Next edit** to limit changes to one cue. Compare **1** for Before, **2** for After and **3** for Difference. Choose the same signal and time range for both sides. The [rain and lightning walkthrough](Director-030.md) covers protection, measured overlap and replay.

Use **⌘0** from the instrument, **Studio → Project AI**, or **Project AI** inside Director. The original **⌘5** page is still available for cue-by-cue editing, layer locks, solo, takes and local reference matching.

## Try it in a minute

1. Open **Glasshouse.bloodstudio** from the examples with **⇧⌘O**. Press **⌘0**.
2. Choose **forge** so the A side represents the current patch. Choose **Variations**, leave the example direction in the field and press **Propose**. Local processing needs no account.
3. Use **Space** to audition. Use **1** and **2** for A and B. Try the brackets or click **Proposal** to switch between results. The display reports the measured loudness and peak of each unattenuated render. Playback turns the louder signal down for comparison when both are above the loudness gate. Preview gain never changes an export.
4. Select **From project** to change the next request to **From proposal**. Try “Make it narrower and drier” locally. Compare the new print against the selected proposal. **Earlier round** and **Later round** revisit other directions. **Measure locally** adds feedback while retaining the editable proposal. The arrow buttons scroll through the review. **Save plan** writes the steps from every round in the selected branch to one reusable JSON file.
5. **Use edits** or **⌘Return** accepts the chosen project. **Use + bounce** also queues a render. A chain of edits counts as one session undo. Try **⌥⌘Z** and **⌥⌘Y** on the instrument. Save the project with **⇧⌘S**. Back closes the temporary review and discards unaccepted proposals.

**Open plan** always runs locally. In the Mac package, choose a JSON file in `Examples/Director`. Each example also has an editable `.bloodstudio` file and a WAV preview. For a fresh reproduction, start each plan from Glasshouse.

Try “A rainstorm with a cassette finish” in Local mode. Director builds the cues first and routes them through Finish. “Cassette finish” alone uses the current focus. Questions such as “What does the cassette finish do?” produce a listening report without proposing changes. To request an edit locally, use a direct instruction.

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
- **From project** starts independent attempts. **From proposal** makes the next request from the selected working copy. Use **Earlier round** and **Later round** or **⌘[** and **⌘]** to return to another result, then pick a proposal and branch again. Director keeps up to four other rounds within a 256 MiB project and preview budget while this window is open. Save any plans you want to reuse later. A saved plan replays the selected branch against its starting project. Combined branches must fit the same 96-step, 16-render and 64 KiB plan limits.
- **Recall** cycles through up to eight recent directions stored with the session. Accepted project history includes the brief, note, output, operations and loudness. Treat shared project files and recovery copies accordingly. A plan file includes the design note and editing operations.
- **Share history** starts off. Turn it on to include up to four recent briefs, notes, outputs and loudness values. While continuing from a proposal these can include earlier rounds. You can still explicitly send a recalled brief through the text field.

## Local ears

In the development build, choose **Project Director** (⌘0) → **AI models** → **ChatGPT** and choose a connected model. Cycle **AI calls** past 3 to **Local ears**. Start **From project** with editable Cues and no layer selection. Describe one new effect, click **Send + review** and read the confirmation. Applying the proposal replaces Cues. You can preview or discard it first.

This mode makes up to two text requests through the [selected account](Director-providers.md). The first includes the brief, control ranges and a shortlist of up to 28 generated voices. When the first plan passes validation, Bloodsynth renders a draft on this Mac. The second request adds the generated operations, acoustic report, individual layer measurements and results of up to two local trial renders. The model can keep the draft or suggest a revision. If the initial response fails the plan checks, the second request instead asks for one replacement with a fresh ticket. No third request is made. The app sends neither audio nor existing project data in this mode. Briefs are shared as typed. Provider usage limits and charges can apply. History, external files, variations, continuing from a proposal and automatic application are disabled.

Use a new output directory for each run. Only the first command below needs a connected account.

```sh
target/bloodsynth director project run Start.bloodstudio Review --brief "Three taps, last softer" --provider chatgpt --ears
target/bloodsynth director planner "Three taps, last softer"
target/bloodsynth director ears "Three taps, last softer" Review/1/Preview.wav
target/bloodsynth director ears "Three taps, last softer" A.wav B.wav
target/bloodsynth director project run Start.bloodstudio Offline --brief "Three taps, last softer" --ears --ear-draft Draft.json --ear-revision Change.json
```

The `planner` command prints the first prompt with a test ticket of zero. For the offline test, supply a JSON plan with `listen` set to `cues`, a `note` and `steps`. Omit the ticket. Begin with `cue.new` whose value is the total length in frames. Use `cue.add` and `cue.set` to build a single generated scene of 0.25–6 seconds with at most 16 layers and 48 seconds of combined audio. Omit `--ear-revision` to inspect the draft first. The optional second file contains only incremental edits or empty steps for approval. Changes to `at` and `length` use absolute 48 kHz frames. They resolve into the creation steps before validation. A rejected revision keeps the draft.

Every measured take has an `Ears.json` and a `Layers.json`. The latter describes generated layers rebuilt in an empty project. The strongest 30 ms of each layer are compared with the other sounds in that interval. A low margin or large masked fraction can point to a buried sound, including an intentionally quiet one. The initial draft also gets `Trials.json` when the revision pass is available. Every trial starts from the same draft and changes one control. An empty list indicates unavailable or ineligible measurements. See [Synthesis 27](Synthesis27.md) for motion, voices, test results and limits.
 In `Result.json`, `approved` means the planner kept the draft. `original` or `revision` is a local preview preference. `tie` or `neither` leaves the preview on the draft with no winner. The standalone two-file check outputs `A`, `B`, `tie` or `neither` and both reports. It allows different lengths. Project revisions also have to retain duration and pass the existing render safety checks.

The standalone analyzer accepts audible material of 40 ms–12 s on the internal stereo 48 kHz timebase. It compares the brief with the rendered samples. It estimates onset, active end, attack count and levels, gaps, stereo direction and spectral peaks. Times are frames except fields ending in `_ms`. The eight windows cover the active span. Positive channel differences indicate the right side. The spectral peak can jump between harmonics. It does not establish pitch or motor speed.

The language rules cover common positive English requests. Negations can disable them. Dense hits can merge within 90 ms, a textured tail can create extra landmarks, and the active span includes the onset as well as the decay. The bundled Ear21, Ear20 and family models supply broad material and action evidence. `fit` is a relative score. A difference of 0.10 or less gives no preference when both pass. No score certifies realism. Compare both previews before applying.

## Audition a new effect

In the development build, open **Project Director** (⌘0), choose **AI models → Audio model**, and turn on **New effect**. Start from the project with Cues unfrozen and no layer selection. Enter a short action with timing and a material, then click **Send & audition**. Review the disclosure before sending. This needs a [configured audio endpoint](Director-model.md). Named text accounts have a separate workflow.

```sh
target/bloodsynth director project run Example.bloodstudio NewEffect \
  --brief "Two metal catches click, pressure escapes and the door slides right." \
  --provider audio --audition
```

One Send authorizes up to three potentially billable requests. This mode is for a new 0.25–6 second effect at 48 kHz with up to 16 generated layers and 48 seconds of combined layer time. It cannot edit one existing layer. It excludes variations, history, libraries, profile targets and additional review rounds.

1. The provider gets the brief, the synthetic voice list and control instructions. Bloodsynth validates one plan, renders it on a private copy and checks level and true peak. A necessary gain reduction becomes replayable layer edits.
2. The provider gets the generated draft, resolved controls, measurements and flags. It can keep the draft or propose changes. Existing contact times and the total duration stay fixed.
3. If the revision passes the local comparison checks, the provider gets one level-matched pair in random order. Both excerpts cover the same interval with the greatest change, up to 2.875 seconds per take with a 250 ms gap. A vote includes an explanation. The provider may choose a tie or reject both. It cannot edit during the vote.

Listen through each full take, especially the parts outside the comparison. With two proposals, **1** selects the draft and **2** selects the revision. This order stays fixed for you. The recommendation only sets the initial selection. Applying the selected take **replaces Cues**, including its prior timeline and routing. Save a copy if you need both arrangements. Close without applying to keep the current project.

An unavailable or invalid first design triggers a labeled Local attempt within the same limits. If a local design depends on a recording or falls outside the limits, Director also tries its built-in scene planner. Local scenes use the plan's numeric seed range before rendering, so the saved plan can reproduce the result. A brief without a compatible take can still fail. If a later request fails, the first playable draft stays selected. Local is also available directly with no account or network. Local measurements catch specific technical faults. They cannot prove a convincing performance or intent match.

For CLI results, open `Result.json`. The optional `audition` value is `local`, `draft`, `approved`, `original`, `revision`, `tie` or `neither`. The last two mean no winner. The zero-based `recommended` index still points to a preview. Read `reviews` and `rejected` for the decision, failure or excerpt position. Each numbered folder contains a preview, project and plan. Replay without contacting a model using `--plan NewEffect/2/Plan.json` with the same starting project and a fresh output directory.

## Local preferences and review

In Local mode, turn on **Learn locally** to reuse some of this project’s accepted Forge, DNA and Finish controls. The CLI equivalent is `--learn` with a local brief. The most recent choices carry more weight. Director uses the final setting for each control in a round and ignores unaccepted parent proposals. It lists the controls it reused. Alternative designs can override them. Turning the switch off stops reuse. No separate preference file or shared profile is created. **Share history** is a separate choice.

Relative directions such as “a little brighter”, “narrower”, “more echo” and “drier” work on the current Forge patch, DNA profile or Finish chain. The selected sound must already exist. Choose **From proposal** first when working on a pending design. Use **Variations** for more pronounced differences in articulation, tone, width or release.

After rendering, Director compares the measured signal with the focus, explains the edits and flags issues for review. Checks cover clipping, peak headroom, loudness gating, abrupt steps, channel opposition, DC and the first and last 20 ms. A deliberate hard start can trigger a warning. Audition each print. Use [strict analysis](Analysis.md) for the full delivery checks.

Generated proposals can receive up to two extra local trials by default. The CLI accepts `--passes 0` through `--passes 3`. Trials can reduce cue or mix peaks, fade exposed ambience, or steer requested tone and width on supported desks. A trial must improve the measured score and pass the local protections before its edits join the saved steps. The review lists accepted and skipped trials. Large input snapshots over 64 MiB skip these extra project trials. Opening a plan executes the supplied steps directly. Explicit cue generation and refinement operations run their own measured search. Local trials never call a provider. Director skips those trials for excerpt monitoring and plans with staged tool results to keep files and previews in sync.

## Ask for a second opinion

With a named text model selected, click **AI calls** to set the maximum number of requests per Send. One is the default. With ChatGPT, the separate [Local ears](#local-ears) option after 3 creates a new effect. Two or three let the same provider review the locally rendered draft against the brief. Each review gets controls, measurements, flags and tool observations. It can approve, propose more edits, or correct an invalid plan. A rejected reply consumes a call. Variations and multi-call review are separate modes. An ordinary audio edit uses one call. New effect has its own listening sequence.

Every valid revision has its own preview. Director starts on the earliest proposal unless a revision improves the measured checks or an explicit width or brightness goal. You can choose another version. Use the CLI option `--rounds 2` or `--rounds 3` for the same workflow. In `Result.json`, `recommended` starts at zero. Add one for the corresponding directory. A provider can misinterpret instructions. Compare the changes before **Use edits**.

**Library** grants local matching for this review session. It starts off. The CLI equivalent is `--library DIR`. Loading a match replaces Source or Forge in the proposal only. A saved search depends on the local collection. Keep the resulting project for a self-contained copy. The worker saves reports, captures, stems and requested prints in a private numbered **Tools** folder. Choose **Keep files** (or **Files** in a narrow window) to move those outputs to Music → Bloodsynth → Bounces before you leave the review. CLI proposals include that folder directly. Captures stay separate from your live library.

## What leaves the Mac

Local processing, opening a plan and measuring do not contact a provider. Named accounts receive text including the brief, editing vocabulary, selected controls, locks and numerical measurements. They receive no waveform file. For an ordinary project edit, the optional audio endpoint also receives up to six seconds of the selected stereo signal near its peak, which may include recordings. In **New effect**, the only audio sent is the new synthesis described above. The project file, linked media paths, project title and picture frames stay local. A brief or shared note can include details you type. Check these before sending. Provider software can maintain its own history.

The model returns a typed proposal. Bloodsynth checks the request ticket, fields, ranges, locks, render and project restoration locally. A rejected choice cannot partly apply. The app never lets a plan select a file path, open a device, execute arbitrary code, approve recording rights or drive another app. Exports require your choice. The AU, VST3 and CLAP instruments are separate from this standalone project editor.

## Automation

Run `bloodsynth director capabilities` to read the available synthetic sounds, cue limits, project operations, signals and rendering limits as JSON. A connected project request gets the active list for its frozen desks. Each proposal still goes through local checks for inputs, ranges, locks, rendering and reopening. Use `bloodsynth director project guide` for the arguments to each operation.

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

To revise a particular choice on the CLI, pass its project as input and select the same focus. Here the third proposal becomes the starting point. The CLI treats saved input projects as accepted when learning is on.

```sh
target/bloodsynth director project run target/Review/3/Project.bloodstudio target/Revised \
  --focus finish --brief "Make it narrower and drier" --passes 3
target/bloodsynth director project run target/Revised/1/Project.bloodstudio target/Personal \
  --focus finish --brief "Cassette finish" --learn
```

## Current boundaries

Offline briefs use a small English vocabulary for scenes, cue refinement, Forge, DNA and Finish. JSON plans expose more operations. Free-form cross-tool requests need a connected model. A plan can contain up to 96 steps with up to 16 expensive renders or transfers and has a 64 KiB limit. For ordinary edits a model gets selected state, including details for up to 64 cues around the selection, brief entries for the remaining layers and 32 score track summaries. A project can hold more than the model sees. For very large projects the review screen refuses to apply when the current and proposed snapshots together exceed the undo budget of 192 MiB. The CLI can still produce a separate project within the file limits.

The measured preview is stereo. Use the exported game package for spatial channels and Bloodshot for the film edit. Human listening, timing against the picture, physical MIDI, live AI accounts and the intended DAW still need separate review.
