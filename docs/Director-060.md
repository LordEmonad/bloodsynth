# Directing a performance

Start in **⌘5 → E** with the provider off. In Director, try “A wounded creature cautiously emerges from the darkness, growls, then suddenly attacks in a tunnel in 6 seconds. Hit at 1.1 seconds.” Choose **Creature → Realistic** and use your brief. Press **Return**. Compare the three takes with **[** and **]**. Listen to the change in effort, the moment of space before the rush, and the breathing after the attack. Open Critique and compare its objections with what you hear.

Use a disposable session when trying the project recipes [Wounded](../fixtures/Director/Wounded.json) and [RainGate](../fixtures/Director/RainGate.json). Each replaces Cues in a proposal. Check the layers and preview before applying. Keep the original project.

## Shape the performance

| Family | Try directing | Listen for |
| --- | --- | --- |
| Impact | A pane cracks then shatters | One stressed break followed by many fragments |
| Footsteps | Boots walk on gravel then run from left to right | A change in gait during one crossing |
| Mechanism | A gate opens then slams shut | Pressure release, hinges and a final catch |
| Weather | Drizzle then a gust then a downpour then lightning | Overlapping air and rain under the strike |
| Creature | A wounded beast growls then roars then howls | Effort, breath and changes of register |

The [11 new action voices](Physics-060.md) are shared with Bloodshot. Use **then** for up to five recognized actions. One hit time anchors the first action. Later phases divide the remaining time evenly. Leave at least 125 ms per phase, preferably much more. In the six-second example the growl starts at 1.10 s, the roar at 3.55 s. Supporting layers can anticipate a marker. Adjust timing in Cues to match picture.

Director uses a vocabulary of actions, materials, places and modifiers. It interprets an attack as a roar with a rush and landing. A word outside that vocabulary can be missed or fall back to the family's default. This approach cannot infer an arbitrary story, species or emotion. Check the resulting sources. It does not simulate speech.

## Decide how far to search

Press **D** in Explore for Quick (6 sketches), Studio (24) or Deep (108). Each compares three arrangements. Longer searches can remove layers, change the order of supporting events, leave space or add another physical gesture. They preserve the first contact. Invalid sketches are skipped. Each arrangement sends its strongest valid sketch to refinement. The existing pass count sets a separate upper bound on edits per finalist. A longer search may keep the same result.

The seven [local reviewers](Perception-060.md) measure each render. They can recommend revision. Project Director refuses automatic selection of a rejected pick. In Explore, listen to held takes before deciding what to change. Delivery is scored separately. Quiet-window discontinuities, levels and boundaries affect selection. Director may soften a release, change the sole or rebalance a storm, then measure again. No hidden mastering is applied. Always run Analyze on the print you plan to deliver.

## Reuse space, sound and taste

- **S** loads a [room JSON](Environment-060.md). Room dimensions, absorption, obstruction and a doorway affect the direct path, early returns and late field. An explicitly loaded room follows this project when saved. Brief-derived rooms follow the individual takes. Edit the return layers in Cues.
- **F** fits a local WAV up to 60 seconds. It estimates modes, timing, decay, noise and width. The first sketches remain controls. Subsequent sketches can fit the reference. The recording stays local. The loaded fit is temporary. Keep the original recording separately.
- **M** loads [creative memory](Perception-060.md) for a single family and style. The project stores numerical targets. The choice history stays in the separate file. Select the same control again to detach a setting. Save a new project copy to keep changes.
- **B** opens a [blind pack](Lab-050.md). A ranked take is never counted as a vote. Training the older family bank and setting a creative memory are separate actions.

## Reproduce a take offline

Use a new working folder with a local example named Reference.wav. Each output folder and preference file should be new.

```sh
b="$HOME/Applications/Bloodsynth.app/Contents/MacOS/Bloodsynth"
"$b" director space "A narrow tunnel with an open doorway" > Tunnel.json
"$b" director capture Reference.wav > Features.json
"$b" director memory set creature realistic texture 0.62 Creature.json
"$b" director explore "A wounded creature growls then attacks in 6 seconds. Hit at 1.1 seconds." Picks \
  --family creature --intent realistic --space Tunnel.json --fit Reference.wav \
  --memory Creature.json --depth studio --seed 41 --passes 8
"$b" analyze Picks/Take-1/Take.wav
```

In each take, compare Original.wav and Take.wav. The original is the selected sketch before local refinement. Cues.json contains editable sources. Review.json includes the phase times, rankings, edits, warnings, room, estimated recording distance and reviewer evidence. The lower score is preferable within one request. Scores between different briefs do not measure artistic merit.

## Connected review

Use **Project Director** for the full [operation set](Director-operations.md). The model can request the same local search, choose a ranked take, inspect resonance, review the stereo signal, and propose another edit. The ordinary cue-level provider has a smaller set of controls. A text provider receives project descriptions and measurements. Explicitly attached numerical settings may be shared. Audio-model mode has its own audio permission. Use synthetic projects to test providers.

```sh
"$b" director project run Example.bloodstudio Proposal --focus cues --provider chatgpt \
  --depth studio --space Tunnel.json --fingerprint Features.json --memory Creature.json \
  --rounds 2 --passes 0 --brief "Use director.explore for a new realistic creature growling then roaring in 5 seconds. Inspect the council and resonance of cues. Review the phase times."
"$b" director project run Example.bloodstudio LocalReplay --focus cues --plan Proposal/1/Plan.json --passes 0
```

Only the first command needs a connected account. The plan records the resolved settings, including a numeric fingerprint when matching a project signal. A replay needs the same base project. The output remains a proposal. Check [the trials](Trials-060.md) and [build report](Build-21.md) for the distinction between measured delivery, listening observations and untested human preference.
