# Bloodsynth

Work from this repository root. Read [README.md](README.md), [the G0 ledger](docs/G0.md) and the relevant package notes first. This is an independent standalone instrument. Keep other projects, production files and global device state untouched.

- All executable project code, product tools and tests are Blood. Use `workspace.blood` with the pinned compiler and isolated external cache from the README. Keep any compiler installation outside source control.
- Use explicit capabilities and direct system declarations in the platform packages. Keep callback state bounded. No logging, waiting, file access or allocation inside the render path. Test allocation budgets and verify the host thread separately.
- The time base is signed 48 kHz. Use `session.Time` for absolute picture anchors and `engine.ClientClock` to carry fractional host spans. Preserve half-open blocks, deterministic ordering, release delivery and panic under saturation.
- Keep G0 diagnostic impulses and held DC in scratch memory. Default startup stays silent. Do not start a microphone or change a hardware setting for tests.
- Use native tests for packages that call the host. Run the check, lint, native tests, release build, smoke check and audit from the README before marking a ticket passed. Check the lint output even if its exit status is zero. Preserve measured fixtures. Label synthetic data and new measurements with their provenance.
- Track acceptance in [the roadmap](docs/roadmap.csv). Keep published claims limited to the tests and hardware actually exercised.
