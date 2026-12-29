# Bloodsynth 0.2.0 · Build 16

Private Mac preview for Apple silicon and macOS 15 or later. The standalone app, engine and native test code use Blood 0.0.23. The separately installed AU, VST3 and CLAP instruments retain their existing 0.2.0 builds. This is early development software. Work on copies of important projects and keep the old source media.

## Try a full sound-design session

1. Open a copy of **Glasshouse** or another example with **⇧⌘O**. Open Project Director with **⌘0**. Use **Open plan** and choose [Breakwater](../fixtures/Director/Breakwater.json). The reusable plan replaces the proposal's cues with a twelve-minute scene, runs its effects and stages a complete stereo WAV. Allow about 277 MB for that file.
2. Listen from 6:54. Steps cross the pier before lightning strikes at exactly 7:00. The 20-second monitor includes the effects before the long-form loudness adjustment. Read the full delivery figures under the tool observations.
3. Choose **Keep files** to retain the completed WAV and reports. **Use edits** applies the proposal. **⌥⌘Z** at the instrument undoes it. Save a new studio project to keep an editable copy.
4. Open [Timeline](Timeline.md) with **⌘T**. Drag across the strike and press **L** to loop. Open **Rack** with **⌘2**. The window title identifies the preview still running. **Space** stops it. See [Playback](Playback.md) for the precise handoff and stop rules.
5. In [Project Director](Director-project.md), try a named text model with **AI calls · 2**. Ask it to raise only the Lightning layer by 0.6 dB, keep its exact onset, measure that layer and review headroom. Compare the proposal and check the operation list before applying.

To reproduce the offline session from the repository root, use fresh paths.

```sh
target/bloodsynth project example target/PierBase.bloodstudio
target/bloodsynth director project run target/PierBase.bloodstudio target/Pier \
  --plan fixtures/Director/Breakwater.json
target/bloodsynth project check target/Pier/1/Project.bloodstudio
```

The WAV is in `target/Pier/1/Tools/30.wav`. The matching `30-levels.json` reports achieved loudness, true peak and whether peak protection limited the gain. Do not substitute the short `Preview.wav` for the complete file.

## Evidence from this Mac

| Check | Observed result |
| --- | --- |
| Release checks | All 1,017 native tests passed in both debug and release. Blood check and lint completed. All three real-time code audits and six link map checks passed. Apple’s strict Audio Unit validator passed. |
| Replay | Five saved plans reproduced their stereo previews byte for byte. The full Breakwater export and the separate Hard Rain render also matched on replay. |
| Two-hour generated rain | 345,600,000 stereo frames. The measured master reached −18.0 LUFS with −5.95 dBTP and no clipped samples. The separate FFmpeg EBU scan measured −18.0 LUFS and −5.4 dBFS true peak with its own interpolator. |
| Long recording | At neutral settings, a two-hour linked float WAV round-tripped byte for byte. The file was 2,764,800,058 bytes. Peak resident memory in that copy test was about 95 MB. |
| Finish | A ten-minute render using the entire effects chain included the two-second echo tail. Its 602 seconds measured −18 LUFS and −7.84 dBTP. A separate test compared the streaming and contiguous paths across uneven blocks. |
| Breakwater | First mix reached only −27.1 LUFS under the peak ceiling. After rebalancing the transient and ambience, the full 34,560,000-frame export measured −18.0 LUFS and −2.27 dBTP with no clipped samples. Independent full decode measured −18.0 LUFS and −2.2 dBFS true peak. |
| Live ChatGPT | A first lighthouse reply failed validation. A retry built an eight-layer scene with its bolt at 8.000 s. A follow-up exposed omitted layer indexes targeting layer zero. After the fix, only the requested rain and lightning changed. On Breakwater, a separate two-call request changed only the Lightning gain from −15 to −14.4 dB at frame 20,160,000 and reviewed the isolated signal. The provider received text and measurements. |
| Core Audio | A muted synthetic transfer probe used a single output across 64 handoffs, 204 callbacks and 103,936 delivered frames. No late callbacks, output energy or errors were recorded in that probe. |
| GarageBand | The installed AU loaded on a one-note MIDI region. The project was saved, closed and reopened with Bloodsynth still in its instrument slot. A stereo 44.1 kHz, 16-bit WAV and a second AAC export after reopening both contained signal. The WAV had zero measured clips and clicks. These were offline exports, not a live performance or automation test. |

## Limits that matter

- Timeline and generated cues reach two hours. Long recordings use 48 kHz stereo float32 WAV with a supported RIFF layout. For links above 128 MiB per file or the project budget, save Timeline JSON beside the recordings. Retain the media along with the JSON. Portable projects and recovery do not embed arbitrarily large source files.
- The short Cue Director, Mix, Arrange, game package, source tools and MIDI performance still have their own duration limits. Use Project Director for long-form edits. [Operations](Director-operations.md) lists the 120 supported actions. Account management, file selection, recording permissions, device routing, host controls, human review and arbitrary command execution stay outside generated plans.
- A review is a proposal. Models can return invalid plans or miss the intended sound. An improved meter result cannot establish realism. Try a listening comparison on your monitoring system before committing.
- No Live, FL Studio, Logic, external MIDI controller, multi-hour interactive editing session or full production migration has been qualified here. The separate eight-hour endurance test was started on an earlier build. No overnight result is claimed for build 16. Distribution signing, notarization and a public release are still pending.
