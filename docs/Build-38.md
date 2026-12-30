# Internal comparisons for Builds 37 and 38

The comparison build was the installed 0.15.0 Full edition. Renders used seed 41 and six passes. Separate agents wrote the prompts and rated the unlabelled audio against a short audible criterion. Each model reviewer could read the criterion. When the bytes matched there was one clip. A missing output counts as a miss. These are small AI listening experiments, with no human preference data.

## Build 37

The [planner](Plan16.md), [ear](Ear16.md) and [alternate takes](Takes16.md) changed the audio. Disabling just the learned acoustic ranking while preserving the proposal logic across 146 development descriptions yielded 121 byte matches, 16 differences and nine refusals by both. Four of the changed renders used different source IDs. The observed effect of the model is smaller than the number of prompts it scores.

On the first 30 blind pairs both reviewers gave both builds four clear, 19 partial, five wrong and two missing results. A register and water cooler improved. A book landing, wet dog and failed starter regressed. We kept Build 37 out of the installed slot. The team then saw these cases.

## Build 38

After timing, object and machine changes, a new blind AI reviewer on that same development list gave the installed build two clear, 21 partial, five wrong and two missing. Build 38 earned 13 clear, 15 partial, two wrong, zero missing. Use the paired judgments within this round. The baseline scores changed when the reviewer changed.

On another list of 30 independently written descriptions, reviewers heard 37 WAVs. Eighteen prompts were identical, nine yielded different paired renders, one gained an output and two were missing in both. Both reviewers gave both builds six clear matches. The newer dog bark won, the cat hiss lost and the additional shield effect was wrong. These prompts became development examples after this review.

Core passed 159 selected native release checks and Full passed 190, with substantial overlap. Five sound and four bundle checks passed. All 200 Core fixtures rendered without clipping, detected clicks or signal flags, yet 185 still had at least one unresolved detail. This is why the [Build 39 evaluation](Build-39.md) keeps signal tests separate from listening.

Builds 37 and 38 were internal Mac pre-alpha comparisons. Neither was published.
