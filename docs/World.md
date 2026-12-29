# World voices and spaces

Press **⌘1** to open Cues. Select a layer, then press **Y** to cycle through the 13 World voices. Press **M** in Cues or click the button beside the voice to move from **Source** to **World** to **Material** and back. Drag a control or press **Tab** and use **−** and **+**. Source adjusts gain, pan, pitch, brightness, force and length. World places the listener. Material changes what the sound hits and how that contact evolves. In Timeline, M still mutes a track.

## Start with the cathedral

In **⌘5** choose Local and try the following direction.

> Create a thunderstorm approaching an abandoned cathedral. Start with distant thunder, gradually increase the rain, introduce wind through broken windows, then make a lightning strike hit the bell tower at exactly 12 seconds.

The 18-second score contains 12 editable layers. Two distant rolls approach across the stereo field. First drops give way to driving rain and air through a narrow window. The lightning pulse starts at sample **576,000** on the 48 kHz clock. The tower bell shares that contact, then stone, rafters and reflected thunder follow. This is the strike's start. The loudest sample may fall later.

From a source build, use fresh paths for each print.

```sh
target/bloodsynth foley cathedral 41 > target/Storm.json
target/bloodsynth foley check target/Storm.json
target/bloodsynth foley print target/Storm.json target/Storm.wav
target/bloodsynth foley bloodshot target/Storm.json target/StormLayers
target/bloodsynth director edit target/Storm.json "Make the rain 3 dB quieter" target/StormSoft
```

A different seed changes microscopic events, placement in stereo and the sound of individual layers. It preserves the contact times. Local Director can also rescale the scene. For an exact offset in a different duration, specify both, as in “A 16 second cathedral storm, lightning at sample 511117.” An individual timing edit moves only its named layer. To move the bell and strike together, set the contact when creating the scene.

For a second version, ask Local Director for **“A realistic cathedral thunderstorm at exactly 12 seconds.”** This adds rain on stone and glass, individual return strokes and a bronze bell with paired upper partials in a hall. For a closer comparison, raise just **Evolution** on the original Tower bell. The upper partials decay at different speeds and the bell has extra headroom for resonant spaces. Check gain automation too. A Timeline gain point of 0.5 is unity and 1.0 doubles the amplitude.

## Choose a voice

| Voice | What changes as it plays |
| --- | --- |
| Driving rain | A diffuse bed builds under surface splashes and short, rising liquid resonances |
| Window wind | Flow across a narrow opening shifts the pitch of two air resonances |
| Gale rise | A broader pressure field builds with a moving stereo gust |
| Hearth | A low flame roar and bursts of varying size from individual embers |
| River | Larger air pockets ring longer under a turbulent stream |
| Demolition | A pressure front drives low structural modes and scatters masonry |
| Wood knock | A relatively broad contact excites short, unevenly spaced modes |
| Concrete strike | Low, fast-decaying modes with a longer granular scrape |
| Glass ring | Paired high modes respond to a short, hard contact |
| Steel plate | Inharmonic modes ring longer after the impact |
| Fabric drag | Local tension builds and slips as the fabric moves across the surface |
| Tower bell | Pairs of slowly beating modes surround a deep bell strike |
| Lightning | A direct pressure pulse, short branches and a longer low roll |

Pitch changes the resonant frequencies or the rate of the gesture. Brightness changes contact hardness or noise bandwidth. Force changes level and, for particles, arrival density. For two materials, try “A steel plate hitting a concrete floor” or “Fabric rubbing against wood.” The local planner gives each surface a separate cue at one contact. A hard pair can produce a second bounce.

## Build a contact

In Cues, try **Wood knock** with **Surface** set to **Ceramic**. Compare **Bounce** and **Roll**. Then use **Snow** with **Footsteps**. The same engine handles a sound generated in Blood and a linked recording. A surface adds five damped modes, granular contact noise and a liquid response when wet. Larger objects lower the mode frequencies and extend decay. Native contact on a Sample follows the waveform, so a silent source stays silent. Choosing a specific gesture adds its own contact energy.

| Cue field | Values | What to listen for |
| --- | --- | --- |
| `surface` | 0 Auto, 1 Wood, 2 Stone, 3 Glass, 4 Steel, 5 Cloth, 6 Ceramic, 7 Ice, 8 Leather, 9 Earth, 10 Gravel, 11 Snow, 12 Water, 13 Sheet metal, 14 Window pane, 15 Boards | Hardness, restitution, grain and resonant frequencies. Auto chooses a related surface when another contact control is active. |
| `interaction` | 0 Native, 1 Strike, 2 Bounce, 3 Roll, 4 Scrape, 5 Break, 6 Footsteps | Rebounds lose speed, rolling contacts recur with small variations, scrapes build and release tension, fragments scatter and steps alternate heel and toe. |
| `scale` | 0–1, default 0.5 | Object size. Independent of the picture clock. |
| `roughness` | 0–1, default 0.5 | Contact noise, slipping and irregular rotation |
| `wetness` | 0–1, default 0 | Dampens resonance, shortens bounces and adds splashes |
| `evolution` | 0–1, default 0 | Varies level and spectrum over three time scales. Adds near droplets on Driving rain, broken return strokes on Lightning and split overtones on Tower bell. |

Local Director understands **“Wet gravel footsteps in a tunnel moving left to right,” “Evolving rain on a tin roof in a forest”** and **“A ceramic bowl shattering.”** For edits, try **“Set layer 1 surface to leather,” “Set selected layer interaction to scrape,” “Set layer 1 scale to 0.72”** or **“Put layer 1 in a cavern.”** Use one numeric World change per Local direction. Cues Director proposals can include the fields above on generated layers or edits. Project Director accepts each field as a `cue.set` name, with a numeric value and a zero-based layer index. In the JSON cue sheet these fields are optional. Their neutral defaults leave earlier renders unchanged.

