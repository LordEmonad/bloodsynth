# Synthesis 27

This development pass adds nine generated voices and improves the text planning loop for Local ears. All are synthesized at 48 kHz in Blood. The existing learned listeners are unchanged. These voices work without a Field pack.

| Voice | How to use it |
| --- | --- |
| `gesture.panel-knock` | One strike on a hollow panel. Hold pitch and scale steady for a series. Change force, gain and seed. |
| `gesture.stone-scatter` | Small loose stones. Place after the foot or other initial contact. |
| `gesture.shard-fall` | Late glass debris. Keep the main break separate. |
| `gesture.can-tab` | Metal tab, opening and initial vent. |
| `gesture.carbonation` | Fine fizz with a decaying density. Set length in frames to set the tail. |
| `gesture.dc-motor` | Spin-up, running under load and coast. Adjust roughness and evolution. |
| `gesture.fan-blades` | Small fan with air noise shaped by shaft speed. Try roughness 0.36 and evolution 0.57. |
| `gesture.bolt-slide` | A release, sliding friction and stop in one motion. Try 40,800 frames. |
| `gesture.coin-settle` | Landing, rebounds, wobble and a flat stop. Try 86,400 frames and a stone surface. |

## Moving a sound

Use `cue.set` to set `distance_m` before setting one signed speed in metres per second. Use positive for left to right, negative for right to left and zero to clear the path. Maximum magnitude is 120. The trajectory spans the entire sheet. Give staggered layers the same speed and distance so they move together. Both paths compute distance loss and Doppler.

- `pan_mps` uses a common read position and equal-power panning. This avoids the comb filtering that a moving interaural delay can create on mono playback. It is the default suggestion to the planner.
- `pass_mps` includes the far-ear delay and head shadow for headphone listening.

A speaker path stores the optional `speakers` flag on Motion. Legacy paths omit it and retain their earlier rendering. Older strict readers can reject a new project. Use the same revision in both hosts or export audio.

## Planning and review

Use [Local ears](Director-project.md#local-ears) for connected planning or local JSON handoff. The shortlist uses request terms and public synthesis metadata. Named materials can add up to two measured modes from the 1,800 impact profiles. The shortlist limits the prompt. All allowed generated keys still validate. The second turn can use solo layers and two independent sensitivity tests on a draft. Trials are skipped above 16 seconds of summed sources. The ordinary plan budget still applies. A gain trial also measures the new layer margin and masked fraction. The physical motion probe can suggest a corrected crossing for a sustained single layer. Review and application remain separate.

## Development evidence

A local text planner supplied both turns through the file interface. No connected account was used. The first six voices and five additional briefs were evaluated against earlier outputs for ten briefs in all. The planner listened to level-matched, shuffled pairs and recorded seven preferences for the new version, one for the old coin and two abstentions. The first five all favored the new version. Five drafts were approved and five revisions tied. The automated score did not resolve those ties. Dedicated fan, bolt and coin voices and the speaker path followed the comparison. Subsequent takes are development examples on known briefs. The planner knew the designs and this is not an independent listener study.

Three deliberately faulty drafts exercised detection and revision of timing, direction and decay. The local comparison preferred each corrected render. The final Core executable reproduced 33 saved previews exactly. In the initial lab run the focused native selections passed 34 of 34 sound and 74 of 76 studio tests. [Build 43](Build-43.md) subsequently corrected the edition assumptions and reran the tests. The two Physics11 failures at lines 15 and 43 of `studio/physics11_tests.blood` also reproduced on the pre-change Core tree. The first requires a Field entry. The Full run was stopped during compilation under disk pressure. Core check, build, signature verification, smoke, Director checks and dependency audit completed. Lint returned the same 42 advisories as in the initial trial. Full edition behavior, a live provider, host performance and general listener preference remain open.
