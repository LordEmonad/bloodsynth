# Contributing to Bloodsynth

Bloodsynth is in early development. The original code uses the [MIT license](LICENSE). Preserve existing third-party notices.

## Report a bug

Search the repository’s Issues tab for the same problem. If you find a match, add any new details there. Otherwise, open a bug report with the steps, what you expected and what happened instead.

Start with [the Mac build](README.md#build-the-mac-app) and [first session](docs/Start.md). For a sound issue, describe the shortest gesture or sequence that produces it. Include the build, macOS version, interface, host, sample rate, buffer size, transport state and expected result. Mention whether it happens on playback, export or both.

Prefer a synthetic example made with `project example`. Keep real sessions, paths, credentials, provider responses and customer recordings private. Review any saved plan or project for personal text before sharing it.

## Make a change

1. Find the package in the [architecture guide](docs/Architecture.md). Use Blood for product code, tests and tools. Keep the pinned compiler and external cache outside version control.
2. Add a failing test near the code. Cover success and rejection paths. In an editor, check undo, redo, cancel and the previous session after an error. For audio, include a block boundary, a short buffer and the release or stop edge.
3. Keep the default instrument silent. Use offline renders or explicitly muted output for automation. Never change device settings or enable capture for a routine test.
4. Run the focused tests, then the [full verification commands](README.md#verify-the-build). Review lint output. For render, plug-in or packaging changes, follow the [release procedure](docs/release.md) in a fresh directory.
5. Describe what changed, which tests ran and what still needs a listener or real hardware. Update relevant guides and the [roadmap](docs/roadmap.csv). Include the origin and settings for any new fixture.

Preserve existing reference outputs on a mismatch. Investigate the first differing frame, event or field. The inventory checks the two approved interface illustrations by digest. Review any replacements and their provenance before changing that list.

## Test boundaries

Run account tests against disposable local fixtures. Live requests require the tester's own explicit consent. Keep host installation, microphone tests and physical loopbacks separate from offline qualification. See [the current evidence](docs/Preview-0100.md) for what has been exercised.
