# Bloodsynth 0.10.2 · Director sequences

## Reproduction

Build 26 declined “a ufo picking up a cow. then taking off into space. then experimenting on the cow. then coming back to earth and dropping it back off”. The error referred to three actions and twelve seconds. Those limits came from the short-scene planner and its array of sixteen solo reviews.

Use **⌘5**, enter the request in local Director and press **Return**. Wait for the new take before pressing **Space**. Listen for the launch after pickup, the scanning mechanism in the cabin, the return flight and the final hoof contacts. **Save layers** preserves the result as editable cues. The spacecraft and scanner are designed sounds. This interpretation uses a cabin perspective in space and a grassy landing.

## What changed

A request can have 24 actions over 120 seconds. The 3,000-byte text limit still applies. A phrase gets a weighted share of the total time unless it has a start mark. All positions use one 48 kHz sample clock. Each section has its own bounded reviewer. The search budget is shared, so at depth six some sections of a 24-action request get a first measurement without a separate edit trial.

The result has one cue sheet, one original print and one revised print. The final mix is measured after the sections and linking sounds have been combined. Director writes any required protective trim to the editable faders. Source credits cover both prints. Previous applications of the same 16-layer review logic to short scenes remain available.

A spacecraft can retain the passenger across a change of location. “Coming back to Earth and dropping it back off” has a return and a release. For longer flights, quieter windows of engine or instrument activity separate the main events. Repeating the subject and using **then** between actions remains the most reliable way to describe other scenes.

## Local checks

- In the installed app, Return produced **Spacecraft · 5 actions** at 34.0 s, −20.3 LUFS and −5.4 dBTP. Clicking Direct on a 24-action second request produced a 120.0 s waveform with 98 layers. Heard the opening footfalls through app playback and selected Take 1 again. Each new audition advances the seed.
- With the spacecraft brief extended to 120 seconds, 88 layers rendered and replayed identically. Listened to the full export. The opening hover and the intervals of cabin air are less varied than the main actions. The 34-second take has stronger pacing.

- The five-action request produced 34 seconds and 47 layers at seed 41, depth six. Listened to the entire scene. A first pass included a second departure. Keeping the engine running into the launch made the transition clearer.
- The saved cue sheet, the Project Director proposal preview, the reopened project’s Cues bounce and its Director bounce matched the local WAV exactly. The project test supplied a local operation plan with no model connection.
- A 24-action request produced 120 seconds and 99 layers. Rendering its saved layers reproduced the WAV exactly. Spot checks included the opening footsteps, gate, bark and engine and the closing thunder, gate and rain. A separate sustained rain request had audible output in the last seven seconds.
- Requests for 25 actions or 121 seconds had separate diagnostic messages. All 200 revised [trial](Trial-0100.md) requests matched their existing audio during regression testing.

## Farm and spacecraft test

This separate 24-action request starts in the rain, follows a motorcycle past the listener and returns to the same roof after a spacecraft encounter. It exercises all five sound families. Paste it into **⌘5 Director** in local mode and press **Return**.

```text
Rain on a tin roof then thunder 686 m away then a dog barks twice behind a closed door then a wooden door creaks open then six heavy footsteps on wet wooden boards then boots run across gravel then a rusty iron gate opens with chains then at 24 seconds a motorcycle starts in a garage then the motorcycle accelerates past the listener then the motorcycle brakes on gravel then a steel wrench drops from 1.2 m onto concrete and bounces then a dog growls then at 44 seconds a massive UFO hovers over a field at night with crickets then it picks up a cow with a tractor beam then at 60 seconds it blasts off into space then the aliens scan the cow in the laboratory then at 80 seconds the spacecraft returns to Earth then it gently drops the cow back off in the field at night with crickets then at 98 seconds the UFO flies away then a cow moos then the dog barks once then slow boots crunch on gravel then the iron gate slams shut then at 115 seconds rain on the tin roof with distant thunder. Total duration 120 seconds.
```

The installed app’s command-line renderer ran offline on an Apple M3 Pro with macOS 26.5.2, seed 41 and six passes. The command was `director new "$brief" "$folder" --seed 41 --passes 6` with the text above and a fresh output folder. The app advances the seed between auditions, so other takes can differ.

| Observation | Result |
| --- | --- |
| Output | 24 sections, 166 editable layers, 120.0 seconds |
| WAV | 5,760,000 stereo frames at 48 kHz, 32-bit float |
| Elapsed time | About 6 seconds including process startup and file output, roughly 20 times real time on this run |
| Local review | 6 of 6 proposed edits retained across the scene |
| Final mix | −22.03 LUFS integrated, −2.02 dBTP, 0 clipped samples, 0 click flags |

**Listening feedback.** The project owner tried the prompt and described the result as good and fast, with room to improve. The measurements above belong to the seed-41 render. The in-app feedback came from a separate audition. We have no blind recognition score for this prompt.

For the next comparison, hide the brief and ask a listener to describe what happened. Check whether the dog stays recognizable, whether the gate and rain sound like the original location on return, and whether the machinery masks the cow. Compare the same seed on this brief alongside an unfamiliar request.

## Verification

483 native release tests passed before the final long flight adjustment. All 20 focused tests passed afterward. The compiler check, link maps, real-time IR, packaged worker, strict signature check and launch passed. Lint retained the existing 41 advisories. Launch Services resolved the single stable installation by name. Spotlight reported a read-only index and no results for the two exact queries. Build 26 remains outside search for rollback.

## Scope

The limits apply to local Direct, Compose and the Project Director `director.compose` operation. The compact model reply format has its own constraints. Longer projects use the paged Timeline. Saved history has a memory budget, so large takes can leave less room for prior auditions. A scene that fits the clock may still miss a subject, sound repetitive or have quiet intervals. Recognition and listening quality need separate review.
