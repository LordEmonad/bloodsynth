# Build 29 verification

Bloodsynth 0.12.0 and the combined Mac Bloodshot host returned identical sound and model inventories. Both native soundtrack tests passed. The Cues renders for six saved projects and eight new welcome sheets matched byte for byte across hosts. The six saved projects also retained their build 28 renders.

These checks cover the tested inputs and [recording edition](Edition-0120.md). Other banks can choose different sources for the same brief. See [shared audio setup](Shared-audio.md) and [build 29 limitations](Build-29.md) before replaying a project.

# Build 28 verification

Bloodsynth 0.11.0 and the isolated combined Mac Bloodshot client passed eight native integration tests. Both hosts returned identical legacy inventories and the same 43,629 model keys. The client rendered 204 cue sheets. The 200 regression prints and four longer or layered examples, including the five-minute Harbour study, matched Bloodsynth byte for byte.

The client also opened the six saved demonstration projects and matched their full Cues outputs. The earlier mute fixture, a full Director print, an individual long-scene stem and a twice-printed recording agreed across hosts. All 75 separate projects in the procedural gesture experiment printed identically from both hosts. The portable pack reader remains a separate prototype.

These checks used a private copy of the combined source built with Blood 0.0.23. No film, library pin or installed Bloodshot tool was replaced. The tests establish deterministic replay for the checked inputs. See [build 28](Build-28.md) for the listening results, timing and current limitations.

# Build 25 verification

The 0.10.0 standalone and combined Mac Bloodshot source build passed eight native integration cases. The legacy inventory and complete 43,604-entry model catalog matched byte for byte. Bloodshot rendered the 197 available first-pass sheets and all 200 revised sheets of the [trial](Trial-0100.md). All 397 WAVs matched the respective Bloodsynth prints exactly. The connected example reopened and its Cues print matched as well.

The regular Bloodshot build refused to replace a tool when its watched film tree changed during compilation. We copied the generated combined workspace to a private build directory, compared its Bloodsynth modules to the release source and built both entry points there with Blood 0.0.23. This exercised the shared source without changing any film or installing another application. See the [release report](Build-25.md) for listening results and limitations.

# Build 24 verification

The 0.9.0 standalone and the combined Mac Bloodshot source build passed the shared checks with eight native integration cases. The legacy list and the full 23,325-model catalog matched byte for byte. Bloodshot independently rendered all 100 final [trial](Trial-090.md) cue sheets. Every WAV matched its standalone print exactly. Bloodshot also reopened the disposable connected gate project and reproduced the Cues preview byte for byte. This exercise used the local source checkout only. It did not install a second application or change any film.

The installed ad hoc signed app opened a fresh session at the stable Applications path. The local **Gate + rain** example produced an eight-layer scene. The Trials view listed six accepted changes. The output recording contained metal contacts, a squeak and rain. **Use take** applied the proposal and **⌘Z** undid the change. The previous private build remains in a rollback directory outside Spotlight. Exact filename and bundle identifier searches each returned just the installed application, and a launch by name passed the smoke check.

## Build 23 verification

Bloodsynth 0.8.0 and the combined Mac Bloodshot source build passed all eight native integration cases after a separate in-progress film example compiled again. The final model catalog with 8,607 keys and the original sound list matched exactly. The combined build was compiled from the same private source tree as the standalone preview.

In both hosts, twelve calibrated cue sheets produced byte-identical WAVs. The test covered a knife, glass, gravel, a zipper, a door, pouring water, a coin, a cat, crickets, thunder, a drill and boiling sauce. A second check replayed all ten local text-brief cue sheets. Those WAVs matched their Director takes byte for byte, including the synthesized rain scene. The Cues print from the disposable connected project matched the standalone preview after reopening. These checks verify repeatability. They do not certify prompt accuracy. See [build 23](Build-23.md).

## Build 22 verification

The 0.7.0 standalone build and a fresh combined Mac source build passed eight Bloodshot integration cases. The legacy sound list and the 2,753-model list matched byte for byte. Thirteen cue-sheet WAVs and both connected project Cues prints matched across hosts. The set included captured resonance and texture, measured references, simulated surfaces, procedural Foley and an ordered sequence. No film checkout was required to run the standalone app. See [build 22](Build-22.md).

## Build 17 verification

Bloodsynth 0.2.0 and the optional Mac Bloodshot source build were tested together on Apple silicon. Use [Shared audio](Shared-audio.md) to repeat a handoff.

## What matched

- Hard Rain returned from a cue sheet through signed sample events to a new cue sheet. Its mastered WAV matched the original byte for byte.
- Cathedral, Lighthouse and the twelve-minute Breakwater session produced identical Finish WAVs in the two builds. The reference audio from build 16 also matched. Hard Rain, Cathedral and Lighthouse passed strict analysis.
- Two runs of the 66 generated voices and eight local Director briefs, using seeds 41 and 151, produced 148 matching results across the two builds. Each case repeated exactly. No silent, failed or over-full-scale print occurred. The analyzer flagged one sharp transient on Hearth at seed 151. It sounds like an ember crackle. It did not clip.
- Steel Drop produced a release click and five contacts. Returning the events to the editor and back kept the dry mix identical. Local Director changed five Steel plate voices to Glass ring with the original timestamps and panning. Both edited and original WAVs matched across hosts. The same film read the edited sheet back at render time.
- The Mac editor and combined source build exposed the same 19 signal names. The combined CLI returned all 120 Project Director operation names. A local thunderstorm brief generated nine layers. These checks used the local planner and saved data. They did not use a signed-in account.

## Checks

| Check | Result |
| --- | --- |
| Bloodsynth native debug and release | 1,031 of 1,031 in each mode |
| Standalone | Source inventory, callback audits, link checks, build, signature and launch checks passed. Spotlight and Launch Services found the expected app. |
| Forge | 1,000 distinct prints, none rejected |
| Bloodshot | Two staging tests and eight combined native tests passed. Both demo cuts verified 300 frames and decoded fully. |
| Demo audio | Both films measured −20.01 LUFS, with no detected clicks or clipping. The high-frequency floor detector flagged the decay following the impacts. Listening and a separate 100 ms level trace showed a fading ring. This remains an automated review finding. |

The full Bloodshot workspace has separate issues. Strict lint stopped on two large structures and three unused bindings in local Afterburn examples. An isolated checkout including the integration and excluding local film drafts passed 1,890 of 1,891 native tests. The failing Metal coplanar-triangle test reproduced separately on unmodified Bloodshot revision `77da20a`. No reference images or thresholds were changed.

## Extending the engine

Put reusable sound generation and sample processing in the [sound package](../sound/README.md). Put saved-session signals in [Studio](../studio/render.blood). Keep camera, collision and device handling in their hosts. Expose any new control to Director explicitly. A change to a host-only feature does not automatically update the other app.

Run both native test suites and compare the reports below from a new directory after rebuilding both clients. The Mac wrapper reads the Bloodsynth checkout indicated by `BLOODSYNTH_ROOT`. Use absolute executable paths for `SYNTH` and `BS`. Keep linked media with the session.

```sh
"$SYNTH" sound list > synth.json
"$BS" sound list > film.json
cmp synth.json film.json
for seed in 41 151
do
  "$SYNTH" foley quality "$seed" > "synth-$seed.json"
  "$BS" sound synth foley quality "$seed" > "film-$seed.json"
  cmp "synth-$seed.json" "film-$seed.json"
done
"$BS" sound test
```

The shared package renders offline. Live transport, device windows and the film solver remain host features. The installed instrument plug-ins were left in place. This run did not exercise physical MIDI devices or a DAW.
