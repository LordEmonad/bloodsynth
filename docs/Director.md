# Director

Start with [scene controls and continuity](Scene-0110.md). For motion, material and recording controls see [performance and sources](Physics-0110.md).

## Direct a sequence

In local mode, type “A UFO picks up a cow, then takes off into space, then scans the cow, then returns to Earth and drops it back off”. Press **Return** and wait for **Take ready**. Press **Space** to play. This creates one editable scene with five actions. **Save layers** keeps the cue sheet. **Use take** transfers the whole scene to Cues.

Separate actions with **then** or **followed by**. A request can contain up to 48 performances and run up to 300 seconds in the long-scene pilot. Try “Boots crunch on gravel then a door shuts then at 12 seconds a dog barks then rain on a roof in 22 seconds”. Give one total duration. Start marks use the scene clock. Leave at least half a second per action and more time for sustained sounds. Without a duration, Director chooses one. Single impacts can leave quiet time after they decay.

Director measures short sections and assembles the results on one clock. The scene can contain more than 16 editable layers. Long takes use more of the audition history memory, so export favorites before generating another. For longer arrangements use [Timeline](Timeline.md). Connected Project Director can use the same [compose operation](Director-operations.md).

## Try several sounds in a row

In **⌘5 Director**, enter a new scene and press **Return** or click **Direct** in local mode. Try “A UFO picking up a cow in a field at night with crickets and other night sounds”. Wait for the selected take and press **Space**. Press **Tab**, type “Boots crunch through gravel” and hit **Return**. Use **[** and **]** to compare takes. **Recall** restores a selected brief for editing. Use **WAV** or **Save layers** to keep a favorite before the oldest takes leave the audition list.

Requests run one at a time. **Compose** explicitly requests the local scene builder. A short object request may return a **Closest recording** when no action recipe fits. This describes a library match, which may omit details. **No new take** means Play still refers to the previous selection. Change the wording or name the action. No local parser can interpret every description.

The spacecraft example is a designed effect. It uses a pitched sweep, changes in stereo position and fades to suggest lifting. It does not determine a real altitude. For more control try “A spaceship hovering in 6 seconds” or “A flying saucer lands in 5 seconds”.

Press **E** in Director to [compare three local designs](Director-060.md). The [critic](Perception-060.md) reviews the rendered signal. Open the [listening lab](Lab-050.md) to compare matched takes anonymously.

See [Direct by listening](Director-040.md) for depth, matched comparisons, reference distance and explanations. [Profiles](Taste-040.md) let you set targets or vote on a pair. Use [Project Director](Masking-040.md) to preserve a foreground sound while editing the background around it.

To work across the whole session, choose **Project AI** in the top bar or press **⌘0** on the instrument. [Project Director](Director-project.md) can measure an existing signal, combine edits across tools, render alternative designs and apply your choice as one session edit. The [recipes](Director-operations.md) cover local automation. For longer manual scores use [Timeline](Timeline.md). The controls below describe the **⌘5** cue editor.

Give Director a sound and a moment to hit. It builds editable layers in Cues, renders them together, measures the stereo print and tries refinements. You choose which take to keep.

## Try an airlock closing

1. Press **⌘5** from the instrument or Shape. Start locally with **“A heavy airlock closing in 4s. Hit at 1.25 seconds.”** The main impact lands at sample 60,000 on the 48 kHz clock.
2. Audition the take. Use **Listen** for a read-only assessment. **Inspect** lets you investigate the print in more detail. Keep an ear on the latch and the end of the release.
3. Select the main impact and lock it. Ask **“Keep the initial impact but make the decay more organic.”** The revision starts from the selected take. Try switching back to the first take before asking for a different direction.
4. Compare A and B. The monitor brings the louder side down to the quieter one when both have measurable loudness and applies listening headroom. The waveforms and printed files keep their actual levels.
5. For a particular sonic target, choose a local WAV with **Reference** and run **Refine**. Recheck the new take in context. A brighter edge might read better on a small speaker and still compete with dialogue.
6. Choose **Use take** to apply the editable sheet to **Cues**. This leaves the Shape patch and original recordings alone. Undo the change in Cues or save the sheet before quitting. See [Cues and the cinema tools](Cinema.md).

