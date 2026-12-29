# Designing with physical actions

Start dry with **Native** interaction, a single World layer, and a fixed seed. Give the event enough space to finish. Compare the two actions at similar loudness, then add the microphone perspective, motion and room. A change in the source should still be audible with the room off.

Each action selects an event model in the [shared sound package](../sound/README.md). The names below are the exact values of `Cue.sound`. They follow [the five physical voices from 0.5](Physics-050.md) in the catalog. No additional field is required. When exchanging new scenes, both applications need a version that knows these names.

| IDs and actions | Listening exercise | What drives the difference |
| --- | --- | --- |
| 73 **Stress crack**, 74 **Shatter** | Try a pane for 1.6 s with force 0.8. Listen to the space after the first break. Then try dry boards. | The load releases through successive breaks as the tension falls. Stress crack leaves a piece attached. Shatter launches separate fragments whose size affects pitch and whose height, velocity and rebound set the later impacts. Wetness damps the plate and reduces rebound. |
| 75 **Walk**, 76 **Run** | Set pitch 0.47 and use 4 s of boards, then gravel. Listen for the weight transfer and release. | Pitch controls pace within each gait. Running shortens the stance and loads the forefoot sooner. Alternating balance, the initial change of speed and small slips perturb the timing. Evolution changes the effort over several steps. Wetness adds a thin film. A water surface allows a larger splash. |
| 77 **Gate open**, 78 **Gate close** | Try steel for 1.5 s and compare scale 0.3 with 0.85. Place the opening at the release and the closing at the impact. | An opening starts with the catch and a spring delay. Motion builds strain until the bearing slips. As the mechanism moves, successive teeth excite the housing. Closing begins at contact and lets the spring, bolt and short chatter settle. Wetness lubricates the moving parts. |
| 79 **Drizzle**, 80 **Downpour** | Compare 6 s of tin with boards. Increase force, then wetness. | A moving pressure front drives the background, drop arrivals and runoff. Radius affects impact energy and spray. The weather over the preceding 1.5 s influences accumulated surface water. A wet surface shortens the panel resonance and feeds drainage. |
| 81 **Throat growl**, 82 **Roar**, 83 **Howl** | Try a 2.6 s call at pitch 0.4 and scale 0.62. Compare its first and last thirds. | A growl interrupts and reopens the throat. A roar spends more of its breath in the early lunge. A howl rounds the opening, rises into a sustained pitch and then falls. Scale shifts the tract and chest resonances, color changes the opening and roughness affects the vibrating folds. Long calls take fresh breaths. |

## Working limits

- These are procedural approximations. A seed repeats a performance. It does not identify an animal, reconstruct a specific hinge or infer the construction of a building. The input controls are relative.
- Successive phases share state inside each action. Separate cues have independent state. For a second fracture or another door movement, place a new event. A gait of 320 ms or less produces a single contact.
- A separate **Glass ring** can mask the brief split and make a crack sound like a tap. Solo the break first. Wet boards can still sound hollow. Tin can have a pitched patter, deep throats can sound mechanical and a high howl can resemble a whistle. Check the intended perspective against a real reference.
- Set **Native** to hear the action alone. A specific interaction adds another contact response. A valid linked recording at full blend replaces the source. The generated dry clock follows the original seed, span and offset across cuts. Fades, travel, room state and subsequent processing can change the result of cutting a wet render.

## Repeating the engine checks

Use an unused scratch directory and the source build. The example prints an unmastered render.

```sh
b=target/bloodsynth
mkdir -p target/ActionReview.noindex
"$b" foley world Shatter 2 > target/ActionReview.noindex/Shatter.json
"$b" foley check target/ActionReview.noindex/Shatter.json
"$b" foley print target/ActionReview.noindex/Shatter.json target/ActionReview.noindex/Shatter.wav
blood test sound --engine native --release
"$b" foley quality 41 > target/ActionReview.noindex/Checks.json
```

In an isolated sound-package comparison with the earlier scene planner, the 71 earlier generated voices and eight scene examples matched the preceding WAV hashes at seeds 41 and 151. All 90 cases repeated exactly at each seed. Hearth kept its seed 151 transient warning. The 21 native sound tests passed in both debug and release. Tests include offsets inside later breaths, extreme controls, signed placement, recording substitution and differences in the timing of each action. The hash checks establish repeatability. Listening remains necessary.
