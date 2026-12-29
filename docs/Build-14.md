# Bloodsynth 0.1.0 · Mac app build 14

This local Apple silicon preview updates the standalone app. The build 13 archives and plug-ins retain their original versions. The app is signed locally for testing. [Earlier preview results](Preview-0100.md) and [release steps](release.md) describe the original package.

## Director

Run `target/bloodsynth director capabilities` for a JSON inventory. The tested build lists 53 synthetic sounds, 78 reversible project operations, 12 project signals and limits for each editor. Connected project requests receive a list filtered by the frozen desks. Bloodsynth checks proposed operations, input values, locks, render limits and project restoration on the Mac. The [operations reference](Director-operations.md) describes what the editor exposes.

A new connected cue proposal can use 16 layers of up to six seconds each, subject to 48 seconds of combined layer audio. Overlapping layers count separately. When a new design exceeds only that combined budget, Director leaves one layer reaching the latest ending intact and finds the largest common duration cap for the others. Shorter layers and contact times stay in place. The review reports the adjustment. This applies to new synthetic designs, with no extra provider call. Edits, locks, invalid controls and invalid individual lengths retain their existing checks.

Local mode recognizes rain in follow-up edits. Try “Hard rain in a thunderstorm” and then “Make the rain 3 dB quieter.” All non-rain controls should remain identical. Sustained Rainfall now has a gradual attack and release. Re-rendering an older Rainfall cue longer than a second can sound different. Existing WAVs remain unchanged.

## Live ChatGPT checks

The named ChatGPT route used a local demo, text directions and measurements. History sharing was off. The model proposed controls and Bloodsynth rendered the audio locally. No waveform was sent. These are measurements from individual requests on one Mac.

- Project Director produced 11 editable layers, spatial paths and a 20-second Finish master. A second request changed cue 0 from −5 to −8 dB in one operation. Forge stayed frozen. Both previews matched their corresponding bounces and local plan replays. The original demo checksum was unchanged.
- Both masters measured −18.00 LUFS and −1.60 dBTP with zero detected clicks or clipped samples. The first project passed Bloodshot preflight and game verification with 11 emitters and 17 assets.
- The cue editor initially rejected two replies totaling 2,403,360 and 2,478,840 frames. Both rendered with the new local fitting logic in a separate replay test. A fresh live request produced an eight-second, 16-layer take within budget. It measured −20.00 LUFS and −6.91 dBTP with no detected clicks or clipping. Strict analysis flagged its first 20 ms and a high-frequency change near 7.6 seconds. Listen before using that take.
- The three local storm takes, three local project variations and three cassette-finished variations passed strict analysis. A plan replay of a typed brief labels the history entry “Local plan.” Compare the controls, media and audio when the stored description differs.

## Other checks

- Blood 0.0.23 passed `blood check` and 941 native tests in each of debug and release. The 41 lint advisories matched the baseline. The standalone source, linker maps, direct links, callback IR, bundled guides and signatures passed inspection.
- The installed app passed launch and Director worker checks. The native window checks exercised pressure, resizing, keyboard routes, accessibility values, drag and drop. All 1,000 Forge presets produced distinct WAV hashes. The muted Rack exercise completed 48 replacements.
- The baseline audio pass completed 100 muted device restarts, a 62-second history run, ten synthetic save and reopen checks and 180 seconds of offline endurance. The output inventory was unchanged. The final build repeated the Rack check.
- Glasshouse and the three supplied recipe export trees matched the prior build. Seven local film handoffs passed preflight and their game packages verified. An occupied output and a frozen Forge edit were refused.
- The unchanged instruments passed the Audio Unit host and editor checks, all 47 Steinberg tests, pluginval level 10, and 36 CLAP validator checks with eight skips. Testing in Ableton Live and FL Studio, physical MIDI and expressive controllers, listening sessions and other Macs remain open.

Local evidence is under `target/QA-014.noindex`. The Director-Rain folder includes the starter, plans, editable projects and their stereo WAVs. Use Shift-Command-O to open a project and Command-0 to review it. Keep copies before editing.