Director keeps up to five auditions in memory, including the source. They survive a return to the main instrument. Long A/B pairs can evict older proposals sooner. Reopen Director after a change to the source sheet, Timeline processing or media folder to review against the current source.

Local operation needs no account, model, microphone or internet connection. [ChatGPT, Claude and Fortytwo](Director-providers.md) can propose layers, suggest changes or critique a take using text and measurements. [Sending a draft to an audio model](Director-model.md) is an optional action for a single request. It shares the brief, measurements, an excerpt of the actual mix and, for existing sheets, numbered layer controls. Linked recordings can be audible in that excerpt.

## In the window

**Tab** selects the text field. **Return** directs locally. A quick example fills the field so you can change it first. **Recall** brings back the selected brief. Click **AI models** to connect a provider. Click **Refresh**, select a model with the arrows and choose **Use** for that provider. Read the destination and click **Send to** for each request. The provider button reopens the picker. Choose **Use Local** to go offline. To share audio through a configured audio API, select **Audio model**, then **Use Audio model** and **Send audio** for one request. Return cannot confirm a model request. The **Listen** and **Refine** buttons always work locally. **Cancel** discards the pending result. It cannot recall a request already sent.

**Space** plays or stops. Click or drag in the waveform to choose where to start. **1** and **2** audition the first and final versions. The trace is scaled to each take’s peak. **Review** shows the brief, notes and the scores for attempted edits. Use its page arrows for longer reports.

The meters follow the active A or B mix. White ticks show the other mix. The highlighted interval on the B waveform marks the selected layer. A dot on the interval marks its contact, including the end of a riser. **S** solos the audible part of that layer, **P** toggles Loop, and Space stops a preview. Solo plays the final layer and leaves both mixes and the export untouched. The meters still describe the full mix.

The cue editor measures Timeline effects, automation, masks, mute and solo. A layer solo auditions that strip’s processing independently. Save the studio project to keep the Timeline settings alongside the cue sheet. An editable cue JSON file contains the synthesis controls and fades only.

Review flags include abrupt edges in the first or last 20 ms. Local refinement can add a short fade to an unlocked sustained ambience at the boundary. It preserves the contact and layer duration and respects existing fades, linked recordings and protected layers. Check intentional hard cuts by ear.

**Save layers** or **⌘S** writes the final take as editable Cues JSON without applying it, even when A is selected. Linked WAVs must live beside that file. To resume later, open **Cues** and press **O**. The JSON holds synthesis settings and timing. This JSON omits the brief, comparisons and audition locks. Full `.bloodstudio` projects and their recovery copies can contain the brief, locks, reports and both audition recordings. Review those files before sharing.

**↑** and **↓** select a layer. **L** toggles its lock. **[** and **]** move between takes. **⌘Return** applies the proposal. **⌘Z** undoes an application in this window. **Export WAV** writes the full-level final take even when previewing A. **Cues** and **Mix** use the committed sheet. Escape returns to the window you opened Director from. Changes to the source sheet outside Director start a fresh review.

## Writing directions

See [Directing sound locally](Director-language.md) for more worked examples. Local mode recognizes English phrases and constructs scenes from the built-in sound sources. Start with a subject and add a small number of constraints. Work in separate turns for independent changes. Try doors and mechanisms, footsteps, flybys, creatures, weather, explosions, shattering materials, interface sounds or individual Foley sources.

| Direction | Expected result |
| --- | --- |
| A colossal mechanical creature waking beneath a frozen lake | Low motion before the main contact, followed by moving mechanical and ice layers |
| A 250ms crystal UI notification | A short synthesized cue |
| Flyby from right to left | A mirrored pass |
| Add a glass hit at 100 ms | A new layer with earlier layers protected |
| Make the selected layer 3 dB quieter | A relative gain change |
| Set layer 2 to -11 dB | An absolute gain setting |
| Move layer 2 1 sample earlier | A one-frame nudge on the audio clock |
| Replace layer 2 with Glass | A different source at the same contact |
| Make it wider, darker and heavier | Changes to controls and targets for the measured search |
| Listen and refine to -18 LUFS, ceiling -1.7 dBTP | A loudness goal with a true-peak limit |
| Does the attack need more weight? | A read-only listening report |

