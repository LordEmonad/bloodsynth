# Bloodsynth 0.21.0 · Build 43

[Build Core](https://github.com/LordEmonad/bloodsynth#build-the-mac-app) · [Try eight effects](Showcase.md) · [Play the Rack](Score.md#browse-the-rack) · [Local ears](Director-project.md#local-ears) · [Release notes](https://github.com/LordEmonad/bloodsynth/blob/main/CHANGELOG.md)

This is a source pre-alpha for Apple silicon Macs. The public [0.12.0 baseline](https://github.com/LordEmonad/bloodsynth/tree/670dbd786b62e86065fdbc5df8c18e719e5f124a) had 23 Rack instruments and 28 generated gestures. Build 43 has 113 instruments in 14 families and 67 generated gestures. These are separate inventories. The 67 gestures are included in the 2,820 library entries in Core. Director also exposes 82 stock sounds.

## What to expect from Director

Offline Director can miss a sound, change the wrong layer or place an event at the wrong time. Start with a single action and check the timing before adding another. For more complex instructions we recommend trying a [connected model](Director-providers.md). Check what will be sent before you use it. A connected model can also make mistakes.

The [development listening trial](Synthesis27.md) used saved text plans and local synthesis. Among ten shuffled pairs the planner preferred the new version seven times, the earlier version once and neither twice. Five proposed revisions were ties under the local scoring rules. The planner knew the designs. This trial cannot establish how much a live account helps or how a new user will rate unfamiliar sounds. Subsequent edits to those effects are examples on known prompts.

## Local verification

The release candidate was built from an exported Git tree on an Apple M3 Pro running macOS 26.5.2. Blood 0.0.23 prepared Core from empty recording slots. The resulting binary reported zero Field recordings and zero cuts. The local checks covered these selections.

| Native release selection | Passed |
| --- | ---: |
| Cinema, Rack and expression | 41 / 41 |
| Sound, motion and generated gestures | 34 / 34 |
| Studio, Director and project review | 90 / 90 |
| Bundle | 4 / 4 |

- Workspace check passed. Lint reported 42 advisories. This was a focused selection. The [Mac Core workflow](https://github.com/LordEmonad/bloodsynth/blob/main/.github/workflows/mac-core.yml) exercises a subset on a fresh runner.
- Two Physics11 tests had assumed that a private recording was installed and that every successful score used library media. They now check recording availability against the installed edition, keep the exclusion of the spoken slate and require valid synthesized contacts for Core fallbacks. All eight Physics11 tests passed in Core.
- The CLI printed the Crossing fixture and rendered all eight showcase sheets. The generated rain scene and its second-bark edit reproduced the earlier saved takes byte for byte. The four new sheets reproduced the selected local float renders. The checks measure reproducibility. Listen for the perceived material and timing yourself.
- The app reported version 0.21.0 and build 43. Local ad hoc signature verification, launch smoke test, Director worker, preview, cancel, apply and undo checks passed. The source inventory and direct-link audit passed.

## Limits and compatibility

Use a copy of an older project and retain its original app. Existing Rack instruments keep their first 23 slots. New voice keys and speaker motion fields can be unknown to older readers. Export a WAV for playback on older builds.

This update includes no private recording packs, provider credentials, installer or notarized binary. The separate Full trial stopped during compilation under disk pressure. Live account performance, Full and Essential builds, plug-in hosts, physical MIDI latency, long sessions and independent listener preference remain unverified for this update.
