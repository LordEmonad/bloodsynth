# Bloodsynth 0.8.0 · build 23

Private standalone Apple silicon preview for macOS 15 and later. The Mac app and the shared Bloodshot source engine use one field library. Existing AU, VST3 and CLAP installations are unchanged.

## Listen first

Open **⇧⌘L → Models** and search for `knife scrape kitchen`. Press **Return**, then **Space**. Try the tested adjustment and return to base. Use **Find by WAV…** with an isolated recording to look for similar material. **+ Cues** leaves the sound editable on the timeline.

The private listening folder includes a 14-second **Pairs.wav** and **Coin.wav**. The latter plays a real coin drop, the older resonant fit, Director’s attempt to improve the fit, then the field model. The first two bounces explain why starting from the right gesture matters.

See [the library guide](Field-080.md) and [how to read a match](Match-080.md).

## Scope and rights

The field collection adds 5,854 distinct Freesound IDs and 5,854 distinct coefficient strings. It contains 2,836 performed effects from FoleySet and 3,018 short FSD50K references. These are about 4 hours 21 minutes of prepared sound across the five creative families. The previous 2,753 library keys remain, bringing the catalog to 8,607. Alternate seeds do not count as additional recordings.

The two collections have different evidence. [FSD50K](https://zenodo.org/records/4060432) includes licence metadata for individual recordings. Only explicit CC0 entries passed that filter. [FoleySet](https://arxiv.org/abs/2606.25980) describes a CC0-only collection procedure. Its CSV omits a per-clip licence field. Earlier metadata corroborated 449 retained FoleySet entries. The remaining 2,387 rely on the curators’ selection plus screening for contradictory evidence. The review excluded 38 conflicting records, among other exclusions.

The private bank includes short excerpts. Some are staged Foley performances. Recognition can include room tone, edits, background noise and repeated gestures. It does not establish the identity of everything in the recording. The collection credits and preparation records travel with the app. No new distribution rights are asserted. Keep the build private.

Another 2,648 longer recordings passed a preliminary metadata filter. These are unverified candidates outside the build. Future work includes separately installable long-form packs that keep the base install and compiler cache manageable.

## Reconstruction and calibration

All 5,854 compiled models were measured against their prepared recordings. The 17,562 trials used no connected AI. The native library stores about 552 MiB of generated Blood, including the quantized transform data. Recording-specific detail costs space in the app and in compiler intermediates.

| Full collection | Base | Calibrated |
| --- | ---: | ---: |
| Mean waveform SNR in dB | 34.177 | 34.215 |
| Mean match error | 0.004370 | 0.004319 |
| Mean independent check error | 0.000916 | 0.000832 |
| Mean gain-independent shape error | 0.004323 | 0.004304 |
| Mean absolute level difference in dB | 0.01127 | 0.00353 |

The base median SNR was 34.20 dB, with a minimum of 30.82 dB. Director changed tone on 1,908 sounds, adjusted gain alone on 1,772 and kept the base for 2,174. Of those unchanged sounds, 194 had proposals that improved the matching score but lost some waveform accuracy. Calibration gains were generally small. The higher-fidelity reconstruction accounts for most of the resemblance heard here.

In a development comparison of two quantizers on the same 310 pilot excerpts, retaining precise signed coefficients in strong upper bands raised the median SNR from 24.37 to 34.06 dB. Short metallic sounds benefited the most in that trial. The pilot preceded the final rights and quality exclusions.

The reference is the prepared mono excerpt at 48 kHz, duplicated across both channels and peak-adjusted to −3 dBFS. Playback uses a signed, quantized cosine model. The validation compares the result with the same prepared excerpt. This measures reconstruction of known material. It cannot establish realism for a new request.

## Search by example

With 5,854 entries, Director recovered the source ID for 512 of 512 clean excerpts and 509 of 512 altered captures. Each query used audio only. Each test auditions six real renders after searching all signatures. The three altered misses selected a different door take (627769 → 627768), clock (429113 → 429112) and car start (141534 → 141530). The evenly spaced set depends on the final bank order, so the two collection sizes are separate experiments.

The initial 5,859-source bank contained five pairs of distinct uploads with identical lookup signatures and lengths. Their largest sample difference was below 0.00037 of full scale. These pairs included three footstep clips, pouring and a metallic strike. We kept one ID per pair and rebuilt the index and calibrations. Every remaining combination of signature and length is distinct. Related takes can still exist.

The initial timing heuristic sometimes returned a vehicle when given shortened footsteps. In the 3,839-recording development bank the revised comparison raised exact source recovery from 247 to 255 of 256 altered captures. Excluding overlapping IDs, an additional 240 clips improved from 236 to 238. The altered inputs used the first 89% of the original frame count at 1.02× speed, with a one-pole filter and lower gain. These are repeatable distortions of known sources. A library that lacks the requested sound can still suggest an unrelated candidate.

## When the target is missing

The [original glass experiment](Modal-070.md) used Freesound 178177. Its recording is absent from the field bank. Using the same prepared WAV as in 0.7, the finder picked 178178, a second clink from the same recordist. It rings for only 1.58 seconds against a 3.47-second target. The warning to check the length was right. After 24 local trials the match error fell from 0.23500 to 0.23202. Two changes survived.

On the same target a fresh resonance fit kept four changes in 24 trials. Error fell from 0.10217 to 0.07924. The fit sustains the note and is closer in pitch, although the initial hit sounds sharper. The finder and the fitter remain separate options. The finder can suggest the right object and still lose most of the decay. This test covers one unseen recording with a close relative in the collection.

## Ten short briefs

Local Director received ten written requests spanning impacts, footsteps, machines, weather and animals with seed 41 and up to six passes. The first run used two field sources and failed to produce a drill. The other seven used older sounds. The search was too literal about adverbs. It also treated the stopping phase of a single motor sound as a separate request.

The revised search uses action words and a small set of listening notes added after checking individual recordings. These describe count, obvious background noise, winding down and whether a motor caught. The same requests now produce ten results with nine field sources. The dog barks twice. The gravel has irregular crunches. The wooden coin impact has a short metallic rattle. A quiet cat call still has a distinct peak. Rain on a window still returns a synthesized roof scene. A single tag cannot establish the age of a vehicle or whether a staircase goes up.

The private listening pack includes both runs, the missing result and the final 35-second reel. These cases informed development. Use fresh briefs for independent evaluation.

## Director and app checks

- The 3,839-recording preview's Models window found a kitchen knife by name. Find by WAV chose Freesound 402935 from an anonymous coin-drop example, auditioned six candidates and kept two changes. The Play button produced the repeating metallic contacts in a system loopback recording. The matched cue appeared at the playhead in Cues.
- A live ChatGPT text request was tested on a fresh example project. The brief specified the exact three operations. This verifies tool use, with no test of independent planning. Against the first glass clink, the second kept seven of 24 adjustments. Error fell from 0.10577 to 0.01725 and validation from 0.08243 to 0.00940. The source was unchanged. Reopening the proposed project reproduced the preview exactly.
- The independent comparison pack covers ten harder matches including five older fits. A brighter boiling sound improved. The old coin fit still rings as a single chime. A shifted cat call ends too early, and a leaves fit retained its original controls. No human panel has rated this build.
- The final standalone executable found all twelve source IDs from the prepared examples. Its base WAVs matched the comparison set byte for byte. Replaying the twelve calibrated sheets gave identical sample values with an extra WAV header chunk. In a separate build without the field index or its recordings, each exported Blood instrument reproduced its calibrated WAV byte for byte using the shared renderer and its own coefficients.

## Release verification

| Check | Observation on this Mac |
| --- | --- |
| Compiler | Blood 0.0.23, offline clean source snapshot. All six link maps and three real-time IR audits passed. |
| Native suite | 1,177 of 1,177 passed in release and in debug. Check passed. The 41 lint advisories match the previous preview byte for byte. |
| Catalog | 8,607 library keys and 82 legacy names. Director lists 8,689 choices and 131 project operations. |
| Batch playback | 8,990 renders and 1,030,864,093 frames in 48.77 seconds. No near-silent or over-full-scale results. Maximum resident set was 637,173,760 bytes during the exhaustive pass. |
| Single query | A warm command-line search for `walking gravel` took 0.01 seconds. A local search and six trials for the prepared coin WAV took 0.12 seconds, with 16,498,688 bytes peak resident memory for that process. These are individual observations with other work running. |
| Offline exercise | Forge produced 1,000 distinct WAV hashes without a rejection. A separate 120-second silent endurance run completed 343,161 blocks and 127,057,920 frames. |
| Interface | Window, picture, proof, workspace and Director checks passed. The listening fixture matched exactly. The workspace test covered 23 Rack edits, 23 Mix visits and 12 master comparisons. |
| Projects | Glasshouse and three proposed edits passed strict master and game delivery checks. Replaying PressureGlass, FreightLift and NightWing reproduced the exact proposed projects and previews. The base project digest stayed unchanged. |
| Recall | Ten synthetic keeps reopened with their saved attacks and boundaries. No microphone was opened. |
| Muted stress | The app drove 210 interface updates, 31 resizes and 10 seeks. The last trace recorded 343 audio callbacks, zero late callbacks, zero allocations, zero copies and zero faults. The deliberate overload dropped 192 submissions and all 80 accepted submissions retired. The device matrix was unchanged. |

The source checkout includes the acceptance ledger in `docs/roadmap.csv` and the shared-host results in `docs/Shared-audio-checks.md`.
