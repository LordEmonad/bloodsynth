# Offline recording comparisons · Build 37

The Director worker can audition a different recording of an event before choosing a performance. The [candidate search](../studio/takes16.blood) builds editable cue sheets. [Selection](../studio/select16.blood) renders each proposed sheet, checks the scene constraints and compares what was heard.

## What can change

- A new automatic event with an unpinned recording as its lead can offer up to three alternatives. Each comes from a distinct parent recording. The normal request is two. A different crop of the same source does not qualify as a new performer.
- A repeated contact is a group. All members switch to the same new parent or none of them change. Within that recording Director can use distinct measured cuts for the individual attacks.
- The event interval, ordered cue IDs, gain, pitch, perspective, pan and supporting layers remain in place. A hit can advance its pre-roll to align the audible contact with the target. Clip length and fade lengths can adapt to a shorter or longer source within the role's time budget.
- Explicit source keys, authored pins, continuity joins, printed layers, motion paths, staged actions and returning performers are outside this search. If no candidate is eligible, the original performance remains available. Core has no field recordings and therefore contributes no alternatives through this path.

## Shortlist and signal checks

The search begins with the current edition's filtered inventory. A recording needs the role's primary subject and evidence for requested objects, actions and surfaces that the original caption supports. Explicit exclusions apply to every selected recording. Incidental performers, conflicting actions and marked speech are screened using titles and tags. The original peer reference stays independent. The six strongest candidates are considered within a bounded score range.

Before an alternative reaches the listener, Director checks availability and attribution, resolves the parent of any cut and renders each changed layer. A contact needs a single measured pulse within 40 ms of its target. A sustained performance must cover at least 60 percent of the intended span. Sustained rain, wind and flowing water also have a 22 dB peak-to-RMS limit to screen sudden spikes. The [tests](../studio/takes16_tests.blood) exercise the gates with synthetic metadata and signal fixtures. The edition test checks a CC0 weather example and requires at least one distinct recording on Full.

The shortlist is a heuristic. Captions can miss background sounds, the pulse counter can merge nearby contacts, and a loudness spike need not be an unwanted sound. The audio model can only compare performances that survive these checks. A source change alone provides no evidence that a listener prefers the result.
