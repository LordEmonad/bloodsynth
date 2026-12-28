# Changelog

## 0.1.0 · Mac preview · Build 13

Private test build for Apple silicon on macOS 15 and later. The standalone app, Audio Unit, VST3 and CLAP instruments report the same release version. Use `bloodsynth --version` to check the standalone binary.

### Playing and navigating

- Switching Rack instruments keeps a running loop in motion. Loop crossfades respect the actual remaining frames, including short sounds. Rapid pitch changes keep retriggers bounded.
- Back and Escape return from Rack during a drag. Studio shortcuts remain available when moving between tools. The AI models tab is reachable from Project Director.
- The CLI starter reproduces the Glasshouse master, including its drawn volume curve and finishing chain.

### Project Director

- Save plan records the edits leading up to the selected proposal. You can replay the whole chain from the same original project.
- Review displays preset names, values and units. A lock set after generation also protects against accepting or extending conflicting edits.
- Named gesture paths work with the Night Wing recipe. Invalid fields, oversized branches and edits in a read-only critique are rejected.
- Three offline JSON recipes and 25 guides are available inside the app. The Mac archive also includes editable example projects and previews.

### File recovery and plug-ins

- Opening a project can recover embedded files when the local cache is damaged. Cues and Director can retain distinct recordings that share a filename.
- Invalid checkpoints preserve the previous recovery data and redo branch.
- CLAP clears delayed samples when transport stops, including mid-block stops at resampled rates. VST3 rejects incomplete stereo buffers before consuming pending events.

### Test scope

No plug-in is installed automatically. Check your own host, controller, monitoring chain and session copies before using this preview for production. The developer package uses local ad hoc signing. It has no notarization.
