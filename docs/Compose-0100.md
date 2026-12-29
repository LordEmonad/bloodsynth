# Compose a physical scene

See the [0.11 scene guide](Scene-0110.md) for overlap, continuation and targeted edits.

Open **⌘5 Director**, enter a brief and click **Compose**. The button runs offline. Try “A 50 g bolt dropped 80 cm onto oak bounces in a garage in 4 seconds”. Compare **A** with **B** at the same listening level. Change oak to carpet and listen to the spaces between contacts and the ring after each one. Look in **Trials** to see what changed. **Apply** replaces the cue sheet in one undoable edit. Use a copy when experimenting with an existing project.

## Direct the performance

| Brief | Listen for |
| --- | --- |
| A steel ball bounces on concrete then at 2 seconds a gate closes in 5 seconds | The diminishing bounces should leave room for the latch. |
| Six boots speeding up from gravel onto wooden decking in 4 seconds | Check the weight transfer, surface and spacing of the last three steps. |
| A motorcycle starts in a garage then it drives past in open air in 7 seconds | The second action should leave the room and travel across the listener. |
| Rain on a metal roof with thunder 343 m away in 6 seconds | The thunder should arrive about a second into the rain. |
| A dog barks twice behind a closed door | Can you count two distinct vocal gestures and hear the obstruction? |

Name the action, object and surface separately. Give distances as “3 m away” to distinguish the listener from the drop height. Describe a change of room in the phase where it happens. The [physical scheduling guide](Kinetic-0100.md) explains which quantities affect the simulation.

Use **then** or **followed by** to divide a brief into up to 48 performances. Write one overall duration and use **at 2 seconds** for a phase start on the scene clock. A mark sets the phase boundary. The audible event may have a lead-in, travel time or mechanical delay. Unmarked actions share the available time according to the requested events. Allow at least half a second for each phase. The 0.11 long-scene pilot runs up to 300 seconds. Longer scores are planned in sections of up to 12 seconds with up to 16 layers under review at once. Every section shares one cue sheet and playback clock. A count, speed or release may be shortened to fit. Repeating the subject is safer than relying on “it”.

## How Director checks its work

1. Director chooses a performance or an individual [cut](Cuts-090.md) for a role, with optional synthesized details. The normal six-pass budget starts with three arrangements. The first print is the selected arrangement before local revisions.
2. For a role with suitable alternatives it compares up to six other candidate recordings. It selects a representative acoustic profile by measuring agreement within the group. It excludes the selected parent when finding this reference. A whole recording can contain extra events that make it a poor guide to a short cut.
3. Director renders the individual layers and the mix. It checks attack timing, prominent pulses, relative level, gaps, repeated sources, tonal balance and consistency with the available references. Nearby material influences the level at an overlapping join. The report distinguishes a missing peer from a measured match.
4. Director can audition a replacement for a weak layer, then test edits to the arrangement. A proposed source has to compete against the original target. The pinned lead and linked background chains stay together. Rejected trials leave the incumbent in place. Lower loss means better agreement with the local tests. Compare the actual WAVs before trusting that preference.

The scheduler uses approximations and a limited English vocabulary. It can confuse the cause with the setting. A clean source can contain an extra footfall, a second animal or its own recorded room. Passing motion samples the radial pitch and distance per layer. A single long clip can miss most of the pitch change. The renderer cannot infer exact geometry or separate arbitrary recorded events. The [200-request trial](Trial-0100.md) and [build report](Build-25.md) distinguish measured results from listening judgments.

## Sources and project plans

Search **⇧⌘L → Models** for a name or key. Inspect the chosen recording and check its attribution. The [expanded library](Archive-0100.md) includes CC BY 3.0 recordings. Keep the [credits](licenses/field/Extended.md) with the project and check the source terms before distribution. Say **CC0 only** to filter out the BY recordings during Compose, including automatic substitutions. This filter applies to that operation. It does not change existing projects or later manual edits. Encoding an effect as Blood code preserves its source obligations.

Follow the [replay instructions](Compose-090.md#reproduce-a-take) to inspect the cue sheet and both prints. Check `Review.json` and any `Credits.txt` before moving the audio. A seed reproduces a choice with the same code and catalog. Preserve the saved sheet to keep specific source choices.

After a manual edit, run `sound credits FILE` on a saved cue sheet, Timeline JSON or the current Cues in a saved Bloodstudio project. It reports all field sources on that sheet, including muted layers, and groups cuts by their recording. For a game or Bloodshot folder export, check the staged `Credits.txt`. User-supplied WAVs still need separate review. No local path is needed for the attribution text.

Local plans and authorized connected providers use the same [director.compose operation](Director-operations.md). For example, this step sets the listener 3 m from a 50 g bolt dropped 80 cm.

```json
{"op":"director.compose","input":"impact","text":"A steel bolt bounces on oak in a garage in 4 seconds","index":41,"value":6,"values":[1,1,3,0.05,0.8,0]}
```

Use `inspect.models` to look up recordings, `inspect.layer` to examine a rendered cue and `inspect.hearing` to measure the result. A connected provider can propose the same local actions and read the measurements returned by the tools. This does not demonstrate human listening, recognition or preference.
