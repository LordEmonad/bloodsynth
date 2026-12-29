# Director 0.10 · Timing physical actions

For the current controls, bounds and examples see [motion, contact and source choice](Physics-0110.md) and [scene timing](Scene-0110.md).

Use **⌘5 → Compose** with the provider turned off. These examples exercise the local scheduler. Change one detail per take and compare at the same playback level. In **Cues**, solo the leading recording and the supporting layers separately. This makes unwanted extra contacts in a recording easier to hear.

| Try this brief | What to check |
| --- | --- |
| A 50 g steel bolt dropped 80 cm onto oak bounces in 3 seconds | Change oak to a rug. Look for a much shorter sequence and a softer ring. |
| A rubber ball tumbles down wooden stairs in 4 seconds | Compare with a flat floor. Each lower tread adds falling distance. |
| A crate slides across rough concrete in 3 seconds | Change concrete to ice. The skid should last longer. |
| Six boots accelerating from gravel onto wet tile in 4 seconds | Check the last three contacts for the new surface, added water and shorter intervals. |
| Six hesitant footsteps up wooden stairs at 110 bpm in 5 seconds | Listen for a pause near the middle and a delayed transfer of weight. |
| A winch starts under heavy load and stops in 5 seconds | Listen for the switch, tightening chain, slow middle and release. |
| A hydraulic press cycles three times in 6 seconds | Follow the motor stroke, contact and pressure release in each cycle. |
| Soft steady rain on a porch in 12 seconds | Listen for room or texture changes as the first recording ends. Check for a continuous bed through the last second. |
| One owl hoots over crickets in a forest in 9 seconds | Follow the insect layer after the owl finishes its call. |
| A car engine idling in 10 seconds | Listen for a stable motor sound through the last few seconds. Compare with an engine that stops. |

## How the score is made

[Contact and motion clocks](../studio/kinetic10.blood) run offline before rendering. The [impact arrangement](../studio/compose9_score.blood) distinguishes a moving object from the landing surface. Prepositions such as **onto**, **against** and **across** help. Numeric input supports g or kg for mass, cm, m or ft for height, bpm for step cadence and rpm for shaft speed. For listener distance use wording such as **4 m away**. Values outside the useful range are clamped or ignored. The planner limits mass to 0.002–140 kg, height to 0.01–12 m, cadence to 36–290 bpm and shaft speed to 6–12,000 rpm.

The first falling speed is √(2gh) with gravity 9.81 m/s². A rebound keeps a fraction *e* of the incoming speed. On a flat floor this leaves *e²* of the kinetic energy and gives a flight time of 2*e*v/g. Stairs add a 16.2 cm descent per tread. Speed sets the relative contact level. The body and receiving surface influence pitch, brightness, damping and the [material response](../sound/world_contact.blood). A loose object loses speed during a skid. A sustained push continues to put energy into the scrape.

[Steps and mechanisms](../studio/compose9_actions.blood) use the same local millisecond clock, converted to 48 kHz cue positions. A free walk may keep an entire recorded performance. Explicit counts, pauses and speed changes use individual contacts. The scheduler fits a long sequence into the available time, so bpm is nominal. An explicit count can range from one to eight for impacts and steps or one to four for presses. With no picture deadline, the default scene can expand to fit a drop and its diminishing rebounds or a series of steps at the requested pace. With fixed timing, the scene boundary still wins.

Before using a walking performance, Director checks the spacing of detected attacks for a recurring cadence. A double contact inside one stride may be a heel and toe. This check discounts tightly clustered attacks with long pauses. It cannot reliably tell a footstep from a moving floorboard. A canter groups three audible beats before a suspension. A gallop can split the paired beat into two. This is a timing model, and the source may still sound like the wrong animal.

