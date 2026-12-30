# Material and action in designed effects

[Blood implementation](../studio/fantasy21.blood) · [Tests](../studio/fantasy21_tests.blood)

A familiar object sound can cue the wrong action. In the Build 40 room, a clink conveyed a small hard object when the brief called for a massive figure moving. A wind rise had no audible closure. The ice formation ended as soon as the first impact landed.

The new arrangements bind a material to an action. [FoleyCrafter](https://arxiv.org/abs/2407.01494) separates semantic alignment from timing. [T-Foley](https://mac.kaist.ac.kr/audio_generation/audio_gen.html) controls event dynamics separately from the sound class. [Make-An-Audio 2](https://make-an-audio-2.github.io/) uses structured event order. Here an offline Blood score gives each stage its own editable cue, start, length, pitch, pan, level and fades. There are no imported weights or service calls.

| Action | Audible sequence to check | Possible misreading |
|---|---|---|
| Crystallization | Fine fissures spread into a larger fracture and a fading resonance | Crunching debris, breakage |
| Stone waking | Scrape, large moving mass, loose material and a low landing | A collapse |
| Rift closing | Converging air, interrupted pressure and a short seal | Wind or vehicle |
| Spell firing | Electrical charge, launch transient, moving air, trailing energy | An ordinary projectile |
| Sparkling sneeze | Small modeled sneeze, air, scattered pitched reflections | Cartoon vocal with bells |

The first four use a reviewed recording as their lead. Absent or excluded leads leave the previous route intact. All recordings must be in the edition and filtered bank, including the CC0 constraint. Attribution requirements survive in the cue sheet. The sparkling sneeze can use procedural support alone. The archive lacks a suitable actual human sneeze. Multiple requested hits, explicit sources, conflicts and retro styling are left to earlier paths. Phrase coverage is narrow.

## Development checks

I listened to nine prior room files and field candidates, then rendered approximate dry arrangements in scratch cue sheets for the first four rows using the first Build 41 development binary. A second frost pass and two further seal passes informed the balance. These were sighted design trials in a mono review feed. They exclude final Director selection and processing. A register change helped separate the fracture from the air sound. The heavy closing impulse read more clearly than the very low gate sound on that feed. The modeled sneeze remains especially uncertain.

A separate Core checkout with the pinned toolchain passed six native release tests selected by Fantasy21 and Plan20. Lint returned zero findings in the two fantasy files. The CC0 test in Core exercises missing media. Full is required for its positive recording branch. The listening room is the separate test of whether listeners identify an action without a caption.
