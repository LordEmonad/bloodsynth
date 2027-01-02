# How Bloodsynth works

Start at the [workspace](../workspace.blood). The 17 packages use the pinned Blood toolchain. The Mac app and command-line interface share [one entry point](../app/main.blood). The [bundle tool](../bundle/main.blood) copies the executable, generates the icon and adds the guides, notices and example plans.

## Follow one sound

| Stage | Code | What to preserve |
| --- | --- | --- |
| Play | [studio](../studio), [resonance](../resonance) | AppKit controls edit a gesture or patch. Repeated renders from a saved gesture use the stored contact data. |
| Schedule | [session](../session), [engine](../engine) | Signed 48 kHz positions anchor events to picture. [ClientClock](../engine/clock.blood) carries fractional spans across host blocks. An event on a block's right edge belongs to the next block. |
| Monitor | [device](../device) | Core Audio consumes bounded state. The render path must avoid allocations, waits, file access and logging. Preserve the release and panic paths under saturation. |
| Render | [sound](../sound/README.md), [audio](../pkg/audio), [audio.sfx](../pkg/audio/sfx), [cinema](../pkg/cinema) | The local packages supply DSP, effects, timeline rendering and analysis. The standalone editor can run without a film checkout. |
| Compare | [bench](../bench), [picture](../picture) | Compare matched audio and check picture timestamps separately. Numerical checks cannot determine a listener's preference. |
| Deliver | [project bounce](../studio/project_bounce.blood), [game](../app/game.blood), [film](../app/foley_cli.blood) | Keep the session editable. Export separate stems, game assets or a timed Bloodshot project. |

## Follow an edit

[Project files](../studio/project_file.blood) store portable state and embedded audio. [The project book](../studio/project_book.blood) manages checkpoints, undo, redo and recovery. [Layer handling](../studio/project_layers.blood) distinguishes independent sources that happen to have the same filename. Always test reopening the project in a fresh location.

Project Director starts from a snapshot. The [worker](../studio/pilot_work.blood) checks proposals and renders alternatives. Review the [operations](Director-operations.md) alongside the [play](../studio/pilot_play.blood), [timbre](../studio/pilot_timbre.blood) and [scene](../studio/pilot_scene.blood) handlers. A chained plan needs to replay from the original snapshot. Applying an accepted proposal creates one checkpoint. Tests should verify the original survives a failed edit or cancellation.

Local plans and typed offline briefs work without an account. [Named providers](Director-providers.md) and [audio endpoints](Director-model.md) have separate data boundaries. Treat project notes, audio, logs and provider output as private.

## Platforms

Windows Studio, the Mac app and the [Linux command line](../README.md#build-the-command-line-on-linux) use the same entry point. [app/platform.blood](../app/platform.blood) lists the commands Linux refuses. Guard platform calls and callbacks with `std.os.target() is .MacOs` or `std.os.target() is .Windows` at the point of dispatch. The compiler drops that branch elsewhere, so the Linux link has no Apple framework symbols. Do not add stand-in symbols.

[studio/platform.blood](../studio/platform.blood) holds the connected-model refusal and the base folder for private test files. Use `SCRATCH` in new studio tests in place of `/private/tmp`. The Linux checks are the `cinema`, `sound` and `studio` commands under [Verify the build](../README.md#verify-the-build), plus `blood test bloodsynth --engine native --release -k Platform`.

Windows Studio uses the shared project codec through [desktop_project.blood](../studio/desktop_project.blood). The application owns its Win32 window, offline Director, WinMM output worker and MIDI input queue. The standalone and CLAP adapters both use [instrument.blood](../vst/instrument.blood) for note and parameter state. Hosts own their plug-in windows and audio. Windows serializes the first three VST3 GUID fields in COM byte order. The saved preset class string is platform independent.

## Hosts and release checks

The [AU](../au), [VST3](../vst) and [CLAP](../clap) packages implement separate host interfaces for the shared synth. Keep voice state per instance. Exercise MIDI offsets, automation, tempo changes, silence, transport stops, state restore and window lifetimes at the host boundary.

The [audit](../audit/README.md) checks source inventory, linker inputs, direct dependencies and selected callback paths. Rebuild the affected binaries after a compiler change. Follow [release verification](release.md) for commands and [the preview report](Preview-0100.md) for outstanding field checks.
