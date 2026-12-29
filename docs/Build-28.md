# Bloodsynth 0.11.0 · Build 28

Private Apple silicon preview, tested on one M3 Pro with 18 GB. Start with [Directing a scene](Scene-0110.md). Use the plan to check who does what, apply the take, and save an editable project before exporting. The five-minute mode is experimental. Human recognition, sustained production use and live provider behavior remain open.

## What changed in the editor

- Return now uses the local composition path for new scenes. Explicit Compose always requests a new scene. Return can still recognize an edit or a variation. Select Continue to extend time or Revise to target the selected performance.
- A fresh score starts with its own mixer and motion. A revision retains the processing of its source. Application verifies the source revision. Saving stores the scene with its take, cue links, processing and review. A self-contained previous cue sheet can supply one undo after reopening.
- The normal Director field, local helper and take controls ran a roof-and-dog check. Return and Compose at seed 41 agreed. A lock prevented the attempted change. Moving just the second bark gave the expected change on the timeline. Applying, undoing, redoing, declining a stale apply, cancelling and decoding the saved data preserved the expected mixes.
- The inherited mute reproduction now has the same WAV for the chosen dog, its saved Director print and its Cues print. In another test the rain stem remained identical when the second bark moved half a second. An eleven-second continuation preserved the original eight seconds sample for sample.
- The editor exposes findings, plan and layer selection, solo, locks, level-matched audition and a short difference signal. A plan row measures scheduled time. A recorded attack can be later than the marker. A single recording can contain several contacts. Solo and listen before counting them.

## Repeated and unfamiliar directions

All tests ran locally without a provider. The known set used 200 briefs at seed 41 with six passes. Each output counts once in each column. The gate includes loudness, true peak, correlation, offset, clipping and edge checks. Family is a single label. Neither score measures whether a listener can follow a story.

| Known set | Rendered | Right family | Passed technical checks | Different WAVs within route |
| --- | ---: | ---: | ---: | ---: |
| Build 27 default | 199 | 103 | 190 | 148 |
| Build 27 Compose | 200 | 184 | 192 | 200 |
| Build 28 first candidate, either route | 200 | 192 | 194 | 200 |

The first candidate matched across both routes on all 200 WAVs. Six fell below the loudness target. The initial sealed material contained 150 single-family prompts and 30 mixed scenes. Each route returned 157 of 180 prints. Compose matched 123 of 150 simple labels, default matched 120. Technical passes were 151 and 149 respectively. No clipping or flagged abrupt edges occurred in those sets.

For the mixed scenes, the first Compose plans supported 47 of 83 specified details, with complete evidence in 9 of 30 stories. Of 60 contrasts, 46 pairs rendered both sides. A review of plans and controls found the requested property in 28 complete pairs, missed it in 14, and could not resolve four. Three seeds tested availability, including two reversed orders. Repeating an opened prompt is a regression test. Only the initial results above were sealed.

## Rechecks after listening

With the revised planner, all 200 known prompts produced identical WAVs across both routes. Both had 192 correct labels and 194 technical passes. After the same prompts were opened for development, 158 of 180 previously unfamiliar directions rendered per route, with 155 identical WAVs. The simple-label counts stayed at 123 and 120. The two routes had 152 and 150 technical passes respectively. Of 60 pairs, 48 now had both prints and 31 showed the intended property. A corrected rest measured exactly 96,000 silent sample frames.

