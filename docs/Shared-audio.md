# Shared audio · Bloodsynth 0.12.0 build 29

Use the [same edition](Edition-0120.md) for both builds. Copy the prepared sound package with its generated recording slots into a fresh combined tree. Check a saved project's dependencies with `sound edition PROJECT` before handing off. Build 29 adds procedural rain, gravel and canine voices. Older hosts will need a rebuild to play these keys. See [current checks](Build-29.md).

[Scene editing](Scene-0110.md) resolves each performance to concrete cues on a 48 kHz timeline. The paired Mac source build understands the new procedural gestures, motion and recording treatment. Use a current engine on both sides. For long material use a file print, which streams the full Cues mix or a layer. The in-memory sound API retains its shorter limits.

A studio project stores both the audition and the accepted Cues state. Apply the take before printing Cues. `sound print PROJECT cues MIX.wav` renders the accepted timeline. `sound print PROJECT director TAKE.wav 0` retrieves the first archived B print, which may be an earlier audition. The index is zero based. For a single timeline-aligned stem use `sound print PROJECT layer STEM.wav 0`. A Bloodshot export folder instead carries shorter media, placement in edit.json and credits. See [build 28](Build-28.md) for this release’s verification.

[Recorded models](Field-080.md) and [local matching](Match-080.md) use the same signed 48 kHz clock in both hosts. A field key requires a host rebuilt with the same library. Export a WAV if the other host has an earlier engine.

The [model library](Models-070.md) uses stable names in the shared `sound` package. A captured model carries its numerical parameters with the cue. Rebuild the Mac source wrapper before opening new sheets. Use `./scripts/bloodshot sound synth sound models door` to search, and `./scripts/bloodshot sound sheet` to render. The built-in ordinal catalog is unchanged.

[Eleven new physical actions](Physics-060.md) join the five voices introduced in [0.5.0](Physics-050.md). Rebuild both tools against the same shared package before using new cues. See the [round-trip checks](Build-21.md).

The [Panel example](Sound-030.md) adds glass, boards, changing footfalls, two new spaces and automated layers to the shared rendering checks. Existing sessions keep their earlier surface and room identifiers.

A film can generate sound from a collision, a beat or a saved Bloodsynth project. Bloodshot solves motion. The shared Blood library turns the resulting events into stereo samples. Bloodsynth can open those events as editable layers. A film author can also choose an existing studio mix or one signal from it. The standalone editor still builds and runs without a Bloodshot checkout.

## Try a round trip

1. On the Mac with the combined source build, run the commands below from Bloodshot's upstream folder. The film example writes a cue sheet to standard output. Use a new folder for the experiment.
2. In Bloodsynth press **⌘1**, then **O**, and select `Steel.json`. Listen, change the surface or pan of an impact, then save a copy. To retain a whole session, use **⇧⌘S** from the instrument.
3. In Bloodshot, use `sound sheet` for a cue sheet or saved Timeline and `sound print` for a portable studio session. Choose `finish` for the saved Finish settings or `cues` for the Timeline mix. Use one mastering stage on the final bus.

```sh
mkdir target/Steel
film=$(./scripts/bloodshot sound build steel_drop)
"$film" --cue-sheet > target/Steel/Steel.json
./scripts/bloodshot sound sheet target/Steel/Steel.json target/Steel/Steel.wav
./scripts/bloodshot sound verify steel_drop
```

For the shared commands in the standalone checkout use `target/bloodsynth sound` in place of `./scripts/bloodshot sound`. Use the Mac source wrapper for film commands. The installed standalone Bloodshot binary has its own command set.

## Shared commands

| Arguments after `sound` | Result |
| --- | --- |
| `list` | JSON with 82 generated voices, two recording modes, sample rate, in-memory limit and available signal names. |
| `sheet FILE.json NEW.wav [--master]` | Raw Foley or Timeline audio. Optional linked gain targets −18 LUFS with a −1.5 dBTP ceiling. |
| `print SESSION.bloodstudio SIGNAL NEW.wav [INDEX]` | The complete chosen project signal. Use a new destination. |
| `measure FILE.json [--master]` or `measure SESSION SIGNAL [INDEX]` | In-memory signal report up to 125 seconds. For longer files, render to disk and use the export measurements. |
| `events CUES.json` | Raw cue sheet to JSON with a signed start, frame count and ordered events at 48 kHz. |
| `cues EVENTS.json` | Signed events to an editable raw cue sheet with new sequential IDs. |

Save JSON output beside any referenced WAV files. Conversion rounds timestamps once to the nearest sample. Keep the original sheet for its IDs and original time bases. Use the full studio project to preserve automation, effects, media and mix state. Events carry the generator controls and timing. A file with Timeline edits is rejected by `events` so those edits cannot be silently discarded.

## Select a project signal

| Signals | Index |
| --- | --- |
| `gesture`, `source`, `shape`, `source-shape`, `arrangement`, `source-arrangement`, `forge`, `dna`, `midi` | Omit |
| `rack`, `rack-room`, `cues`, `master`, `mix`, `finish` | Omit. Master targets the Timeline. Finish uses the selected source and saved effects. |
| `layer`, `rack-track`, `director` | Zero-based layer, instrument track or stored Director take. |
| `mix-lane` | Pre-fader lane. 0 FX, 1 voice, 2 music. |

A missing signal or unsupported index fails. No model is invoked by these commands. The film wrapper also provides `sound synth` for the broader Bloodsynth commands, including explicit Director requests. Provider sign-in and sharing rules are the same as in [Director](Director-providers.md).

## How it fits together

The canonical sound package (`sound/README.md` in the source tree) supplies the Foley and World voices. The [Studio reader](../studio/render.blood) provides portable projects. The [Timeline reader](../studio/render_timeline.blood) provides sheets. The film command stages current source from both checkouts in a private build directory and checks that the pinned base audio code agrees. Rebuild both clients after changing shared code. Existing executables retain their compiled version. No network, synth app launch or audio device is required to synthesize a scene.

Direct `sound.render` supports 30-second voices and `sound.mix` supports 120 seconds. The Studio buffer API returns a complete signal up to 129 seconds or declines it. The WAV path streams Cues, Layer, Master and Cues-based Finish up to two hours with the applicable effect tail. Other signals retain their editor limits. Files are 48 kHz stereo float32. Render away from the device callback and the picture draw loop.

Film simulations, picture tools and device windows stay in their own hosts. The two applications do not share a live transport. A saved project or cue sheet is the handoff. The installed instrument plug-ins remain at their earlier build.
