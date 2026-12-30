# Three new contact models

Each [model](../sound/contact22.blood) renders one impact from the cue seed and the 48 kHz sample clock. Use interaction 0. Space repeated bounces with separate cues and reduce the gain and force as the ball loses height. Keep pitch and scale steady. Saved [Build 41 gestures](Physics21.md) keep their original renderers.

| Key | Duration | Starting controls | What changes |
| --- | ---: | --- | --- |
| `gesture.court-bounce` | 700 ms | pitch 0.5, scale 0.5, force 0.8 | A rounded pressure stroke and short air noise lead into the cavity resonance. The direct and floor-reflected paths change phase as the ball leaves the ground. |
| `gesture.rubber-rebound` | 480 ms | pitch 0.5, scale 0.35, force 0.8 | A shorter load gives way to a falling elastic resonance. Grip varies with the seed and surface. |
| `gesture.latex-burst` | 800 ms | pitch 0.5, scale 0.54, force 0.91, zero fade-in | Two spreading tears, turbulent airflow and a strip losing tension follow a pressure pulse. Color changes the tear and air levels. |

The floor and moving resonances are approximations. An explicit World environment reduces the local reflections. The new models contain no sampled audio.

## Listening and measurements

I compared the old development sheets 23, R25 and 12 at their saved settings with versions changing only the gesture key. I also tried synthetic sequences at starting seeds 104770, 97 and 512. These were prompt-aware AI auditions of peak-scaled 24 kHz mono conversions, without blind guesses or human ratings.

The basketball lost much of the hard knock. I heard more spring in the release, though three isolated contacts still resemble percussion. A stronger squeak in an earlier attempt sounded cartoonish. The small ball sounded less wooden but still plasticky. The balloon changed from a slap to a brighter crack with a short tail. It could pass for a cap gun. I had no matched recording of a dry balloon burst. The earlier `ref.balloon.burst` was already resynthesized.

For the first basketball contact I used a 16,384-sample left-channel FFT starting 512 samples before the selected peak, at 48 kHz. The low band includes bins 0 through 55. Values are approximate.

| Source | Strongest low bin | Low share of energy |
| --- | ---: | ---: |
| Local [CC0 basketball tap and catch 88499](licenses/field/Extended.md) | 108 Hz | 95.3% |
| Development 23, Build 41 | 134 Hz | 86.1% |
| Same sheet with `gesture.court-bounce` | 102 Hz | 93.6% |

The recording is a tap and catch. It checks the scale of the pressure response. It cannot establish a convincing floor bounce or identify an object for a listener.

## Recall and checks

A disposable Core workspace used Blood 0.0.23 offline. A Blood probe rendered the three old sheets through `sound.mix`. Their stereo float32 samples matched the saved WAV payloads byte for byte. The two WAV writers use different headers of 44 and 58 bytes. This checks these three performances only.

The [contact tests](../sound/contact22_tests.blood) cover the original key dispatch, low-band separation, transient and tail energy, extreme controls and pages crossing the attack, early reflections and release. The eight tests selected below passed in both native profiles. The reduced workspace passed check and lint showed no finding in the new contact files.

```sh
blood test sound --engine native -k Contact22 -k Impact21 -k 'Gesture keys' -k 'Gesture engine'
blood test sound --engine native --release -k Contact22 -k Impact21 -k 'Gesture keys' -k 'Gesture engine'
```
