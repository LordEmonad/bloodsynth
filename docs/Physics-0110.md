# Director 0.11 · Motion, contact and source choice

In Director, turn the provider off and describe an action. In Cues, compare the lead recording with its supporting sounds. Soloing one layer is especially useful when a sharp attack, an extra hit or an embedded room sound changes the apparent performance.

| Try a comparison | Listen for |
| --- | --- |
| A 250 g wrench falls 95 cm onto oak. Change oak to a folded blanket. | One impact with a shorter metallic response on the soft landing. |
| Six heel clicks on tile at 118 bpm. Change heels to work boots. | A change in the first contact, transfer of weight and later scuff. |
| A van passes left to right at 7 m/s, 4 m away, in 6 seconds. Change only 7 to 16. | Faster movement through the centre, with the same closest range. |
| A helicopter passes overhead. Change the flight to hovering. | Aircraft and rotor wash share a path. Hovering keeps them stationary. |
| Gentle rain on canvas. Change canvas to tin or a window. | The local surface changes over the longer rain performance. |
| A puppy barks three times. Compare a bigger dog. | Pitch, recording and pressure vary. Inspect each call separately. |

## Quantities

| Meaning | Accepted range | Useful wording |
| --- | --- | --- |
| Mass | 1 g to 1,000 kg | 250 g, 2 kg, 6 lb |
| Release height | 1 cm to 30 m | dropped from 90 cm, falls 5 ft |
| Listener range | 1 to 200 m | 7 m away, at 12 metres |
| Thunder range | 1 to 3,800 m | thunder 1.6 km away |
| Travel speed | Above zero through 120 m/s | 5 m/s, 18 km/h, 20 mph |
| Step cadence | 30 to 300 bpm | six steps at 110 bpm |
| Shaft speed | 1 to 30,000 rpm | a motor under load at 840 rpm |
| Count | Up to 12 per action, up to four complete press cycles | three strikes, barks twice, clicks eleven times |

Use decimals without thousands separators. For example, write `1200 rpm`. Specify a duration long enough for the action and its release. The step scheduler fits contacts to a deadline, so a short interval can compress a requested cadence. A fading rebound can run out of energy before the stated count. A rapid sequence can contain several distinct cues that blend into one audible event.

The [quantity parser](../studio/physics11.blood) assigns each measurement a role. The [contact clocks](../studio/kinetic10.blood) use gravity of 9.81 m/s² and estimated material coefficients. At a fixed height, increasing mass changes the excitation and tuning. Increasing height changes time of flight and first-contact velocity. Gravity alone gives the same flight time to different masses. A shaft clock reduces rapid rotation to a manageable number of audible accents. Motor pitch stays within a musical and mechanical design range. It is an approximation of the requested speed.

## What travels

A [straight trajectory](../sound/motion.blood) specifies an offset along the path, speed and closest distance. The renderer solves the difference between emission time and arrival time at 343 m/s, varies the sample read rate, and changes ear delay and head shadow. The nearest position on the geometric path and the loudest recorded sample can occur at different times. An environmental reflection can follow both. Short separate contacts use a local distance and pitch estimate. Tags indicating an existing recorded pass can suppress the added Doppler shift. A door transition can progressively change obstruction.

The geometry is a design estimate. It cannot identify every room or passing vehicle already present in a source. Long scenes retain overlapping editable windows. Successive recordings can still have different texture and direction. Rapid approaches can use up a recording before the end of a window.

## Additional sounds

Search **Models** for `gesture`, a label or a key. Each name below follows the `gesture.` prefix. For example, `gesture.heel-click` selects a complete single heel and toe contact. Vary the seed to change a performance. These 25 choices come from native synthesis. No new recordings or outside downloads are needed.

| Family | Keys |
| --- | --- |
| Impact | `bronze-bell`, `steel-shell`, `oak-block`, `glass-rim`, `padded-drop` |
| Steps | `heel-click`, `work-boot`, `bare-foot`, `paw-pad`, `hoof-clop` |
| Machine | `diesel-idle`, `motor-run`, `rotor-wash`, `winch-load`, `engine-rundown` |
| Weather | `rain-on-tin`, `rain-on-canvas`, `window-rain`, `leaf-drizzle`, `hailstones` |
| Creature | `owl-hoot`, `bullfrog`, `canine-chuff`, `lamb-bleat`, `insect-trill` |

[Impacts and feet](../sound/gestures.blood) combine damped modes, contact noise, pressure and offset secondary contacts. [Machines, weather and animal gestures](../sound/gesture_lanes.blood) use rotating pulse trains, independently placed droplets and modulated breath or wing excitation. The creature models are intended as support for recorded calls. Variations of a generated key share one physical model. They do not add independent examples of a recorded animal or device.

## Automatic source review

Director keeps [metadata and profiles](../studio/compose9_sources.blood) for a scene and adjusts relevance for each performer. Changes to the permitted sources can require a new selection. A [bounded audition](../studio/bank11.blood) compares up to three excerpts for an isolated contact, measuring the attack, extra pulses, usable width and peak timing. Multiple hits can draw different excerpts from the same take. A sparse bank can still repeat a cut. Newly composed field voices have a 16 Hz high-pass filter to reduce offset in short slices. Saved cue controls preserve that choice on replay.

Use `CC0 only` to limit Director’s automatic field choices by archived rights metadata. A cut inherits its parent’s license. Retain the credits attached to a take that uses attribution-required sources. Archive tags can be incomplete. Individual requests still require listening, particularly for background speech, incompatible machinery and recordings with more than one hit. Automatic selection omits known spoken slates while preserving manual key access for existing projects.

The [shared API](../sound/README.md#motion-and-gestures-in-011) is common to both hosts. The [motion](../sound/motion_tests.blood), [gesture](../sound/gesture_tests.blood) and [Director](../studio/physics11_tests.blood) tests cover propagation, seeded rendering, timing, constrained counts and saved cue controls. These checks measure implementation behavior. They cannot establish listener recognition or preference.
