# Directing sound locally

Start with what moves, what it touches and when the audience should feel it. Follow up with one change per turn. These examples use the offline Blood engine and a fresh output directory for each step.

```sh
target/bloodsynth director new "A colossal mechanical creature waking under a frozen lake" target/Lake --seed 41 --takes 3
target/bloodsynth director listen target/Lake/Take-1/Take.wav
target/bloodsynth director edit target/Lake/Take-1/Cues.json "Keep the initial impact but make the decay more organic" target/Breath
target/bloodsynth director refine target/Breath/Cues.json target/Final --lock contact --passes 6
```

Compare `Original.wav` with `Take.wav`. On creation the original is the first render of the plan. On later turns it is the input sheet. `Review.json` records the measurements and listening passes. `Cues.json` contains the editable take. Use this file as input for the next revision. A WAV alone supports measurement. The local engine cannot infer the original layers from that recording.

## Start a scene

Local mode matches English words and phrases to hand-authored sequences of Foley gestures. The creature starts with sub pressure. Water adds a swell, metal adds mechanism sounds and ice adds fractures. A different seed changes physical details while preserving the contact clock. A complex description can contain words the engine ignores. Check the cue sheet before committing to a cut.

| Try this brief | What to listen for |
| --- | --- |
| A heavy airlock closing in 4s. Hit at 1.25 seconds. | Suction leading to contact, then the mechanism catching |
| A wooden door opening | Timber, release and friction |
| Soft distant footfalls in snow | Repeated, alternating contacts with softened edges |
| A 250ms crystal UI notification | Short attack and tonal detail |
| A glass bottle shattering | A hit followed by fragments bouncing further apart |
| A bright laser | Sweep, flash and falling pitch |
| A spaceship flyby from right to left | Approach, engine and trailing air |
| A thunderstorm | A rising rain bed under the impact, bass and reflections |
| A realistic hard rain in a thunderstorm | Driving rain close to the listener over a diffuse rain bed |
| A cathedral thunderstorm with a lightning strike at exactly 12 seconds | The approaching storm, wind through broken windows, a lightning strike and a tower bell on the same contact |
| A steel plate hitting a concrete floor | Two separate surface responses and a rebound |
| Fabric rubbing against wood | Friction over a damped wood contact |
| A river | Turbulent flow punctuated by liquid resonances |
| Distant thunder | A dry thunderclap and low rolls |
| Barely hear the rain | A quieter bed with individual drops |
| A fireplace | Crackle across a wider noise bed |
| A cathedral collapsing underwater | Foundation under stress, a moving bell, glass, masonry and trapped air escaping |
| A steel bridge collapsing in a thunderstorm | Beams buckling in the rain and steel striking steel |
| A wooden pier falling apart | Timbers giving way across the stereo field |
| A turbine failing in a factory | Two rotors spin up before a bearing seizes and a valve vents |
| A blizzard | Crosswinds, a whistling gust and blowing snow |
| A leviathan bellowing under the sea | A changing throat resonance and a distant answer |

Use `target/bloodsynth foley list` for individual sounds. Local directions can name 66 synthetic voices. The 13 [World voices](World.md) can also blend in one linked recording. Use a [Foley sheet](Cinema.md) for a recorded `Sample` or a two-recording `Kit impact`. Director copies linked WAVs into a successful CLI take so the sheet can be replayed independently.

## Time a collapse to picture

```sh
target/bloodsynth director new "A cathedral collapsing underwater" target/Nave --seed 41 --passes 6
target/bloodsynth director edit target/Nave/Cues.json "Make the rubble 3 dB quieter" target/Nave-Soft
target/bloodsynth director edit target/Nave-Soft/Cues.json "Remove the bubbles" target/Nave-Dry
```

The unscaled cathedral lasts 7.6 seconds. The tower rings before the roof gives way at sample 118,560. For a different sync point, try “A cathedral collapsing underwater over 8 seconds. Hit at sample 133337.” Use **right to left** to reverse the stereo staging. Replace the cathedral with a bridge and specify stone, wood or steel to change what breaks. Omitting the water removes the currents and air pockets and restores brighter materials. A revision that removes bubbles alone preserves the rest of the underwater cues.

