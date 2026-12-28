# One recording, twelve worlds

Start with the chair from the teaching projects. These commands generate files without starting playback. Use a fresh destination for each print.

```sh
target/bloodsynth lessons target/Lessons
target/bloodsynth world target/Lessons/01-chair/source.wav break target/Window.wav --preset 0
target/bloodsynth world target/Lessons/01-chair/source.wav break target/Timber.wav --preset 1
target/bloodsynth world target/Lessons/01-chair/source.wav creature target/Hatchling.wav --preset 1
```

Each model has three [starting points](world_presets.blood). Put `--preset 0`, `--preset 1` or `--preset 2` first after the output path. Any later control overrides replace the preset value. Omit the preset for neutral defaults. The output is a stereo float WAV at the input rate with the exact selected duration. The JSON receipt includes the source digest, selection, renderer version, starting point, stem and effective controls.

| Scene | 0 | 1 | 2 | Try this |
| --- | --- | --- | --- | --- |
| scrape | Stone drag | Dry brush | Chain skid | Raise grain for a denser surface. Lower pitch for a heavier object. |
| roll | Freight wheel | Loose skate | Flat tyre | Slow motion until you hear the flat spot come around. |
| stick | Door hinge | Shoe squeak | Frozen rope | Raise motion gradually to bring the slips together into a squeal. |
| tear | Canvas | Paper | Packing tape | Lower color to soften the ripping edge. Grain changes the number of fibre clusters. |
| break | Window | Split timber | Ceramic | Color changes floor hardness. Grain sets fragment density. Motion shortens the cascade. |
| engine | Cold idle | Roadster | Tugboat | Raise grain for uneven cylinders. Pitch changes pipe size independently of RPM. |
| gear | Hand winch | Stripped tooth | Turbine | Raise grain to hear a damaged tooth strike and reseat. |
| wind | Canyon | Loose window | Dune | Pitch sets the obstacle tone. Breath opens the high rustle. |
| water | Rivulet | Rock pool | White water | Lower grain for individual drops. Pitch shifts the bubble sizes. |
| fire | Hearth | Bonfire | Last ember | Increase grain for more ignitions and breath for the surrounding wash. |
| cloud | Undertow | Frost | Slow mirror | Motion spreads the fragments through the source. Color lengthens them. Voice follows the original timeline. |
| creature | Cave giant | Hatchling | Night call | Pitch moves the folds. Color changes the tract. Breath, grain and voice control air, rasp and voicing. |

## Change the floor, keep the crack

```sh
target/bloodsynth world chair.wav break crack.wav --trim 2400 98400 --protect --stem detail
target/bloodsynth world chair.wav break tile.wav --preset 0 --trim 2400 98400 --protect --stem bed
target/bloodsynth world chair.wav break wood.wav --preset 1 --trim 2400 98400 --protect --stem bed
target/bloodsynth world chair.wav creature question.wav --trim 2400 98400 --protect --answer 0.1
target/bloodsynth world chair.wav creature reply.wav --preset 1 --trim 2400 98400 --protect --answer 0.88
```

Use a stereo file with at least 98,400 frames. Align the crack and either bed at the same sample and add them at unity. Protect fixes Break's dry detail to the default settings. To retain a custom crack, print that detail once and reuse it. For Creature, Protect fixes the first half to the default question. Answer affects only the reply.

`--trim FIRST END` selects original stereo frames from FIRST up to, excluding, END. `--reverse` reverses the linked selection. Stems are `detail`, `bed` and the default `mix`. Continuous controls run from 0 to 1. Motion, grain, color, pitch and answer default to 0.5. Voice defaults to 0.7, breath to 0.35 and seed to 41. Select another unsigned seed to reroll the details.

## Inside the renderer

[Contact](world_contact.blood) advances friction by distance. Rubber builds tension before release. Paper breaks in clusters. A rolling body takes seven contacts per revolution, with a flat spot and two delayed bearing contacts. [Fracture](world_fracture.blood) starts at the first frame above 16% of the selection peak. A quiet selection uses a synthetic onset. Leave enough room after each attack for the falling pieces. A sharp new contact can retrigger after 320 ms. The dry crack spends its stored energy in irregular fronts and microcracks. Independently damped chips hit the floor in stereo with diminishing rebounds.

[Machines](world_drive.blood) use an integer shaft at 360–3,240 RPM. The engine fires twice per revolution with four different cylinder strengths. Gear has 24 teeth and a defect fixed to the wheel. [Weather](world_population.blood) uses separate clocks for gusts and fast turbulence, rising bubble pitches and clustered ember pops. Cloud reads actual stereo fragments along linked forward or reverse trajectories at up to the original rate. The impact bank admits 20 modes and Cloud admits 12 windows. A full bank skips arrivals and lets active events finish.

[Creature](world_vocal.blood) follows the strongest source channel with a normalized difference pitch estimate at 80 updates per second. A step-corrected glottal excitation passes through moving vowel and nasal resonances. The mouth opens, closes, releases, breathes and inflects a reply. Longer selections introduce contrasting phrases. The result is expressive nonverbal vocalization. The pitch guide assumes one dominant voice.

## Replay and verification

`world`, `world_stem` and [WorldVoice.render](world_v2.blood) use version 2. The original version 1 Mix remains available through `world_legacy` and `world INPUT.wav SCENE OLD.wav --legacy`. Supply the original controls, selection and WAV. Legacy replay accepts Mix only and excludes presets. On the generated lesson 01 chair recording, all twelve default legacy WAVs matched the pre-change release binary byte for byte.

Prepare [WorldVoice](world.blood) off the audio thread and retain the same immutable stereo lane throughout sequential rendering. Limits are 8–384 kHz and 2,880,000 frames. The last block ends with a short fade inside the selection. [Block tests](world_tests.blood) cover partition independence, zero Blood allocations and copies, pitch tracking, protected audio and shaft crossings. [Version 2 tests](world_v2_tests.blood) check all 36 presets, linked channels, stem sums, finite extremes and the fracture attack and tail.

Run `target/bloodsynth world benchmark` in a release build. The [probe](../app/world_bench.blood) measures 375 blocks of 128 frames from a synthetic stereo glide at 48 kHz. It excludes allocation, setup, pitch estimation, metering and disk access. After one warm-up, medians over seven passes ranged from 1.42 to 6.81 ms per second of audio on the development Mac. This measures offline throughput. It does not qualify device scheduling or listener preference.