**Timing.** `At 750 ms` uses the sheet start as zero. `At sample 37123` specifies an absolute position on the signed 48 kHz timeline. A Riser ends at its contact. Other sounds start there. A contact marks the scheduled event. The loudest sample can fall elsewhere. Moving a scene near an edge can omit supporting events outside the range or trim their tails.

**Protection.** Numbered layers start at 1. Lock important layers before a change. A protected cue retains its identity, source, timing and controls. Unlock it before switching to a take where that layer differs. Other layers may still change the sound around it. When editing the tail, “keep the initial impact” protects the main hit and its lead-in. Exact edits can leave no eligible layers for a later automatic adjustment in that turn.

**Intent.** A question mark or phrasing such as “Can you make it brighter?” requests a critique. Use “Make it brighter” to request an edit. Use “keep layer 2” for an exception. A brief is limited to 3,000 bytes. Local directions use a limited vocabulary and may miss details in long or ambiguous sentences. They cannot load a recording by name, infer a timeline from a movie or synthesize arbitrary dialogue. Bring linked recordings in through Cues.

## Reproduce a session from the terminal

Run these commands from the repository root with a built CLI and fresh output folders. If you have the Mac bundle, the same commands are available through `Bloodsynth.app/Contents/MacOS/Bloodsynth`. This sequence makes three alternatives, measures the second, revises its decay, then uses the first take as a reference for the final balance.

```sh
target/bloodsynth director new "A heavy airlock closing in 4s. Hit at 1.25 seconds." target/Doors --seed 41 --takes 3
target/bloodsynth director listen target/Doors/Take-2/Take.wav
target/bloodsynth director edit target/Doors/Take-2/Cues.json "Keep the initial impact but make the decay more organic" target/Decay --lock contact
target/bloodsynth director refine target/Decay/Cues.json target/SealMaster --lock contact --passes 6 --reference target/Doors/Take-1/Take.wav
target/bloodsynth director listen target/SealMaster/Cues.json
```

| Command | What it does |
| --- | --- |
| `director new BRIEF FOLDER` | Makes a new layered design |
| `director edit SHEET BRIEF FOLDER` | Applies the direction to an editable cue sheet |
| `director refine SHEET FOLDER` | Searches for a better measured balance on the existing sheet |
| `director listen WAV_OR_SHEET` | Prints JSON notes without writing a take |
| `director providers` | Checks account metadata and lists models for connected providers |
| `director connect NAME` | Starts an interactive login in Terminal for `chatgpt`, `claude` or `fortytwo` |

Supply a saved `Cues.json` for edits and refinements. A standalone WAV supports listening and reference measurement. It has no editable cue list. Options follow the positionals.

| Option | Scope and limits |
| --- | --- |
| `--seed N` | Local starting seed, 0–999999995. Default 41. Use the same inputs, seed, build and options to repeat a local design. |
| `--takes N` | 1–5 local takes using consecutive seeds. Multiple takes go in `Take-1`, `Take-2` and so on. Deterministic edits or refinement alone may produce identical results. |
| `--layer N` | Select a one-based layer for wording such as “selected layer”. By default the CLI selects the first. |
| `--lock ID` | Protect an existing cue by the exact `id` in the sheet. Repeat for different IDs. |
| `--passes N` | Up to 96 local refinement trials, default 5 on the CLI. Zero renders and measures the requested draft without automatic refinement. |
| `--taste PROFILE.json` | Use [local preferences](Taste-040.md) for unset goals. A named provider can receive the effective numerical targets when requested. |
| `--reference WAV` | Replace the local search target with measurements from a stereo reference. |
| `--provider NAME` | Use `chatgpt`, `claude` or `fortytwo` for a single take or listening report. Only text leaves the app through this route. |
| `--model-id ID` | Pick an exact model listed by `director providers` for the selected provider. |
| `--model` | Explicitly request a configured audio model for one take or listening report. Cannot be combined with `--provider`. |

