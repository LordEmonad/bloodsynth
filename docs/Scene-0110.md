# Directing a scene in Bloodsynth 0.11

Press **⌘5**. With the model selector off, enter a brief and press **Return**. To start fresh explicitly, choose **Compose**. No account, microphone or network connection is needed for the local instrument.

> Steady rain on a copper roof while a dog barks twice behind a closed door. Total duration 8 seconds.

Look for two rows, rain and dog. The broad bars show the planned times. Thin marks within them show the leading clips. Listen with **Space**, choose the dog with **↓** and solo it with **S**. Switch between the plan and individual layers with **G**. A bark and its room response can belong to one event. The review may show extra layers for contact, resonance, movement or a background.

## Change one moment

1. Press **⌘Return** to use the take. The accepted score becomes the Cues timeline.
2. Press **Tab**, type “Move the second bark half a second later. Keep the first one and the rain exactly as they are.” and press **Return**. A new proposal leaves the applied take alone.
3. Compare **1** and **2** for level-matched A/B. Click near the first bark and press **3** for up to ten seconds of the difference signal. Two bursts can be normal when an event moves. One is the removed sound, the other is its new position. Different lengths have no difference preview.
4. Accept with **⌘Return** or go back with **[**. **⌘Z** undoes an applied take in Cues. The proposal remains available for reapplication. Use Timeline history to redo. Portable projects can keep one previous self-contained Director state. A prior sheet with external audio links is excluded from that checkpoint.

**Revise** or **V** targets the selected event, or just the selected layer in layer view. Try “3 dB quieter”, “250 ms later”, “pan left” or “behind the closed door”. Switch the mode off by choosing it again. **L** locks or unlocks the selected performance. Switch to layers for a narrower lock. Ordinals count editable lead contacts in time order. A recording containing three real knocks in a single clip cannot be retimed as three independent cues. If several actors share a name or a cue, select the row explicitly.

**Continue** or **C** appends a passage to the selected take. Write “the same dog barks again in 3 seconds” to request a compatible source. Continuing adds time. An existing lock on the time range, a solo that would suppress the new sound, or an extension that would change existing processing can prevent it. Clear the restriction deliberately or build the next section separately. The initial material stays in place.

## Give each sound a job

> Light rain continues on the workshop roof. A delivery van rolls in from the left and idles outside. At four seconds a dog barks twice behind the door. As the door opens, the dog comes closer. The driver kills the engine. Hold the quiet for a beat, then the same van starts and pulls away. Leave just the rain.

| Direction | Meaning |
| --- | --- |
| then, followed by | Schedule successive beats with room for attacks and tails. |
| while, as, during, meanwhile | Request overlapping performances. Use a separate subject for each. |
| throughout, until | Sustain a background or hold through a transition. |
| because | Place the cause before the reaction. Unspecified reaction delays are estimates. |
| at 4 seconds, at 0:04.250 | Start an event on the scene clock. Travel time, flight and recorded lead-in may delay the audible attack. |
| from 2 seconds to 5 seconds | Reserve a time interval. State a total duration separately. |
| hold the quiet for 1 second, absolute silence | Quiet can keep the background audible. Absolute silence reserves an empty interval. |
| the same, another, named Ruby | Prefer compatible earlier material, introduce a different actor, or identify a returning subject. |
| A dog barks twice in the garage without thunder. CC0 only. | Request an exclusion and restrict eligible recordings. Procedural layers can still be present. |

Give each room change a clear subject. Actor and place memory belongs to the take and its project. Rewriting a whole brief can change the timing and review choices. For exact continuity use a local edit. Exclusions filter the score and catalog metadata. They cannot remove a noise, voice or reverberation already embedded in a recording. Solo the sources and review credits before delivery. See [motion, acoustics and source choice](Physics-0110.md).

## Read the result

If an action is missing, give each sound a sentence and an explicit time. For example, “At 2 seconds a bell rings. At 4 seconds a gate opens. Total duration 6 seconds.” For a timed rest, use “Absolute silence from 2 to 4 seconds.” Use a name when a pronoun might refer to two performers. A clean technical report can accompany an incomplete interpretation.

**F** moves to the next finding. **R** opens Critique. **Trials** shows tested changes. Review looks at the full print and at individual performances, with a limited budget for local repairs. A flag is evidence to investigate. Counts refer to scheduled contacts. They do not certify what a listener will hear. Actor, location, obstruction, movement and timing are estimates from a bounded English grammar. Use explicit subjects, audition substitutions and split unclear instructions into shorter directions.

## Time, playback and delivery

A brief has up to 3,000 UTF-8 bytes. The long-scene pilot admits up to 48 performances including rests and separate walkers, 300 seconds and 512 editable cues. Dense scores can hit the cue budget first. Allow at least half a second per sequential action. The two-hour manual Timeline is separate. Sustained parts can use overlapping sections up to twelve seconds long. Repeated textures, joins, quiet gaps, approximated materials and identity changes remain possible.

For eligible long scenes, **Space** can play a six-second provisional opening while the full take renders. The final balance and repairs may change it. Only the completed take can be applied. **Cancel** keeps the previous take. Long A/B playback uses short device windows. The editor keeps complete prints in memory and can release older comparisons or takes under its history limit. Save favorites before lengthy sessions.

**WAV** exports the full unattenuated B print. Playback uses a safety gain of 0.25 or lower and can attenuate the louder comparison. **Save layers** exports editable recipes and processing. Save the studio project to preserve printed A/B audio, review details and linked material. After applying, export Cues and the Bloodshot track folder from the project. Timeline prints include strip processing. Soloed stems ignore mute and solo monitoring. Check the accompanying credit file. A combined host needs the corresponding shared engine to reproduce new controls. Earlier saved auditions without recoverable routing can still be played and exported as WAV.

## Keep recording credits

To copy a mix exactly, print the full Cues signal to WAV. Freezing a passage as a new Sample applies onset and edge processing. Repeatedly freezing the same sound can change its attack.

An embedded Cues print carries the built-in recording keys from all potential contributors. The list can include muted layers. Printing it again preserves those keys. This also works with the selected take, Finish based on Cues and a live Cues route in Mix. Project Director refuses a copy into a desk that cannot retain required attribution. Use **cue.print** or retain the live route. A saved WAV on its own can lose the link. Keep its credits separately, especially for recordings and snapshots from older builds.

Project Director uses a shorter review excerpt for long Cues sheets. Use a full print for delivery. See [project operations](Director-operations.md), [Timeline](Timeline.md) and [build verification](Build-28.md).
