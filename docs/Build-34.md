# Bloodsynth 0.13.4 · Build 34

This is a local Apple silicon pre-alpha. The [public source at Build 29](https://github.com/LordEmonad/bloodsynth/tree/670dbd786b62e86065fdbc5df8c18e719e5f124a) is the comparison point. The local app includes the concurrent Rack update and the same Full library as the previous installation. No upload, public release or change to the plug-ins is part of this build.

## Try the offline Director

Open **Describe a sound**. Try “A giant robot walks through a city and smashes a building to bits.” Create a take and press **Space**. Open **Original plan**, use **N** to find estimates or unresolved details and **G** to switch to layers. Solo a sound with **S**. Try these variations.

| Change | Listen for |
| --- | --- |
| “A tiny clockwork mouse scurries across a desk.” | Small, quick motor and contact sounds |
| “A giant robot takes three steps towards a brick tower and smashes it. No traffic.” | Three heavy contacts, a separate break and no added traffic bed |
| “A cat purrs. No meows.” | One purring source. Full can use a recording, Core uses synthesis |
| “A dog runs while a bell rings.” | Overlapping actions |
| “Three knocks at the door. A second of silence. The door creaks open.” | Three distinct contacts and a gap before opening |
| “A clock ticks. A lyrebloom scintillates. A bell rings.” | A visible unresolved action with an empty time window between the two supported sounds |

Live sound starts on, with playback stopped. The interactive app requests the default stereo output and can fall back to muted if the device fails. No automatic strike, history capture, MIDI input or microphone input is requested. The smoke test stays muted.

## What changed

Director reads the brief into timed events, attaches each action to an actor or object, checks restrictions, chooses local sources, then renders and reviews candidates. Coordinated verbs can create a second event without repeating a subject. An explicit timestamp or interval takes priority over suggested timing. The same actor can move, land and call in order.

For a mechanical walker, the lead contacts are scheduled first. Spare layers add actuator movement before each contact and floor resonance after it. A separate break can include a primary impact, strain, cracks and smaller falling fragments. A street can add a traffic layer unless the brief asks for isolation. Repeated local models get individual cues. Replacements during mix review must retain the specific matched traits of a source. [Original plan](Understanding-0120.md) points to evidence in the take.

## Why these checks

- [RiTTA](https://aclanthology.org/2025.emnlp-main.173/) evaluates relationships within text-to-audio requests. We check order, overlap, count and exclusion separately from signal level.
- [WavJourney](https://arxiv.org/abs/2307.14335) describes composing an audio scene from an intermediate script. Here the intermediate structure is a deterministic event plan built on the Mac. No remote model is needed.
- [Cornell’s fracture sound work](https://research.cs.cornell.edu/FractureSound/) informed the separation of breakage and subsequent fragment contacts. Bloodsynth approximates this with cue timing and sound layers. It does not simulate fragment geometry.

## Reproducing the local checks

Use Blood 0.0.23, the pinned standard library and an isolated cache with offline mode enabled. Build Core without the private recordings. The Full test used the verified Essential and Expansion packs, with 12,587 performances and 28,264 cuts. In a fresh output directory run the following with the executable for the desired edition.

```sh
bloodsynth director new "a giant robot walking in a city and he smashes a building to bits" Robot --seed 43 --passes 6
bloodsynth director new "A truck engine starts, idles for three seconds, then shuts down." Truck --seed 41 --passes 6
```

Check the event bounds and source names in **Review.json** against **Cues.json**. Play **Take.wav** and check the counts, order, spatial placement and identity of each actor. A review field can be wrong even when the audio sounds right.

The native Studio tests include the Intent13, Industrial13 and Fidelity13 groups. These exercise actor assignment, timed gaps, placement, structural impacts, count and order, adjacent motor states and idle launch. The checks compare current takes with their stated requirements. They preserve the existing reference fixtures.

## Scope of the results

**Listening in Full.** A review agent compared downsampled audio and cue plans against 40 written criteria at seed 41 with six passes. On Build 29, 9 met the criteria, 18 were partial, 11 missed and 2 were refused. The agent judged all 40 revised takes to meet those criteria. Build 34 reproduced all 40 reviewed WAVs and cue sheets byte for byte. Three prints still carry an edge warning, one at the end and two at the start. The set includes former holdouts that were subsequently used for tuning. This is a regression result. It cannot estimate accuracy on arbitrary new prompts.

**Additional challenges.** Ten more briefs were written before a separate trial, then reused during fixes. The rerun recovered a one-second pause before a raven, kept a robot mechanical across a stop, separated the cupboard from the falling bowl and made a large rock splash louder than a pebble. Two useful failures remain. A two-second coffee grinder still used a drill recording. A gravel skid was followed by two generic tones with a warning at the tail. Listen for the object and the surface even when the order is right.

### Automated checks

- **Native checks.** Core and Full each passed 82 focused Studio tests in release mode. Core also passed five recording-edition and gesture tests. A further 22 Studio tests passed in development mode. Lint reported 42 advisories. These included large copies, shadowed parameters and several loop and argument-order suggestions. The four original Core showcase WAVs regenerated byte for byte, including the half-second edit to the second bark.
- **Coverage.** The 200 prompts in [the existing trial](../fixtures/Director0100/Briefs.tsv) all rendered through the default offline route in Core at seed 41 with six passes. The native reports recorded no clips, detected clicks or mix flags. The highest true peak was −1.99 dBTP. At least one detail was unresolved in 186 briefs. These include unsupported details and wording with no individual control, such as a character’s occupation. The 200 results were checked by machine. No listening score is inferred from them.
- **Limits of verification.** The broad repository-wide native release run on an earlier build was stopped after the compiler cache grew to 32 GB. The evidence here is from focused package tests, local renders and app diagnostics. No public binary, online provider, other computer or human panel was tested.

For the exact test “a giant robot walking in a city and he smashes a building to bits” at seed 43 and six passes, Build 29 created one 3.42-second event made of shoe steps, two cloth recordings and a broken jar. At the same settings Build 34 created an 8-second scene with 29 layers. The walk occupies the first 4.175 seconds and the building event occupies the remaining 3.825 seconds. The 48 kHz stereo print measured −20.17 LUFS and −2.02 dBTP with zero reported clipped samples or clicks.

The recognizer uses English rules, a finite set of modeled sources and the installed recording edition. It can mistake who acted, miss a modifier or substitute an approximate sound. A named cue, a scheduling check and a successful render cannot establish that a listener will recognize a sound. A clean mix can still be the wrong scene. A changed seed, search depth or recording library can change the result. No online provider was used in these checks.
