# Contributing to Bloodsynth

Bloodsynth is in early development. The original code uses the [MIT license](LICENSE). Preserve existing third-party notices.

## Report a bug

Try [the ten-minute test](docs/Alpha.md). **⇧⌘I** in Director saves an optional local feedback file. Review it before sharing. For private information or suspected vulnerabilities see [security reporting](SECURITY.md). Follow the [community guidelines](CODE_OF_CONDUCT.md).

When testing through GitHub, search the repository’s Issues tab for the same problem. If you find a match, add any new details there. Otherwise, open a bug report with the steps, what you expected and what happened instead.

Start with [the Mac build](README.md#build-the-mac-app) and [first session](docs/Start.md). For a sound issue, describe the shortest gesture or sequence that produces it. Include the build, macOS version, interface, host, sample rate, buffer size, transport state and expected result. Mention whether it happens on playback, export or both.

Prefer a synthetic example made with `project example`. Keep real sessions, paths, credentials, provider responses and customer recordings private. Review any saved plan or project for personal text before sharing it.

## Make a change

1. Find the package in the [architecture guide](docs/Architecture.md). Use Blood for product code, tests and tools. Keep the pinned compiler and external cache outside version control.
2. Add a failing test near the code. Cover success and rejection paths. In an editor, check undo, redo, cancel and the previous session after an error. For audio, include a block boundary, a short buffer and the release or stop edge.
3. Keep the default instrument silent. Use offline renders or explicitly muted output for automation. Never change device settings or enable capture for a routine test.
4. Run the focused tests, then the [verification commands for your edition](README.md#verify-the-build). Review lint output. For render, plug-in or packaging changes, follow the [release procedure](docs/release.md) in a fresh directory.
5. Describe what changed, which tests ran and what still needs a listener or real hardware. Update relevant guides and the [roadmap](docs/roadmap.csv). Include the origin and settings for any new fixture.

Preserve existing reference outputs on a mismatch. Investigate the first differing frame, event or field. The inventory checks three interface illustrations and the Mac Core workflow by digest. Review any replacements and their provenance before changing that list.

[Core](docs/Edition-0120.md) is the contributor build. Do not commit generated `sound/records12` files, packs or renders. The private Full test matrix includes recordings that are absent from the checkout. Use the Core workflow commands locally and describe any missing coverage in the pull request.

## Test boundaries

Run account tests against disposable local fixtures. Live requests require the tester's own explicit consent. Keep host installation, microphone tests and physical loopbacks separate from offline qualification. See [the current evidence](docs/Preview-0100.md) for what has been exercised.
