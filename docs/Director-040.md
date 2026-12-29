# Direct by listening

Start with **⌘5**. Leave the provider off. Ask for “A heavy airlock closing in 4s. Hit at 1.25 seconds.” Set **Depth** to 64 and ask “Make it darker, wider and heavier.” Use **1** and **2** to switch at the same point in the sound. Listen for the pressure release, the main hit and the latch separately. If the hit has lost its edge, lock the impact layer before asking for a second version.

**Critique** shows what Director heard in the render and what it missed. **Trials** explains which edits it kept or rejected. The changes are proposals. **Use take** commits the editable layers. **Listen** measures without changing the sound.

## Seven ways to steer a take

| Goal | Action | What to listen for |
| --- | --- | --- |
| Hear the result | Open [Critique](Listening-040.md) after rendering. | Check the first rise, ringing, stereo balance, mono fold and how much of the effect could vanish on small speakers. |
| Check physical detail | Ask for “less repetitive” or “more believable” and inspect marked contacts. | Compare the expected event and room with the attack and return. Solo a suspicious layer before blaming the material. |
| Try alternatives | Step through Depth with **D**. Compare off, 32 and 64. | Decide whether the best measured change suits the action. Stop if it loses character. |
| Hear a layer in context | Use [Project Director](Masking-040.md) to make the steps clearer in Crossing. | Solo and mix the steps. Check the sound of the rain as each foot lands and lifts. |
| Match a reference | Choose **Reference WAV** and **Refine**. | Use a similar duration. Check how close the envelope, tone and space came. A short dry tap and a long interior will disagree even with similar pitches. |
| Teach preferences | Use [Prefer A or B](Taste-040.md) after a level-matched comparison. | Compare again on a second sound before saving a profile. A vote can move several descriptors. Pin the controls you care about. |
| Challenge the result | Review missed targets, trial reasons and the stop message. Try “Optimize for small speakers” or “Optimize for mono compatibility”. | Check in stereo too. A safer mono fold can cost width. The speaker check is a filter estimate. |

## What changes during search

The CLI defaults to five trials. The window starts at six. Above twelve, or with a detailed reference, a naturalness request, speaker translation or a Project Director search, Director compares up to eight alternatives per round. Each starts from the same best sheet. It renders timeline processing, measures stereo samples and keeps at most one improvement. A maximum of 96 trials, an estimated budget of 900 combined seconds of output and layer work, and three rounds without improvement bound the deeper search. Large linked sources consume the budget quickly. Zero selects the initial plan with search disabled.

The deeper search preserves cue timing, lengths, locked layers, mutes and solo choices. It can change gain, force, color, stereo position, reflections, obstruction and surface movement. It rejects increased clipping, extra clicks and certain peak, DC and mono regressions. For a tonal change without a level target, a draft between −60 and −6 LUFS already within the ceiling stays within 1 LU of its initial level. The guard uses the original draft on every round. A reference also supplies an explicit loudness goal. The distance compares shape and timbre independently of that goal.

Physical checks compare the cue plan with the render. Repeated rises, narrow tonal peaks, missing attacks and short room returns are clues. A naturalness search can use them to choose a better take. A deliberate rhythm can trigger the same clues. There is no guarantee that a low score sounds more plausible, that the source is identifiable, or that two different scores are comparable across briefs.

## Reproduce an experiment

Use new output folders. These commands use the local CLI from the source root.

```sh
b=target/bloodsynth
"$b" director new 'A heavy airlock closing in 4s. Hit at 1.25 seconds.' Seed --seed 41 --passes 0
"$b" director edit Seed/Cues.json 'Make it darker, wider and heavier' Draft --passes 0
"$b" director edit Seed/Cues.json 'Make it darker, wider and heavier' Deep --passes 64
"$b" director refine Seed/Cues.json Match --reference Deep/Take.wav --passes 64
"$b" director listen Match/Take.wav --reference Deep/Take.wav
"$b" director edit Deep/Cues.json 'Optimize for small speakers' Phone --passes 48
```

Keep each Cues.json with its media. Take.wav is the actual result. Original.wav for an edit is the source **before the request**. To hear only the search contribution compare Draft and Deep at matched loudness. Review.json contains the measured targets, trials and judgment. Raw distance runs from 0 to 1. The UI displays it on a 0–100 scale, with zero closest.

## Use the same tools from Project Director

With **⌘0**, choose Cues. Try “Deep refine, darker and wider” locally. With an active profile try “Use my taste”. For a saved session the [Airlock recipe](../fixtures/Director/Airlock.json) creates a new scene, inspects it, searches it and inspects the result. The three original project-level refinement passes and the cue search budget are separate.

```sh
"$b" project example Glasshouse.bloodstudio
"$b" director project run Glasshouse.bloodstudio Proposal --plan fixtures/Director/Airlock.json --bounce
"$b" project check Proposal/1/Project.bloodstudio
"$b" director project run Glasshouse.bloodstudio Repeat --plan Proposal/1/Plan.json
cmp Proposal/1/Preview.wav Repeat/1/Preview.wav
```

A named provider can call the [same operations](Director-operations.md) by proposing a plan. With a second review round it can read the measurements, identify a tradeoff and keep or revise the proposal. Try “Search 32 variations against my enabled taste, inspect the result and tell me what still falls short.” Enable target sharing for that send. A named account receives text and measurements. Only an explicitly configured audio-model route sends a WAV excerpt. The app performs the measurements, renders and permission checks locally. A provider cannot open arbitrary paths or choose a profile file. See [provider setup](Director-providers.md), [preferences](Taste-040.md) and [the build report](Build-19.md).