We also exercised 13 successful CC0-restricted scenes using 24 recording IDs. None matched the archive’s attribution-required list. The two attempts to pin prohibited sources were refused. A rendered cue now retains its internal parent keys through a second print, copying, re-linking and a save. Previously flattened files without source keys remain untraceable from audio alone. See [the credits workflow](Scene-0110.md#keep-recording-credits).

## What we heard

These are agent observations of decoded audio. No recordings went to outside listeners. In a masked comparison of ten matched pairs the early candidate won five, build 27 won two, and three tied. Against the draft, the final version won once, the draft twice, and seven tied. Two further comparisons lacked usable pairs. No claim about human preference follows from that sample.

- The workshop van has a continuous rain texture and two distinct dog calls near four seconds. The latch reads clearly. The engine changes state abruptly and its early lateral movement is subtle.
- The two-minute farm gives distinct rain, dog, motorcycle, metal and spacecraft passages. Contacts can sound pitched, separated by overly clean gaps or masked by neighboring effects. The barn and vehicle changes still need editorial attention.
- Listening caught four audible barks where the plan showed two. Source selection now checks short candidate excerpts for extra pulses. A spoken slate audible in an early five-minute print was removed from automatic selection. Automatic screening cannot certify the contents of every field recording.
- Whole-scene review can identify missing linked cues, masked or faint events, unintended signal in a reserved rest, room changes and long gaps. The late masked-contact test kept all earlier samples intact after a level repair. The repaired contact remained faint and the report kept that warning. The review missed all 15 rendered mixed cases whose first plans lacked support for one or more required details. Always compare the plan to the brief.

## Performance and scope

The release executable repeated the two-minute Farm scene 31 times with review off and 31 times at six passes, alternating settings while compilation and other checks ran. The first pair took 7.60 and 7.39 seconds. Across the next 30 per setting, the CLI medians were 6.77 and 7.00 seconds. The p95 values were 13.42 and 11.53 seconds. These include separate process launches and disk output. The smaller p95 for review does not establish a performance advantage. Each setting reproduced its own print exactly. The reviewed version kept four local level changes.

On the familiar 200, release CLI p95 was 0.622 seconds for default and 0.640 seconds for Compose. All 920 available outputs across the six repeated sets matched the corresponding revised candidate. The other 80 requests did not produce a valid pair of draft and final renders. The six sets include both routes for 200 known, 180 previously unfamiliar and 120 contrast requests.

A 50-cycle in-app diagnostic rotated among the five families. Every cycle created and applied a take, serialized and decoded the project in memory, and compared the restored mix. Request latency was 328.5 ms median, 631 ms p95 and 746 ms maximum. These are field-to-paint measurements on a running session, excluding subsequent serialization and comparison.

A separate five-minute run accepted 48 events and 199 editable cues. The provisional opening arrived at 346 ms and the full result at 8.844 seconds. A final-event edit took 3.961 seconds, above the three-second goal. The longest measured poll was 163 ms. Serializing 346,320,251 bytes took 503 ms and decoding took 363 ms. Five independently rendered ranges agreed with the full print, including a late seek. The material before the edited event was unchanged. The saved project restored undo and redo.

These timings describe individual runs during development. Under concurrent builds and repeated macOS footprint sampling, another run took 8.875 seconds to create and 9.139 seconds to revise. The sampled app plus worker footprint reached 2.46 GiB during the diagnostic, which retains original and reopened projects for comparison. This exceeded the two-GiB goal. We did not establish a sustained memory ceiling or a percentile for long edits. Full comparison buffers remain resident. Short playback windows reduce transfer size, while complete A/B review and saving can still require considerable memory. The five-minute mode has a 512-cue ceiling. A 96-action request and a ten-minute request were refused. The manual two-hour Timeline remains separate.

On the final executable during compilation, all 50 short cycles passed again at 292.5 ms median and 726 ms p95. The five-minute retest offered its draft in 243 ms, finished in 13.875 seconds, and edited in 3.387 seconds. It passed the same restore, seek and history checks. macOS reported process peak footprints of 4.15 GiB over the repeated diagnostic and 2.51 GiB over the long diagnostic. These are whole test-process peaks including window, helper orchestration, repeated serialization and other checks. They are not an idle app measurement. Save frequently and check memory during extended sessions.

## Delivery and recovery

Project Director accepts [nine scene operations](Director-operations.md) for inspecting, moving, placing, adjusting, pinning and repairing. Local replay used disposable projects and fixed plans. Review excerpts can end before the full soundtrack. For delivery, print Cues or the complete Director signal. Soloed stems can differ from the route through a muted mixer. The five-minute export included 199 separate stems, a mix, a Bloodshot edit description and recording credits.

A forced output size limit returned an error. Interrupting a long export left a hidden temporary file without publishing a partial destination. The original project hash stayed fixed and the retry matched. This simulated a write failure. It did not fill the Mac’s disk or establish recovery from every interrupted save.

[Motion and source choices](Physics-0110.md) describe the 25 new procedural gestures. The catalog includes 12,587 existing recordings, 28,264 cuts and 2,778 other model keys. Cuts share their parent’s recording and license. The private offline pack experiment remains separate. Keep the supplied credits and check third-party recordings, older printed media and embedded sounds separately.

## Verification boundaries

Blood 0.0.23 passed the offline workspace check. Lint reported 42 advisories with no warnings or errors. The native development and release runs each passed 1,269 tests, split into 583 for Studio, app and sound and 686 for the remaining packages. No tests were skipped. The native window check covered minimum-size rendering, input focus, text composition and accessibility values. The measured listening fixture matched byte for byte. A two-minute silent endurance run passed. The muted instrument test saw 95 callbacks at 44.1 kHz without a fault. The separate Rack and transport checks reported no late callbacks or errors.

The three local plug-in packages were built and checked in isolation. Audio Unit rendered at 44.1, 48 and 96 kHz. The Audio Unit, VST3 and CLAP editor exercises passed. These tests did not install any plug-in. The standalone and plug-in audits examined twelve linker maps.

See the [shared-host checks](Shared-audio-checks.md) and [release procedure](release.md). The offline tests cover a local Mac. They do not cover every keyboard or VoiceOver path, a live text account, a human preference panel, a multi-hour mixed editing session, hardware MIDI latency or recall in a third-party DAW. Older versions can reject new motion data or printed source keys. Save a new copy before editing an older project.
