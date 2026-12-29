# Glorb effects in Bloodsynth 0.7.0

Search **Models** for `glorb`, choose an effect and use **Next take** to hear how a new seed changes it. Compare `glorb.underwater.bubble` with `glorb.underwater.bubble-stream`. The stream overlaps many rising chirps at short, irregular intervals. For a submerged scene, place it over `glorb.underwater.hydrophone` and a quieter creak in Cues.

The 58 keys represent individual gestures. Prepend `glorb.` and the group name to each item. For example, the electricity relay is `glorb.electricity.relay`.

| Group | Effects |
| --- | --- |
| underwater | sonar, bubble, bubble-stream, hydrophone, creak |
| insects | cricket, cicada, grasshopper, water-bug |
| weather | gust, thunder, raindrop, hail, lightning |
| glass | ping, shards, rim |
| clockwork | tick, ratchet, spring |
| electricity | arc, hum, relay, charge |
| cave | drip, stone, rumble, wind |
| birds | peep, double-peep, whistle, trill, warble |
| creature | chirp, growl, call, breath |
| cat | meow, mewl, call, trill, purr, hiss |
| foley | knock, step, cloth, paper, impact |
| haptic | tap, click, buzz, thud, rumble |
| pinball | flipper, bumper, ball-roll |
| lofi | vinyl, line-buzz |

**Pitch** shifts oscillators and noise filters, **Color** changes brightness, and **Force** sets the output level. Pan and room remain available through the cue. The source gesture can finish before the end of its allotted window. Repeat or layer short events with different seeds to build longer sequences.

## Adaptation

These effects are native Blood adaptations of [Glorb by Matteo Bassi](https://github.com/bassimatte/glorb/tree/b9feea8020ea9cec8abc6bc85a842aff7ad38304), copyright 2026 Matteo Bassi (bassimat), under the [MIT license](licenses/library/glorb-LICENSE.md). The pinned [mode registry](https://github.com/bassimatte/glorb/blob/b9feea8020ea9cec8abc6bc85a842aff7ad38304/generate.py) dispatches to the [synthesis functions](https://github.com/bassimatte/glorb/blob/b9feea8020ea9cec8abc6bc85a842aff7ad38304/main.py). The selection covers environmental and sound effects. It omits music generators and the original batch renderer.

The port adapts frequency sweeps, oscillator ratios, pulse timing, spectral bands, voice contours and modal decays. Blood supplies its own seeded noise, two-pole filters, echo taps, stereo positioning and output headroom. Offline rendering generates a bounded 48 kHz gesture before selecting its requested page. No external recordings or Python runtime are needed.

The native checks cover all 58 keys, finite stereo output, repeats at arbitrary sample offsets, hard pan, extreme seeds and invalid controls. In a listening pass, the bubble stream had a distinct ripple, the bird warble carried a sequence of short whistles, and the ratchet produced separate clicks. The cat calls sounded closer to a synthesizer than a recorded animal. The cave drip had a regular audible echo. These are stylized starting points for sound design.