## Listen to a panel

Use **⌘5** with Local and try “Rain on a window pane in an atrium” or “Footsteps on boards in a booth.” In **⌘1**, cycle to Material with **M** and adjust **Surface** while keeping the same seed. Sheet metal, Window pane and Boards use twelve bending modes. Strike position changes which ones ring. Water shortens the ring and groups beads into smaller runs. Footsteps on these surfaces include the heel, weight transfer and sole drag. Roughness brings out more scuff.

To audition five blind A/B pairs, run `target/bloodsynth foley compare target/Pairs` from a source build. Use a new directory. Note your preferences before opening `Reveal.json` or the editable sheets in `Sources`. Each stereo WAV uses a single gain to match integrated loudness within 0.1 LU of its partner. Opening a sheet in Cues restores the original gain.

## Keep the ambience moving

For continuous audition in Cues, select **Driving rain**, **Window wind**, **Hearth**, **River** or **Gale rise** and press **⇧L**. The preview feeds fresh seeded events into a pair of four-second buffers, with a one-second equal-power overlap. For a linked hybrid this audition also overlaps different sections of the local recording. **Space** stops. Ordinary Loop repeats the printed mix.

For a fixed-length background, lengthen the cue in Timeline or make a longer cue sheet. An evolving render follows the cue clock, independent of the playback position or export buffer size. The printed recording plays once from its start. A finite print and the indefinite audition use different sequences. The following commands prepare a two-minute dry voice. Set `evolution` to 0.85 and `surface` to 2 in the JSON before printing to add moving rain on stone.

```sh
target/bloodsynth foley world "Driving rain" 120 > target/Outdoor.json
target/bloodsynth foley print target/Outdoor.json target/Outdoor.wav
```

## Place the listener

The World panel works on earlier Foley voices and recorded layers too. All controls are optional on older JSON cue sheets.

| Cue field | Range and default | Result |
| --- | --- | --- |
| `distance_m` | 1–200 m, default 1 | Softens the direct level and attenuates high frequencies |
| `obstruction` | 0–1, default 0 | Blocks direct sound more strongly than room reflections |
| `room` | 0–1, default 0 | Adds four coupled, damped reflection paths. Larger values increase their level, delay and decay time |
| `blend` | 0–1, default 0.5 | Sets the recording proportion on a linked World voice |
| `environment` | 0 None, 1 Forest, 2 Alley, 3 Tunnel, 4 Cavern, 5 Hall, 6 Workshop, 7 Cabin, 8 Atrium, 9 Booth | The first seven spaces have six directional returns each. Atrium and Booth have eight early paths and an eight-line diffuse tail. Room adds to the late decay. |
| `travel` | −1 to 1, default 0 | Positive moves left to right, negative right to left. The more distant ear receives the signal later and with darker highs. |

Time marks the sound's arrival at the listener. Distance leaves that anchor intact. Room reflections stay within the layer's duration, so lengthen a short one-shot to hear its full return. Game export can apply additional distance through the separate spatial path. These are synthetic material and acoustic models for sound design. The spaces do not use measured impulse responses or a map of a real building.

## Mix in a recording

Select a World voice and use **+ WAV** or **W** to link one local WAV. Adjust **Recording blend** under World. A setting of 0 plays the generator. A setting of 1 plays the recording with short boundary fades, pan, gain and acoustic controls. Between them, recorded transients also drive the generated sound. A short recording plays once and a longer recording ends at the cue boundary. Both endpoints retain the link.

The CLI emits editable JSON. Put the recording beside the cue sheet. The hybrid command stores only its filename. Checking or printing reads the file.

```sh
target/bloodsynth foley world "Window wind" 24 > target/Wind.json
target/bloodsynth foley hybrid "Steel plate" Knock.wav > target/Hybrid.json
target/bloodsynth foley check target/Hybrid.json
target/bloodsynth director edit target/Hybrid.json "Set layer 1 blend to 0.35" target/HybridRevision
```

In this example, supply `target/Knock.wav`. Local Director can reuse a linked Sample with “Blend the selected layer with River.” It cannot take a filesystem path from a prompt. A Kit impact already has two links. Choose a single recorded layer for this operation. A missing, symlinked or invalid recording prevents printing.

## Check the sound engine

```sh
target/bloodsynth foley quality 41 > target/FoleyQuality.json
```

The offline sweep prints each generated voice for one second with default cue controls, then eight layered scenes with the same seed. It renders each case twice and compares the exact stereo sample bits. Each row includes the 48 kHz float WAV's BLAKE3 digest, sample and true peaks, RMS, integrated loudness, DC, clipped samples and abrupt steps. The sweep leaves no WAVs on disk and requires no audio device.

A nonzero result reports an invalid scene, failed print or measurement, unstable repeat, missing cathedral sync or a peak at or below −105 dBFS. The review list separately flags possible overload, abrupt transients and DC above 0.005. Inspect the affected cues before delivery. A designed impact can trigger an abrupt-step flag. These measurements cannot establish realism or replace listening.

During development, the pinned Blood 0.0.23 release build on Apple silicon measured seeds 0, 41, 42 and 999999995. All 296 cases repeated exactly with no silent prints, overloads or flagged steps. The raw seed-41 cathedral print measured −21.46 LUFS and −3.95 dBTP. Native tests isolate its lightning cue and verify silence through sample 575,999 and nonzero pressure on both channels at sample 576,000. These results cover synthetic offline renders.