The shaft simulation updates every 5 ms. It integrates speed under changing load, places mechanical accents at crossings of accumulated rotation and reduces fast rotation to at most nine audible cycles. In a repeated press cycle the stroke and pressure release retain their recorded identity. Each stroke can have a slightly different speed and pressure. The underlying motor recording can have its own pitch and rhythm. RPM controls the accent schedule. It does not calibrate the motor recording to an exact speed.

## Longer backgrounds

[Sustain](../studio/sustain10.blood) can continue a matching recording of rain, moving water, wind, fire, insects or a steady motor within its assigned phase. The search filters short events and large changes in bass, brightness and activity. It ranks possible continuations by the energy in high and low frequencies and by how consistently active they are. A similar performance can win over a new recording with a sharp change of color. With few alternatives it can reuse a source at a slightly different speed. Each join overlaps two fades. The linked clips stay together during automatic source replacement and remain editable in Cues. Generated rain, river, hearth and gale beds can run to the end directly.

Calls, thunder, individual steps, gusts and motor shutdowns retain their own releases. A pinned recording, an empty pool of related performances or a scene with no free layers can leave a bed shorter than requested. The planner cannot remove a distinctive sound embedded inside an otherwise continuous recording. Compare the original sources around a join before accepting the take.

## Limits and checks

The coefficients are design estimates. Descriptive terms supply missing values. A clip can have a built-in second hit, a room signature or an unrelated sound. The planner can shorten the lead-in to fit, drop late rebounds or run out of support layers in the 16-cue budget. A scheduled contact is a target for an attack, with allowance for recorded lead-in. It cannot guarantee the exact measured peak. A quiet landing on soft material can also stop before the requested count. The report lists planning assumptions and the resulting source choices. Listening remains necessary.

The [motion tests](../studio/kinetic10_tests.blood) cover unit parsing, energy and flight times, changing cadence, short scenes and bounded shaft motion. The [continuity tests](../studio/sustain10_tests.blood) cover metadata, overlaps, short events and phase boundaries. Use the [workspace setup](../README.md#build-the-mac-app), then run `blood test studio --engine native -k Kinetic -k Sustain`. For listening and saved-sheet replay use the [Compose procedure](Compose-090.md#reproduce-a-take). A connected provider can submit the same brief through [director.compose](Director-operations.md).

## Development listening

The local development check on 28 December 2026 used seed 41 and six passes with the provider off. The nine prompts were the bolt on oak and on a rug, stair ball, accelerating boots, winch, press, rain, owl and idle engine from the table above. For each take the command-line sheet renderer read the saved Cues and produced a byte-identical WAV. Listening used 24 kHz mono previews of these 48 kHz stereo prints, so this pass cannot assess stereo placement.

The bolt lost its sustained ring on the rug. The stair contacts and repeated press strikes were easier to follow after related hits began sharing a recording. The press exhaust still changed noticeably between cycles. The winch had a distracting motor tail. Rain filled the 12-second request with a perceptible change of texture. The 10-second idle sustained, but a different vehicle was audible behind it. The owl example selected a cackling bird, and a recording tagged both **cat** and **forest** entered the background. These observations prompted further source exclusions and removal of the second idle layer. They describe a development build before the last changes. Recheck the examples when the source bank or matching rules change.

## Changes after the first listening pass

The parser accepts one through twelve and half as quantities before units. “From three meters” can specify a dropped object's height, while “three meters away” sets a listening distance. Use digits with spaces around the unit for other quantities. Recheck the cue positions if a request combines a height, a distance and an event count.

A swing can schedule successive strokes at half the small-angle period of an ideal pendulum. For scenes with no stated length the estimate uses a 1.38 m arm. Listen for a slight alternation in pan and a diminishing creak as a swing slows. These gestures do not solve chain flex, air drag or changes in rider weight.

For weather, words such as “builds” or “subsides” can shape a phase after its recordings are joined. A long layer can use a fade, while short layers change gain according to where they land in the phase. Natural dynamics already inside a recording can still contradict the requested motion.