**Masonry** scatters short resonant strikes. **Bubble plume** generates rising chirps. Force controls density on both, and the seed changes timing inside the layer. **Stress** models a support slipping repeatedly under load. **Vault echo** is a separately timed, diffuse strike with four coupled delay lines. It has its own excitation and does not process adjacent layers. **Turbine** links the shaft to the fan and gear teeth. **Gale** moves two resonances through filtered noise. **Bellow** uses two vibrating folds and moving resonances. All seven are generated locally from the cue controls. The scenes are stylized effects with a fixed sequence of events.

## Revise a sound

After creating “Hard rain in a thunderstorm,” try “Make the rain 3 dB quieter.” This targets both Rainfall and Driving rain when present. Name either voice explicitly for a narrower change. A request for rain on a dry sheet leaves the sheet alone. “Turn the thunder down” targets the Rumble layers. Use a numbered layer for an individual roll or impact.

Use **layer 1** for the first row of the sheet. The selected layer can also be specified with `--layer 1`. Use `--lock contact` or another exact cue ID to protect a layer for that turn. Repeat the flag for additional layers. New local scenes name their primary sync point `contact`.

| Say | Change |
| --- | --- |
| Make it wider, darker and heavier | Adjust the whole sheet and give the measuring pass directional targets |
| Keep the initial impact but make the decay more organic | Protect the lead-in and main hit while changing the subsequent layers |
| Make the selected layer 3 dB quieter | Subtract 3 dB from one layer |
| Set layer 2 to -11 dB | Set absolute gain |
| Set layer 2 distance to 18 meters | Soften and darken a distant source while retaining its contact |
| Put layer 2 behind a wall | Set obstruction to 0.82 |
| Set layer 2 obstruction to 0.3 | Partially block direct sound |
| Set layer 4 room to 0.8 | Add reflections within the layer |
| Blend the selected layer with Steel plate | Reuse a single linked recording and mix it with a generated strike |
| Set layer 1 blend to 0.35 | Adjust a linked World voice to 35% recording |
| Move layer 2 1 sample earlier | Shift one contact by one sample |
| Pan layer 4 left | Move one layer left in the stereo field |
| Lower layer 3 by 6 semitones | Lower the normalized pitch control, with audible results depending on the voice |
| Replace layer 2 with glass | Change the voice and clear that row's sample links while retaining its ID and time |
| Add a glass hit at 100 ms | Add a layer 100 ms after the sheet starts |
| Remove layer 4 | Leave every other row intact |
| Another take | Vary character and physical details with a new seed |
| Listen and refine to -18 LUFS, ceiling -1.7 dBTP | Ask for measured revisions against a loudness and true-peak goal |
| What could be improved? | Request listening notes without a new take |

Exact edits such as gain, timing and replacement lock the revised sheet during automatic refinement. On a creative edit the ear can adjust the affected layers. A goal such as “darker” sets an upper bound on brightness so the goal itself adds no penalty for an already dark print. A target is an objective. Read the measured result to see how close the take came. Use `--passes 0` for the raw plan and up to 96 trials for measured refinement.

## Timing and limits

- New scenes last 0.25 to 20 seconds. A duration on a layer edit sets that layer's length and leaves the sheet range alone.
- The clock runs at 48 kHz. `At 1.25 seconds` means 60,000 samples after the sheet starts. `At sample 37123` is an absolute timeline coordinate. Signed sample coordinates also work when editing a sheet with a negative start.
- A Riser ends at its anchor. Other voices start there. Moving a new scene's main contact to the edge can trim or omit surrounding layers.
- Use `--takes 1` through `--takes 5` for local alternatives. Each gets the next seed. A request in prose for several variations still produces one plan per seed.
- Keep briefs within 3,000 bytes. Questions are read-only. Use an imperative for changes. If the planner cannot match the request, try a named sound, layer or measurement. The local planner has a finite vocabulary and does not execute instructions embedded in the brief.
- Local analysis measures the actual stereo render. Artistic judgment stays with the listener. For an unfamiliar subject, try “Design a twisting aurora” with a [connected text model](Director-providers.md) and no locks. Named accounts receive text and measurements. Only the [audio model](Director-model.md) can receive a WAV excerpt.
