# Bloodsynth 0.4.0 · Build 19

Private Apple silicon preview. The work in this build centers on [local direction](Director-040.md), [listening](Listening-040.md), [masking](Masking-040.md), [taste](Taste-040.md) and the [connected project tools](Director-operations.md). The existing AU, CLAP and VST3 builds remain unchanged. The baseline for comparison is [build 18](Build-18.md).

## The same four seconds

A generated six-layer airlock, seed 41, has a main contact at sample 60000 of 192000. The second request was “Make it darker, wider and heavier.” Both rows start from that same request. The draft is the initial edit before any search. No reference or profile was enabled.

| Trial budget | Renders tried | Improvements kept | Brightness | Width | Punch | LUFS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0.289 | 0.283 | 0.422 | −29.39 |
| 64 | 64 | 8 | 0.201 | 0.397 | 0.477 | −29.66 |
| 96 | 87 | 11 | 0.199 | 0.399 | 0.480 | −29.37 |

All contacts and lengths matched between the draft and the 64-trial result. The 96-trial job reached its work limit. The extra attempts made little difference. The 64-trial command took 1.36 s with 26,820,608 bytes peak resident memory in one release run while other checks were active. Repeating the 64-trial edit reproduced the samples, sheet and report exactly.

The 64-trial take still missed width 0.51 and punch 0.58. A reference run from the seed against this take moved distance from 0.1908 to 0.0284. This is a related synthetic example. Matching an unrelated field recording can be substantially harder. A separate 48-trial speaker pass reduced the estimated loss from 13.76 to 12.44 dB while moving level by less than 0.05 LU. No physical phone was tested.

Four stereo listening copies measured −29.00 LUFS each with no detected clips or clicks. The deeper take has a fuller, longer low impact. The hiss remains prominent and the latch can be hard to distinguish. The reference match is close in broad shape. A matched pair of [rain scenes](Masking-040.md) revealed more distinct footsteps in Crossing. Breakwater gained contrast but the steps still sound pitched and the change in rain is audible. These are listening observations from development. Independent and blind preference tests remain open.

## Connected review

A signed-in ChatGPT session used a disposable Glasshouse project with a numerical width target of 0.47. It requested 32 search trials and inspected the render. In round two it reported 0.117 width, the remaining gap and an estimated 20.8 dB of small-speaker loss. It kept the proposed mix. A separate two-round Breakwater job chose the same preview as the local masking workflow. ChatGPT interpreted text and measurements. Neither check sent a recording. The separate audio provider was tested with a local fixture.

## Project checks

Airlock, PressureGlass, FreightLift, NightWing, Panel and Crossing were each applied to a new Glasshouse session. The reread project, recipe replay and corresponding preview bus were checked. The replayed projects and previews matched byte for byte and the starting project retained its checksum. All six game exports verified. No preview had measured clips or clicks. Airlock and Panel monitor Cues at −25.20 and −42.13 LUFS respectively, below the default delivery range. Check Finish before delivery. The other four previews passed the default analyzer. Bloodshot independently rendered the same Airlock Cues bytes from the saved project.

## Verification scope

The Airlock recipe’s Finish output passed at −18.00 LUFS and −8.66 dBTP. Panel’s Finish output had no clips or clicks at −18.14 LUFS but still failed the high-frequency floor check at 2.5 and 11.8 seconds. These changes in the quiet rain were flagged in build 18 as well. A separate, deliberately difficult Forge reference test changed the Airlock project distance from 58.3 to 56.6 and reopened at exactly 56.6. Eight more trials brought it to 54.0 on the 0–100 display scale.

Both native suites passed 1,077 of 1,077 tests, with no skips or refusals. Check passed. Lint produced 41 advisory messages, the previous count. A separate Mac app copy with a test identifier rendered a 32-trial request. The interface showed four improvements, −20.0 LUFS and −1.9 dBTP. A Prefer B vote in the working profile carried from Cue Director into Project Director. The test session was discarded. A provider fixture verified that one-send permission expired and excluded vote counts and paths. A plan from the signed-in width test replayed offline with identical audio.

Blood 0.0.23 with a private offline cache. The standalone release and native tools passed link-map and real-time IR checks. The workspace and rack checks reported zero late callbacks in those runs. Silent synth and transport stress ran for 120 seconds over 132,915,200 frames. This is a short stress test. Long-session performance, hardware latency, independent realism preferences and DAW host qualification remain open.
