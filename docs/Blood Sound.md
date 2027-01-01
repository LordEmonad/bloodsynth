# Blood Sound in Bloodsynth

**Core 0.23.0 · Build 45** brings the Rack to 1,708 choices. All 1,595 additions run offline with no recording packs. Each row in the [catalog](Blood%20Sound%20Catalog.csv) gives a stable score key and suggested pitch. A Bloodline page number identifies one of the 717 sounds also available in [Bloodline](https://github.com/LordEmonad/bloodline).

## Play a sound in the Rack

1. Open **Bloodsynth**, press **⌘2** and choose **Sketch**. Press **B** if the bank is hidden.
2. Choose **Models**, **Drums**, **Foley**, **Studio**, **SFX**, **Stage** or **Kits**. **Base** holds all 113 previous slots. **⌘F** searches across sections by name, family or score key. Use **Esc** in the field to clear the search.
3. Select a sound. Press **P** for its home pitch and **Space** to play. The arrows beside the page number reach every sound in a family. Click **FX off** to choose a finish. Click **Back** or press **Esc** to close the picker.
4. Save a project or score, drag a WAV or export stems. Use build 45 for Studio, SFX, Stage, Kits and the extended finishes. The new sounds live in the Rack. The recording library and Director retain their own indexes.

## What the directory contains

| Section | Choices | Contents |
|---|---:|---|
| Models | 117 | 77 catalog instruments, 12 keyboard and cello presets, 18 direct or amplified guitar and bass settings, 10 horn phrasings |
| Drums | 530 | 41 pieces in each of 10 kits, 81 fitted hits, 18 second-generation Metal hits, 4 brush gestures and 17 pads |
| Foley | 70 | 10 switches, 18 tactile effects and impacts, 10 whooshes, 13 kit slots, 9 hardware effects and 10 spring movements |
| Studio | 96 | 9 pianos, 4 electric keyboards, 17 organ and related settings, 8 acoustic guitars, 9 guitar rigs, 9 bass rigs, 10 vocal models, 12 personas and 18 textures |
| SFX | 149 | 84 procedural effects, 10 fire and weather presets, 14 keyboard switches, 13 tactile effects, 6 air movements, 10 body sounds and 12 farts |
| Stage | 59 | 8 bowed and pizzicato settings, 6 plucked instruments, 9 horns and saxophones, 8 woodwinds, 11 mallet and music box settings and 17 percussion instruments |
| Kits | 574 | 41 pieces per variation across 5 studio mixes, 2 jazz mixes and 7 other kit styles |

A Rack choice can be an alternate mix of a drum you already know. For example, compare **Kits → Dry kit → Snare** with **Kits → Produced → Snare**. The two entries use different signal processing.

The 1,595 choices include all 88 entries in the upstream instrument catalog. The 112 effects in the procedural catalog include 18 taps and 10 whooshes already available in Foley. Studio personas sing a vowel in the Rack. Use Sound Lab for text. Physical models synthesize audio from simulated vibration, resonance and airflow. There are no 3D instrument meshes.

## Finishes

Click the current finish below the family list. **H** marks hybrid capture. Bloodsynth restores the choice with your project. Score JSON can store the matching number in the `finish` field of a Blood Sound track. The first twelve settings are also available in Bloodline.

| Number | Sound | Number | Sound | Number | Sound |
|---:|---|---:|---|---:|---|
| 0 | FX off | 21 | H · Ballad | 42 | Discrete |
| 1 | 30th Street | 22 | H · Wood club | 43 | Jazz desk |
| 2 | Vanguard | 23 | H · Intimate | 44 | Metal desk |
| 3 | Dry booth | 24 | H · Ensemble | 45 | Air desk |
| 4 | Maida Vale | 25 | H · Hall | 46 | Tape 15 |
| 5 | Maida IR | 26 | H · Sanctuary | 47 | Warm 15 |
| 6 | St Margaret | 27 | H · Stage | 48 | Tape 30 |
| 7 | Guildhall | 28 | Plate | 49 | Clear 30 |
| 8 | Heslington | 29 | Horn plate | 50 | Live jazz |
| 9 | Ampex 300 | 30 | Snare plate | 51 | Chamber |
| 10 | Ampex 350 | 31 | Vocal plate | 52 | Punch |
| 11 | Clean 30 ips | 32 | Noir plate | 53 | Acoustic |
| 12 | Wood jazz | 33 | Warm tile | 54 | Wood room |
| 13 | Ballad | 34 | Bright tile | 55 | Club room |
| 14 | Wood club | 35 | Plaster | 56 | Big studio |
| 15 | Intimate | 36 | Wide halo | 57 | Chamber hall |
| 16 | Ensemble | 37 | Dual spring | 58 | Stone room |
| 17 | Hall | 38 | Triple spring | 59 | Tight drums |
| 18 | Sanctuary | 39 | Dark spring | 60 | Vari-Mu |
| 19 | Stage | 40 | Short drip | 61 | VCA glue |
| 20 | H · Wood jazz | 41 | Clean desk | 62 | Opto glue |

## Source coverage

The [inventory](Blood%20Sound%20Inventory.csv) lists all 927 distinct paths across the three revisions reviewed. Bloodsynth combines synthesis code from [main 7d1dd4f](https://github.com/anomalyco/blood-sound/tree/7d1dd4fb898e7c03c45ca21febad1ba512192d9c), [studio drums and mallets 0ce1f5a](https://github.com/anomalyco/blood-sound/tree/0ce1f5ace0e3f2d898b067946d611320c303ef53), [studio strings, horns and winds f635ae5](https://github.com/anomalyco/blood-sound/tree/f635ae5fb75b25ef11081798df9e8a5e939c4ec3). The last two were feature branches when reviewed. The sound engines run offline.

The repository has no raw sample pack. The synthesis tables and measured responses are embedded. The bank includes the high-gain guitar, lead guitar, picked bass and Metal kit found in the code. Example scores, demo music, development harnesses, fitting experiments and external speech recognition models are outside the installed bank. The [upstream license](../pkg/sounds/LICENSE) and [data credits](../pkg/sounds/THIRD-PARTY-NOTICES.md) also ship in the developer bundle.

## Sound Lab

After the [Core build setup](../README.md#build-the-mac-app), run these commands from the repository root. Sound Lab is a separate offline executable. Use your own input WAV and a fresh output path.

```sh
blood build sounds_cli.lab.main --release -o target/sound-lab
target/sound-lab instruments --json
target/sound-lab sfx --list --json
target/sound-lab sfx tight_blast target/blast.wav
target/sound-lab speak "hello" target/hello.wav --persona neutral
target/sound-lab clean take.wav target/clean.wav --preset room_rescue
target/sound-lab mod target/clean.wav target/double.wav --preset double
target/sound-lab repair take.wav target/repaired.wav --preset studio_spoken
```

- **Repair** supports transparent, studio_spoken, warm_spoken, heavy_wet and harsh. Use a separate output path.
- **Clean** supports raw, institute, institute_soft, narrator, warm_narrator, singing_clean, room_rescue and percussive.
- **Mod** supports tune_natural, tune_firm, deeper, brighter, octave_down, harmony_third, double, vocoder, whisper and phone.

The standalone [live keyboard](https://github.com/anomalyco/blood-sound/tree/7d1dd4fb898e7c03c45ca21febad1ba512192d9c/live) and [web studio](https://github.com/anomalyco/blood-sound/tree/7d1dd4fb898e7c03c45ca21febad1ba512192d9c/studio) remain separate upstream projects. Neither is needed for the Rack. The [inventory](Blood%20Sound%20Inventory.csv) covers the full upstream review, including development files outside the public Core build.

## Counting and checks

The count describes selectable presets. In the Apple silicon Core build, all 1,595 new keys rendered non-silent stereo stems at 48 kHz. An isolated strike with a half-second gate at each suggested pitch produced 1,579 distinct audio previews. Fifteen percussion pieces shared by the brush and stick mixes and one guitar tone matched across two settings. The labels and score keys stay separate so each kit can be browsed in full. This comparison does not measure every possible performance or pitch.
