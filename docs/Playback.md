# Preview and workspace switching

The Mac app opens with live sound enabled and playback stopped. Play uses the default stereo output even when the instrument is muted. Start at a comfortable listening level.

## Try a loop

1. Open **Cues** with **⌘1**. Press **L** and then **Space**.
2. Press **T** for Timeline. The ruler follows the same preview. Drag the ruler to loop a section. Click a point on the ruler to use the section from there to the end.
3. Press **Esc** to return to Cues. Move a layer or adjust a control and release. The preview updates within the same range. A new cue sheet starts at the beginning if playback is already running.
4. Press **⌘2** for Rack. The Cues preview continues and the window title identifies it. **Space** stops it. Press **Space** again to start Rack, or use the Rack Play button to switch in one click.
5. Turn on **Loop** in Rack and use **⌘3** for Mix. Check the Foley source. A new mixer follows the playing Rack when its print fits. Choose **Rack** with **K** if the mixer already has a different route. Turn on **Loop** if needed, then click **Play Mix** to hear the master. Move a fader, release, then mute or solo a bus. **Inspect** opens the measured master. **Esc** returns to Mix.
6. Press **Esc** again or click **‹ Rack**. Check the selected instrument and the playback source. **Play Rack** switches from Mix to the original print. [Rack and Mix](Workspace-030.md) describes the matching loop requirements.

## Navigation

| Shortcut | Destination |
| --- | --- |
| ⌘1, ⌘T | Cues, Timeline |
| ⌘2, ⌘3, ⌘4 | Rack, Mix, Inspect |
| ⌘5, ⌘6, ⌘7 | Cue Director, Arrange, Forge |
| ⌘8, ⌘9, ⌘0 | Sound DNA, Finish, Project Director |
| ⇧⌘L | Library |
| ⌘P | Shape from another workspace |
| Esc | Previous workspace |

The instrument opens Shape with **P**. A Shape session launched from Source stays on that recording and offers the local tools through Forge, plus Timeline. Return to the instrument for the project tools. Leaving a search or prompt field takes its own Escape. Complete a drag before switching.

## What carries over

- Cues and Timeline share selection, loop, cursor, preview range and edits. Space also stops a Cues preview playing under the spatial editor. Spatial motion there is a visual guide.
- **L** toggles looping in Rack, Mix and Timeline. Shape uses **⌥L** because L learns a MIDI control. Loop alone never starts playback. Changing a Forge patch under Loop keeps its relative position. Striking a key triggers a fresh attack.
- An ordinary preview can continue under another editor. The title shows its source. A new preview takes over the monitor. Space in a text field enters text. Finish editing first to use transport shortcuts.
- Cue Director keeps its current job while you switch tools. **⌘5** returns to it. **⌘3** routes Cues into Mix and **⌘4** inspects the selected comparison. Replacing the cue sheet ends an unfinished review of the old sheet.
- Project Director keeps your prompt, comparisons and current job while you switch tools. Return with **⌘0**. If the project checkpoint changed, the previous comparison becomes **Review only**. This can happen when opening a tool for the first time. You can still audition it or save the plan with **⌘S**. Reopen that plan to review it on the current project. Director asks before a new request replaces an older review. Returning to the instrument closes temporary reviews and workers. Applying a proposal stops the previous preview.
- The evolving generator solo in Cues ends on leaving Cues. Shape releases live keys and closes its MIDI input on departure. The standalone Home instrument, History, Compare and Source each have separate controls.
- Returning to the instrument, leaving the Source-backed Shape session, losing window focus or quitting stops the preview. The preview stays off on return. A closed preview may retain a Loop preference.

## Playback limits

Edits are rendered outside the device callback. For expensive edits, the previous print continues until the replacement is ready. The callback blends compatible edits over up to 64 frames. A manual seek, new sheet or changed playback range can move the cursor. Edits to an Arrange guide or its In/Out points can stop playback.

Timeline previews use stereo windows of up to eight seconds. The monitor has space for the current window, the next window and one edit. Slow storage, large renders or a blocking panel can delay replenishment. If samples run out, the output goes silent and holds the cursor until the next section arrives. Device faults and failed reads stop the preview. Saved prints use the export path, independently of monitor gain.

## Verification

[Native transport tests](../device/windows_tests.blood) exercise frame order, loop wraps, prefetch invalidation, an edit crossfade, a position beyond 24 bits, delayed input, output guard values and allocation counters. [Navigation tests](../studio/desk_navigation_tests.blood) cover keyboard destinations, Back history, range retention, loss of focus and monitor gain. The interactive sequence above still needs listening and hands-on checks on the intended device.
