# Five physical voices

Start with one layer. In **Cues** choose a World voice and set the interaction to **Native**. Keep the seed fixed while changing one control at a time. Compare at matched loudness. Start with the room off to hear the source, then place it in the final space.

Each voice renders offline in the shared Bloodsynth and Bloodshot sound package. These are reduced physical models with designed parameters. Scale, pitch and force do not correspond to measured kilograms, lengths or newtons. A convincing result depends on the event, timing, perspective and mix.

## Listen for cause and effect

| Voice | Try | What changes |
| --- | --- | --- |
| **Fracture** | Start with 1.6 s. Compare Stone, Glass and Boards. Raise force from 0.3 to 0.85. | An impact excites five damped modes. Mass and speed set the energy available to the break. Shards vary in size, height, upward velocity and lateral position. The flight time and surface restitution govern each landing and rebound. Roughness increases fragment count and debris. Water shortens the ring. |
| **Footfall** | Use 3.5 s with Boards, then Gravel. Set pitch to 0.2 for slow steps or 0.9 for a run. | Each foot swings forward and loads the floor through heel and forefoot. The sole rolls and slips, then the toe lifts. Alternating weight, small timing changes, fabric, loose grains and spray vary with each stance. On wood the heel and ball flex the plank and joist. Slipping boards creak as the weight shifts. Wetness shortens the wood resonances and adds scattered droplets. Scale affects contact frequency and body mass. Pitch controls cadence. A cue up to 320 ms plays one step. |
| **Mechanism** | Anchor the closure at picture contact. Compare steel at scale 0.25 and 0.85. Give it at least a second. | A housing strike drives connected resonances. An internal bolt returns on a spring. Mass affects the delay before recapture. Rough parts chatter through the stroke, a toggle seats and pressure escapes. For a door, add any approach, hinge or drive before the anchor. |
| **Squall** | Give it 5 seconds or more. Start dry, then raise wetness to 0.8. Switch the surface from stone to a pane. | A common pressure front drives gusts across both channels. Different air streams, a resonant cavity, rain wash and drops follow that front. Wetness governs precipitation. Pitch and scale affect the wind resonance. With the layer selected, **⇧L** starts a continuous audition. |
| **Vocal tract** | Start with 2.3 seconds, pitch 0.28, scale 0.72 and roughness 0.65. Compare with a smaller, smoother call. | Exhaled pressure drives irregular closures, a secondary fold rhythm and turbulent airflow. Four moving resonances follow jaw and tongue motion. Pitch steers the fundamental and scale shifts the resonances of the tract and chest. Roughness increases instability. Evolution shapes the inflection. Long cues take fresh breaths. |

New voices use stable IDs 68 through 72. The IDs and render paths for earlier voices remain available. Use a current build in both apps when sharing an editable scene with these voices.

## Layers and timing

- A single **Fracture** or **Mechanism** plays one event and decays. A longer cue leaves room for secondary impacts and the acoustic return. Add another cue for a second event.
- **Native** uses the voice's own contact process. A specific interaction such as **Bounce** or **Footsteps** adds another contact process. A second gait can sound like two walkers.
- A linked World recording follows the same blend controls as earlier voices. With blend at one, the recording replaces the generated source. Inserted recordings require a valid recording bank. Preserve linked files with the sheet.
- Distance, travel, obstruction, early reflections and late reverberation follow the source. Dry events retain their original offsets across Timeline pages. Motion, effects, fades and room state have their own processing and overlap rules. A cropped wet clip can differ from the same interval of the full render.
- The models use plausible event relationships and material-dependent decay. They cannot infer the actual mass, building geometry, speaker response or species from an arbitrary recording. Steps can still sound regular, the housing can dominate a latch, and the deepest calls can sound motor-like. Solo the layer first and try a different articulation or material before adding gain.

## Reproduce a source check

Use a new folder name on each run. These commands use the source build and require no model, network access or microphone.

```sh
b=target/bloodsynth
mkdir Physical
"$b" foley world Mechanism 2 > Physical/Closure.json
"$b" foley check Physical/Closure.json
"$b" foley print Physical/Closure.json Physical/Closure.wav
"$b" foley quality 41 > Physical/Checks.json
```

The **foley quality** sweep measures raw unmastered examples. In an isolated engine comparison at seeds 41 and 151, all 148 older voice and scene WAV hashes matched build 19 with its original scene planner retained. The ten new examples rendered identically on repetition without detected clips or abrupt steps. Hearth retained the existing seed 151 transient warning. These checks establish reproducibility only.

Seven new native tests cover signed timing and stereo travel, dry seeks across all five voices, a second exhale, recording substitution, material and pace changes, late contacts, and extreme control values. The [blind listening guide](Lab-050.md) describes how to collect real listener preferences.