Creation, editing and refinement write a report to standard output and a new folder for the result. Questions and help can return a report without creating a take. The CLI refuses existing output folders. Keep the parent folder available and writable.

| File | Contents |
| --- | --- |
| `Original.wav` | The input mix for an edit or refinement. For a new design this is the first rendered draft. |
| `Take.wav` | The selected stereo 48 kHz float32 print, without the A/B monitor gain. |
| `Cues.json` | The final editable sheet. Required sibling WAVs are copied alongside it. Move this folder as a unit. |
| `Review.json` | Goals, lock IDs, listening notes, scores, attempts, accepted trials and measured results. |

## Reading the review

In a take report, `original` describes the source or initial design. `before` describes the draft after the requested direction and any model changes. `after` describes the winning print. Zero accepted trials means the search kept its starting draft. Your requested edit may already have changed the sound between `original` and `before`.

Director measures the entire stereo render. It records integrated loudness in LUFS, true peak in dBTP, sample peak and RMS in dBFS, crest, channel correlation, DC offset, clipped samples and possible clicks. Abrupt intentional attacks can trigger the click detector. Negative correlation deserves a mono check.

| Descriptor | What the measurement emphasizes |
| --- | --- |
| Weight | Low-frequency energy using a 180 Hz low-pass filter |
| Brightness | High-frequency energy using a 3.2 kHz high-pass filter |
| Width | Stereo differences after accounting for channel level imbalance |
| Punch | The strongest peak relative to the nearby signal |
| Tail | The proportion of post-peak energy remaining after 75 ms |

The five descriptors are relative values from 0 to 1. A reference supplies these targets and its loudness, constrained to −32 through −14 LUFS. The reference stays on the machine. Director does not copy its waveform, match exact timbre or transfer its timing. Pick a comparable event and duration. A long ambience makes a poor target for a single click.

The local search can adjust gain, layer balance, color, pan, force and eligible synthetic release lengths. Each candidate is rendered and scored as a complete mix. Lower scores indicate a closer fit under the same goal. A winning trial must improve the score, avoid increasing detected clips or clicks, and stay below the higher of the ceiling and the previous true peak. A score cannot establish artistic quality.

The usual refinement target is −20 LUFS with a −1.6 dBTP ceiling. A direction can change those targets. Ordinary edits can leave loudness unconstrained. Locks, a strong transient, limited headroom or the work budget can prevent a target from being reached. There is no final hidden limiter. Check the actual `after` values and audition in context. For detailed checks use [Analysis](Analysis.md), [Mix](Mix.md) and [Delivery](Delivery.md).

## Practical limits

- One-shot designs span 0.25–20 seconds. The earlier short-sheet tools accept up to 120 seconds and contain up to 512 cues. Individual cues span 128 frames through 30 seconds, with a combined layer budget of 600 seconds. Each cue must overlap the sheet.
- Linked recordings, references and direct WAV listening use supported stereo PCM or IEEE float WAV files up to one minute and 128 MiB each. Audio is converted locally to 48 kHz. A reference must measure above −70 LUFS. Keep linked recordings beside the source sheet. Avoid the reserved filenames `Take.wav` and `Original.wav` for your recordings.
- Long renders, many layers and linked recordings reduce the number of trials. The search can also stop early if no useful change remains. Asking for more passes never guarantees a better result.
- [Named providers](Director-providers.md) receive text and measurements only. A model can propose a new design of 1–16 layers lasting 0.25–12 seconds or suggest changes to up to eight unlocked layers on an existing sheet of up to 64 layers.
- The optional audio model has [separate limits](Director-model.md), including a six-second excerpt and a 64-layer cap for existing sheets. Local measurement still covers the whole render. Start a fresh listening request on the revision to hear it through the model again.
