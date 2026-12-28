# Bloodsynth 0.0.11 · Mac build 12

Open the Mac build (`target/Bloodsynth.app`) · Mac archive (`target/Bloodsynth-0.0.11-Mac.zip`) · [How to use Project Director](Director-project.md) · [Operations and examples](Director-operations.md)

The implementation, host checks and provider fixtures are written in Blood. The native Mac builds used Blood 0.0.23, linked against macOS frameworks. Named account access uses an external OpenCode installation. Windows remains deferred.

## Try the review workflow

1. Press **⇧⌘O** to open Glasshouse (`target/QA-011/unpacked/Examples/Glasshouse.bloodstudio`). Press **⌘0**, choose **forge**, turn on **Variations** and try the suggested local direction.
2. Compare **A** and **B** with 1 and 2. Pick another proposal with the brackets. Switch **From project** to **From proposal**. Request “Rewind finish”, then **Measure locally**. The proposal remains available.
3. Choose **Use edits**, then **⌥⌘Z** and **⌥⌘Y**. Save with **⇧⌘S**. For a longer example, open Pressure Glass (`target/QA-011/unpacked/Examples/Director/PressureGlass.bloodstudio`) and inspect the layers in **⌘1**.
4. For a connected request, choose **AI models** in Project Director. Check the selected provider, focus and history setting before clicking Send. The optional audio route asks again before sending audio from an unaccepted proposal.

## Verification

Evidence is in QA-011 (`target/QA-011`). The final native logs (`target/QA-011/final-checks`) correspond to the last review and privacy fixes.

| Check | Result |
| --- | --- |
| Compiler and suites | `blood check` passed. 919 of 919 tests passed in both native debug and native release. No skipped, failed or refused tests. Lint reported 41 advisories, none in the Project Director files. |
| Native review | Packaged worker launched, rendered three choices twice, reviewed a pending edit without losing it, checked cancellation state, measured previews and applied a chained proposal. Undo restored the source checkpoint. Redo restored both directions. |
| Model contracts | A disposable Blood mock exercised the OpenCode command and its pipes. A loopback HTTP server tested the audio envelope. Tests covered wrong tickets, invalid fields, provider failures, unrequested tool calls, opt-in history, bounded audio and frozen spatial paths. No real provider used. |
| CLI | All three plans generated editable projects and prints. Replaying each exported plan from Glasshouse reproduced the project and preview byte for byte. Three additional variations matched their Finish bounces. The original file hash stayed unchanged. Frozen Forge and an occupied destination both refused the transaction. |
| Studio | Native launch, minimum-size drawing, pressure, drag, text composition, private file URL round-trip, invalid replacement, Forge, DNA, Finish, Shape and Arrange checks passed. Listening trial data matched the reference. |
| Muted output | Rack replaced its signal 48 times on one output unit, with 145 callbacks and no late callbacks or errors. The transport stopped on the expected frame. Device inventories matched before and after. The stress run completed 210 UI updates, 31 resizes and 10 seeks with no reported late callbacks, allocations, copies or faults. |
| AU, VST3 and CLAP | AU in-process host passed at 44.1, 48 and 96 kHz. Native editor fixtures passed for all three formats. Steinberg passed 47/47. Tracktion pluginval succeeded at strictness 10. CLAP reported 36 passed, 8 skipped, zero failures and zero warnings. |
| Delivery | Source inventory, link maps and real-time IR checks passed. The archive extracted successfully. Local signatures verified and the extracted app passed its Director check. Glasshouse and Sunken Cathedral reproduced their reference bounce directories byte for byte. The 15-layer film package passed Bloodshot preflight. |

## Examples

These are offline measurements. All three preview files passed strict stereo analysis with no detected clicks or clipped samples. The film counts refer to 1080p60 Bloodshot edit preflight. Spatial packages passed game verification.

| Example | Preview | Loudness | True peak | Film frames / clips | Game assets / emitters |
| --- | ---: | ---: | ---: | ---: | ---: |
| Pressure Glass (`target/QA-011/Director/PressureGlass/1/Preview.wav`) | 4.700 s | −18.00 LUFS | −2.87 dBTP | 282 / 8 | 14 / 8 |
| Freight Lift (`target/QA-011/Director/FreightLift/1/Preview.wav`) | 5.774 s | −19.00 LUFS | −3.90 dBTP | 270 / 5 | 11 / 5 |
| Night Wing (`target/QA-011/Director/NightWing/1/Preview.wav`) | 3.500 s | −18.00 LUFS | −4.21 dBTP | 210 / 7 | 13 / 7 |

Freight Lift's 4.5-second cue sheet supplies the film and game outputs. Its longer stereo Mix includes the arrangement and room tail.

## Remaining qualification

Live ChatGPT, Claude, Fortytwo and audio-model quality, physical controllers, Ableton Live and FL Studio sessions, long-duration use, listening by an artist and distribution notarization remain unverified. The standalone editor exposes 78 named operations. The app keeps manual control over external files, devices, other applications and acceptance. This build does not expose every low-level Bloodshot audio routine or every Studio interaction to a model.

## Documentation refresh

The app and ZIP were signed again after the Project Director, provider and VST3 guide updates. All 23 packaged help files matched the source Markdown. The app executable matched the preceding build after removing signatures from scratch copies. The plug-ins and examples matched byte for byte.

The extracted app passed startup and Director checks. The [offline CLI walkthrough](Director-project.md#automation) generated a starter project and three variations. Each preview matched its Finish bounce. The Pressure Glass plan produced the packaged preview and its project reopened successfully.

Use archive.sha256 (`target/QA-011/archive.sha256`) for the current ZIP. The original packaging log records the earlier archive before this help update.
