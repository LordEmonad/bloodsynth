# Procedural sound design in Bloodsynth

This is a development change against the local 0.20.0 source. All six new voices run in native Blood. They take ordinary cue parameters and a seed. They do not open files, read recorded waveforms, use Field cuts, call Earshot, load neural weights or contact a service. The offline renderer allocates on the preparation thread as other gesture voices do.

## What changed

| Voice | Performance and controls | Listening assessment |
| --- | --- | --- |
| `gesture.oil-sizzle` | A continuous layer of short bursts, groups of bubbles and occasional louder spits. Force changes activity. Roughness changes the number and strength of spits. | The clearest improvement. I hear hot oil. The ingredient remains ambiguous. |
| `gesture.indicator` | An alternating switch. Each half-cycle has an armature strike, small rebounds and dashboard resonances. Evolution increases the rate. | The timing reads clearly. The relay still sounds unusually clean. |
| `gesture.inflated-contact` | One pneumatic impact. Director schedules the rebounds and reduces the force and gain of consecutive hits. This route is scoped to basketball on hard outdoor surfaces or in a parking garage. | Shorter, with a more audible cavity. The garage take still has too much drum tone for me. |
| `gesture.strap-peel` | The duration controls how long it takes a front of small, correlated releases to travel across a strip. The pull is capped at four seconds. | The short pull is clearer than the slow one. The slow one can read as tearing paper. |
| `gesture.coin-wobble` | One dropped coin. Rim contacts give way to an accelerating wobble and the final contact. Pitch and scale affect the resonant frequencies. | The ring and rattle are distinct. The spin still sounds too regular. |
| `gesture.loose-stones` | One weight transfer across loose material. Independent collisions and scuffs carry the heel and toe loads. A walking pass uses separate positioned steps. | The crossing and the steps read. I prefer the recorded gravel for realism. |

The six keys append to the 46 existing gestures. Earlier keys retain their renderers. The old catalog assertion expected 598 generators. The unmodified Build 42 model list contains 616, of which 46 are gestures. The updated assertion covers 622 generators.

The meaning of a request is resolved before the old engine-state and impact fallbacks. The scene model uses the same action in its report, and checks which voice was actually printed. A named recording, an explicit model or an incompatible action can prevent the new route. Specific grammar rules cover a compound fastener and a walking direction after a comma. These changes cover a limited vocabulary. They do not solve open-ended interpretation.

## Research and design decisions

I used primary literature and tested alternatives in the existing instrument. The parameters are design choices. I did not fit a complete physical model or train a new network.

1. **Hot oil.** Kiyama and colleagues observed multiple cavity behaviors in heated oil. I separated the continual fine activity from rarer, stronger releases. The experiments concern water in oil. They do not establish a unique acoustic fingerprint for an egg. [AIP account of the experiments](https://publishing.aip.org/publications/latest-content/sizzling-sound-of-deep-frying-reveals-complex-physics/) and [van den Doel on liquid sound models](https://persianney.com/kvdoelcsubc/publications/tap05.pdf).
2. **Texture.** McDermott and Simoncelli studied how auditory statistics capture textures. I used simple frequency-band and short-window energy measurements as tuning aids. The new sounds never play the comparison recordings. The earlier synthesized frying take had a 19 dB left-channel crest factor and very little difference between quiet and busy moments. The hand-layered recording had about 32 dB. This motivated a wider range of burst amplitudes. [Sound Texture Perception via Statistics of the Auditory Periphery](https://mcdermottlab.mit.edu/papers/McDermott_Simoncelli_2011_sound_texture_synthesis.pdf).
3. **Basketball.** Katz describes the low thump and higher ringing. Russell separates rubber-shell vibration from air-cavity modes. The old source already used cavity modes. My first new take overemphasized the high ring. I adjusted their relative levels and timing, added short skin slip, and separated the reflections. Russell's rod-excitation spectrum does not give the balance of a floor bounce. [Katz](https://arxiv.org/abs/0808.3278) and [Russell](https://www.acs.psu.edu/drussell/Publications/Basketball.pdf).
4. **Wobble and tearing.** The acceleration of a settling disc motivated the decreasing impact intervals. Groups of releases in the strap draw on the event-based approach used for buckling sheets. The strap model is an analogy. [Moffatt on a spinning disc](https://blog.espci.fr/pse1/files/2018/03/moffatt2000.pdf) and [Cirio and colleagues on crumpling](https://www.cs.columbia.edu/cg/crumpling/).
5. **Learning.** NoiseBandNet models varying noise spectra, and DDSP-SFX separates transients from other components. These are promising ways to estimate texture and contact controls from material with known provenance. I would first obtain matched, dry recordings of real rebounds and gravel footsteps at several speeds, then compare the hand-tuned controls against learned controls at fixed event times. Preserve the explicit event clock in both cases. [NoiseBandNet](https://arxiv.org/abs/2307.08007) and [DDSP-SFX](https://www.dafx.de/paper-archive/2024/papers/DAFx24_paper_51.pdf).

## What the experiment establishes

The original Build 42 comparison mixed hand selection, recorded material and different amounts of editing time. The two keeps without Field did not establish a ceiling on the synthesizer. This experiment isolates a smaller question. Can these six events now be generated automatically from native procedural voices without any reference playback?

- I tested 18 descriptions in Core and Full, including the six original prompts with seed 41, six variants with seed 847 and six stress cases with seed 5311. Each used six internal edit passes. The stress group became development material when two misses prompted fixes. It is unsuitable for a held-out success rate.
- The six original cases chose the new keys across three additional seeds on Core. The first seed on Full gave identical WAVs to Core on those six. All other 14 original automatic WAVs matched Build 42 exactly. Across the two additional wordings per sound, ten matched between editions. For the other two, the basketball mix and the gravel take differed while keeping the intended source.
- All 60 previously saved cue sheets replayed byte for byte on Full. The 18 new Core takes reprinted exactly from their own sheets. All 18 had finite samples, zero clipped samples and zero reported clicks. Six had loudness warnings and six had high-frequency level-change warnings. See the listening folder for the individual measurements. Loudness matching is for comparison only.
- Pinned Blood 0.0.23 ran Core check, lint, release builds, 14 selected sound tests and 28 selected studio tests. All selected tests passed. Lint reported 42 advisories. No new source files were named. Separate Core bundle checks covered ad hoc signature verification, smoke, Director preview and cancellation, apply and undo, source inventory and direct dependencies. The Full CLI rendered the comparisons. Full qualification, plug-in host tests, hardware testing and an independent listening panel remain open.
- Page tests cover the dry generator including extreme controls, plus the static layer with an overridden page seed. The existing World evolution filter uses prior samples. Arbitrary isolated pages of a moving, filtered mix do not have the same guarantee. The first strict endpoint test detected its residual state. No global effects or earlier synthesis paths were altered.

## Reproduction

Use the candidate CLI or a build from the modified source. Use a fresh destination for each run.

```sh
target/bloodsynth sound model gesture.oil-sizzle Oil.wav 41
target/bloodsynth director new "An egg frying steadily in hot oil in a pan." Egg --seed 41 --passes 6
target/bloodsynth sound edition Egg/Cues.json
target/bloodsynth sound sheet Egg/Cues.json Again.wav
cmp Egg/Take.wav Again.wav
blood test sound --engine native --release -k Material23
blood test studio --engine native --release -k Material23
```

The saved 48 kHz cue sheets are editable. A Build 42 executable predating these sources will not recognize the six new keys. The installed app was left in place.
