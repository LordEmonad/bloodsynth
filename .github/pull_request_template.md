## Change

Describe the user-visible result, why it matters and the issue it addresses.

## Verification

- Which build, macOS version and recording bank did you test?
- Which Blood checks, native tests and release commands ran? List failures or lint advisories.
- What did you hear or see? Separate measurements from listening and visual review.
- What still needs a real host, hardware or another listener?

## Relevant safeguards

- [ ] Product code, tools and tests are in Blood.
- [ ] Startup stays silent. Tests leave audio settings and private sessions untouched.
- [ ] For editing changes, I checked cancellation, undo and recovery after failure.
- [ ] For audio changes, I checked timing boundaries, release and export.
- [ ] I documented the origin and rights of new fixtures and preserved existing reference outputs.
- [ ] I removed secrets, private paths, recordings and project data from the diff and test notes.

Mark inapplicable checks in your description. See [Contributing](../CONTRIBUTING.md) for the full verification process.
