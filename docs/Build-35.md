# Bloodsynth 0.14.0 · Build 35

Local Apple silicon pre-alpha, Full edition. This update covers offline Director in the standalone app. It retains the 113 Rack instruments and the existing Full pack of 12,587 recordings and 28,264 cuts. The interactive app requests live output at launch with the transport stopped. No project, private audio pack or plug-in update was published.

## Try it offline

Open **Describe a sound**, type a line and create a take. Press **Space**. Listen for the order, number and character of the sounds. Compare your impression with the [original plan](Understanding-0120.md) and use **S** to solo an individual layer.

| Prompt | What to check |
| --- | --- |
| Can I get a doorbell ringing twice? | Two rings. Their tones can differ. |
| a little laser gun going pew pew | Two short, separate shots |
| A treasure chest unlocks and creaks open | Metallic clicks before a longer hinge creak |
| a car zooms past me from left to right | An approach, a pass and a departure |
| A meteor screams through the atmosphere from left to right, strikes the ocean, and after two seconds of silence an enormous wall of water crashes over us. | Flyby, impact, gap, wave |

## Changes

The local parser recognizes more creation requests and keeps more actions attached to their subjects. It can split actions at a change of verb, carry the subject into the next event, and reserve a silence interval within a sentence. Director can distinguish contact count from the number of objects in a collision. Unsupported language can still confuse these rules.

Local choices now cover more household objects, animal calls, fire, vehicle motion, mechanical failures, water impacts and one-shot effects. Core has synthesized substitutes for sounds that use recordings in Full. Some reference voices vary substantially by seed. New infant and rail cues use selected variants and store the choice in their cue sheets. Existing projects retain their sound generators. The planner checks for retained cues when reporting several designed actions.

## Listening review

The evaluation used Bloodsynth's offline Director with seed 41 and six review passes. Each description was fixed before its first run. An example invocation is below. Use a fresh output directory.

```sh
target/bloodsynth director new "A treasure chest unlocks and creaks open" Chest --seed 41 --passes 6
```

We used 12 everyday prompts for development. The first pass produced a single sweep for a two-shot request, a slam for a chest, and no take for a ghost. On six additional prompts two AI reviewers independently described the available audio before seeing the prompts. The rain and flush were audible. The car roof was uncertain. A match sounded like a door slam, a baby sounded like swishes and a train horn resembled a motor. Clapping had no match. Four of those six cases were subsequently revised.

The final 18 clips all rendered. One reviewer rated 11 clear, five partial and two weak after revisions. Hand claps still sound like knocks and the whisper sounds like panting. The sound of a surface, perspective, consistency between repeats and identity of a small dog remain variable. These judgments are subjective and the prompts were used for tuning. A broader blind human evaluation is still needed.

The meteor take now has four planned events. The reserved silence is 96,000 frames at 48 kHz. The measured interval below −65 dBFS was about 2.415 seconds including fades. The car moved from a left lead of 7.3 dB to a right lead of 7.3 dB in 350 ms windows starting at 0.65 and 2.15 seconds.

## Engineering evidence

- Pinned Blood 0.0.23, offline build with separate Core and Full caches. Core check passed. Lint reported the same 42 advisories as the pilot. Focused native release tests passed, 106 in Core and 117 in Full. The sets overlap. Five focused sound tests also passed.
- All four Core showcase WAVs matched the earlier reference files. All 200 Core fixture briefs rendered with zero reported clips, clicks or mix flags. 186 had at least one unresolved detail.
- All 23 Full stress prompts rendered. None had a mix flag and 19 had unresolved details. Of the 18 everyday takes, none had a mix flag and 15 had unresolved details. These measurements cannot establish what a listener hears.
- Of 40 earlier Full comparison cases, 35 were byte-identical to Build 34. Cases 13, 14, 18, 25 and 36 changed. The unchanged cases 12, 35 and 40 retained one boundary warning each. There were no reported clips or clicks in the 40 cases.
- The signed app passed the smoke and Director worker checks. Release checks covered the window, workspace, Rack transitions through Mix, bench fixture, picture timing, Forge and link audit. The bundle includes 85 help entries and recording licenses. The installed app reproduced all 18 reviewed WAVs, the meteor and a separate robot scene byte for byte.
- Local app only. No new DAW validation, hardware latency measurement or long-session test was performed. See [Build 34](Build-34.md) for the earlier setup and research references.
