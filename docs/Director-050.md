# Explore with Director

Try **⌘5 → E**. Choose **Mechanism** and **Cinematic**. Use the example airlock and press **Return**. Leave the account picker off. The worker renders six sketches, chooses one in each of three arrangements and refines those choices locally. **Depth** sets a maximum per finalist. No accepted changes is a valid outcome.

Compare the pressure release, the spring catch and the ratchet with **[** and **]**. Space plays the selected take. **1** and **2** switch between its draft and revised sound. Read **Critique** for timing, weak spots and the ranking. **Trials** reports individual changes. **Use take** applies the selected layers to Cues. **⌘Z** undoes the change. Save a project to keep the layers and recent takes. The review shelf holds up to five takes within its audio budget, so save important versions before making more.

For your own design, enter the brief in Director before opening Explore. Click **Use my brief** if an example is showing. Left and right change families. Up and down change styles. New designs require unlocked layers. For a revision, close Explore and use the regular Director field with a specific instruction such as “Reduce the tail” or “Keep the first hit and darken the rest.”

## Direct the performance

| Family | Example | Compare |
| --- | --- | --- |
| Impact | Glass shattering on concrete in 3 seconds. Hit at 0.8 seconds. | Initial crack, body resonance and a cascade of smaller breaks |
| Footsteps | Fast boots on wet boards moving right to left in 4 seconds. | Close sole, a heavy landing with clothing detail and a passing figure |
| Mechanism | Heavy steel airlock closing in 4 seconds. Hit at 1.25 seconds. | Release, buildup and timing of secondary latches |
| Weather | Lightning above rain on a tin roof in 5 seconds. Hit at 2 seconds. | Exposure to wind, shelter and the direction of the next front |
| Creature | A massive creature roaring in a cavern for 4 seconds. Hit at 0.9 seconds. | Intake, chest resonance and an answering voice |

**Realistic** favors the source and room. **Cinematic** adds weight, anticipation or width. **Horror** changes pitch and tension around the contact. **Sci-fi** introduces a moving tonal layer. **Game** aims for a clear cue with a short release. **Minimal** limits the layer count. A particular event can fit more than one style. A contact can be specified in integer samples at 48 kHz. The time refers to the event. Sound propagation, a breath, the loudest peak and a reverberant return can land elsewhere.

Each arrangement has its own editable cues. Read [Five physical voices](Physics-050.md) for what the models approximate. The brief parser recognizes a bounded English vocabulary. Use simple instructions with a 0.25–20 s span. Check that it picked up the right object and surface. Direction and timing are most predictable with a single main event.

## Hear why one version placed first

Director measures actual stereo renders. The comparison accounts for target levels and tone, [short and long changes](Critic-050.md), technical risks, the requested role and optional similarity to a reference. A small number means less error against those constraints. Compare scores within one brief only. A reference can also pull the design away from your initial intention. The score cannot tell whether an audience will believe a source.

Watch for a level change that hides little difference in timbre. Check an exposed hit in the full mix. Use the [blind lab](Lab-050.md) for an independent comparison. Open **⌘5 → E → B** and choose **Listen/Ballot.txt**. The lab stores votes locally. You can create separate preference targets for each family, inspect them and choose which target to use. Nobody votes automatically. No training service is needed.

## Work in a project

Open **⌘0**. On a disposable copy, try “Explore a cinematic airlock closing in 4 seconds. Hit at 1.25 seconds.” Use **Open plan** for **PressureLock.json** or **Silence.json** in the bundled Director examples. PressureLock keeps the three takes available and selects the highest ranked one. Silence builds a gate in rain. It tries three progressively deeper dips on the bed, measures the mix just before and after the gate, and keeps a useful change as editable Timeline regions.

On an existing scene select Cues and the background layer, then ask “Make space before the gate”. Use the foreground layer's name if other events compete. For precise control use the indices in [Project Director recipes](Director-operations.md). The bed needs 200 ms before the contact and room for three spectral regions. Keep masked edits separate from master gain changes when comparing.

## Reproduce a search

Choose unused output folders.

```sh
b="$HOME/Applications/Bloodsynth.app/Contents/MacOS/Bloodsynth"
"$b" director explore "A heavy steel airlock closing in 4 seconds. Hit at 1.25 seconds." Door \
    --family machine --intent cinematic --seed 41 --passes 8
"$b" director listen Door/Take-1/Take.wav --family machine --intent cinematic
"$b" director project run Scene.bloodstudio Gate --focus cues --only-layer 0 \
    --brief "Make space before the gate"
```

The family names are `impact`, `steps`, `machine`, `weather`, `creature`. Intent names are `realistic`, `cinematic`, `horror`, `sci-fi`, `game`, `minimal`. Inspect **Take-1** through **Take-3**, including **Review.json** with the sketch scores. Use `--reference` with a WAV or `--bank` with a saved family bank. Keep **Cues.json** with the print.

## Optional connected review

Explore itself runs locally. A [named provider](Director-providers.md) in Project Director can request the same local search, select an alternative, inspect a signal and ask for a contrast change. The Mac validates locks, renders each proposal and returns numerical evidence to the review round. With an account already connected, the following example sends a brief and project measurements to that account. Use a disposable project.

```sh
"$b" director project run Scene.bloodstudio Review --provider chatgpt --rounds 2 \
    --focus cues --passes 0 --brief "Explore a new cinematic steel airlock closing in 4 seconds. Hit at 1.25 seconds. Use director.explore and inspect.critic. Review the result and identify the biggest tradeoff."
"$b" director project run Scene.bloodstudio Replay --focus cues --passes 0 --plan Review/1/Plan.json
```

Here `--passes 0` disables extra project-level mastering. The exploration step has its own trial budget. An explicit `--bank FILE --family machine` supplies numerical preferences. An explicit `--lab FOLDER` can share completed aggregate counts with a named provider. No individual ballots, private key, source audio or filenames are needed for this route. The separate audio-model route has different disclosure rules. Read [the lab guide](Lab-050.md) before sharing results.

See the [30-brief comparison](Trials-050.md) and [build checks](Build-20.md) for known limits.
