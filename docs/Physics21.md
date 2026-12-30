# Build 41 · contact and rolling voices

The new [contact models](../sound/impact21.blood) and [rolling model](../sound/roll21.blood) use the existing editable cue fields. Seeds reproduce the waveform offline. Earlier gesture keys retain their previous assignments. Use native interaction 0. An explicit interaction adds another World response.

| Gesture | Controls and scope |
| --- | --- |
| `gesture.basketball` | One inflated ball contact. Start at pitch and scale 0.5. Use decreasing force and gain across free bounces. Keep object size steady. |
| `gesture.rubber-ball` | One solid contact. Try scale 0.35 on wood or stone. A lighter impact lengthens the loading phase. |
| `gesture.balloon-pop` | One rupture. Leave the initial attack intact. Color changes tear brightness, force changes both pressure and skin noise. |
| `gesture.roll` | Scale below 0.36 models small wheels, 0.36 to below 0.67 a wheeled case, and 0.67 upwards a heavy sphere. Set surface 6 for tile joints, 1 for wood, 15 for boards. Force controls speed, roughness changes loading. Evolution 0 keeps rolling, 0.5 varies speed and 1 slows to a stop. |

## What changed

The basketball uses a compression pulse, structural vibration, a separately timed slip and a weaker cavity response at release. [Katz](https://arxiv.org/abs/0808.3278) describes radiation from an inflated ball on a stiff surface. [Russell’s cavity measurements](https://www.acs.psu.edu/drussell/Publications/Basketball.pdf) informed the frequency groups. The latter used a rod strike so its spectral balance would be inappropriate for a floor bounce. Solid rubber instead uses a short rounded load and recoil. Stiff and soft floors change the contact duration and coupling.

The pop begins with a pressure front, then overlapping short packets with energy around 3 kHz. [Ross and colleagues](https://doi.org/10.20855/ijav.2019.24.41433) associate a broad peak with latex motion. The pressure shape and packet amplitudes here are design choices. Neither balloon failure nor contact stress is solved numerically.

Both sources excite a finite set of early reflections and a dense field of quieter, filtered arrivals. The first prototype was dry. Increasing feedback in the second made the ball sound like a drum struck beside a bell and left a metallic aftersound on the pop. Removing that feedback and reducing the long partials made the thump and short crack easier to hear. The new room is still an approximation and reduces its contribution in an explicit World environment.

For a roll, the integrated speed determines spatial samples along the track, wheel eccentricity and lip crossings. The body and floor respond together. Damping and mode frequencies are tuned. [Rath and Rocchesso](https://interactive-sonification.org/files/RathRocchesso2004-ISF.pdf) discuss velocity, radius and the interaction with surface roughness. [Stoelinga and colleagues](https://ris.utwente.nl/ws/files/6611306/Stoelinga.pdf) motivate including a reflected contribution. Our short returns have fixed lengths. No moving plate boundary is modeled.

## Checks and limits

I listened to the prior ball and pop scenes, the local CC0 basketball tap/catch [88499](https://freesound.org/s/88499/), its cuts, the bench drop [330523](https://freesound.org/s/330523/) and the older resynthesized references. The library's `ref.ball.bounce` is based on a [balloon hitting a wall](licenses/library/Credits.md). I had no matched dry recording of an actual balloon rupture. For rolling I heard the archived skateboard recordings 250384, 433724 and 398883 and toy-car recordings 191172–191174. Those recordings provide contrasting textures, with no matched case or bowling lane available in this check.

An exploratory 16,384-sample left-channel FFT from 512 samples before the first selected peak showed approximately 95% of energy below 165 Hz on the first 88499 contact, 4% on the earlier basketball scene, and 87–88% on three new test performances. This comparison mixes tap/catch and bounce conditions. It only identifies the missing low-frequency component. The [regression tests](../sound/impact21_tests.blood) check broad separation of the two ball types, early and late pop energy, extreme controls, speed and paging. Run in a prepared edition with the pinned toolchain.

```sh
blood test sound --engine native --release -k Edition12 -k Impact21 -k Roll21 -k 'Gesture keys' -k 'Gesture engine'
```

I heard development renders with seeds 41, 97 and 512. The basketball has more weight and the pop has an audible space. A listener can still mistake them for percussion or a slap. The small rubber ball remains woody. The suitcase has audible joints and the sphere a low rolling texture, but a roll by itself does little to identify luggage or a bowling lane. Wheel noise on the smallest setting remains more uniform than the field recordings. These were sighted AI auditions, separate from blind comparison and human ratings. The tests do not measure realism.
