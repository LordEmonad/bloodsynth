# Recovering Rack and Mix edits

In **Rack** (⌘2) or **Mix** (⌘3), use **⌘Z** to undo and **⇧⌘Z** to redo. A slider drag counts as one edit when you release it. Repeated arrow nudges are separate edits. A new change clears redo. Moving between controls, hovering or previewing a sound leaves the history alone.

Each desk keeps up to 32 changes in each direction. The Rack history follows you into Mix and back within the same desk session while the Rack state still matches. Returning Home, ending a Source session or replacing the Rack state ends that history. Mix starts a fresh history each visit and limits each direction to 96 MiB of audio. Replacing or removing a recording retains the prior audio for the affected bus. Moving a fader keeps only the controls. Use the studio's project history for whole-session changes.

## Find a recovery copy

1. In Finder, choose **Go → Go to Folder** and enter `~/Music/Bloodsynth/Recovery`.
2. Sort by modification date. Choose the latest **Rack** or **Mix** file from the relevant visit. Each recovery draft rotates slots v1 through v3, so the highest number can be older. Rack can reuse a draft when you return from another workspace.
3. Use **⇧⌘O** to open the `.bloodstudio` file and enter the matching desk. Save the result under a fresh name with **⇧⌘S**.

Keep a separate save of your full project. These files open as independent studios and contain the work from one desk. A settled edit becomes eligible after roughly 0.9 seconds with the controls released. Simply opening the desk creates no file. Closing immediately after an edit, a storage error or an interruption before the write completes can leave the previous checkpoint as the latest one. A failed write shows a message and the desk retries while open.

## What comes back

- **Rack** retains the scratch pattern, voice, pitch, intensity, length, tempo, pan, room, imported score, selected track, active mode and loop setting. Opening the recovery copy rebuilds its sound and starts stopped. Undoing while listening keeps a playable preview attached to the transport.
- **Mix** keeps bus gains, pans, sends, mutes, solos, ducking, room decay, target and ceiling, the voice and bed recordings and any room impulse. Its **FROZEN** FX bus contains the exact stereo sound that fed the fader. Its original Shape, Cues or Rack editor is outside this desk-only copy. Choose a fresh route with **H**, **C** or **K** to replace the frozen sound, or undo that replacement during the same visit. Normal live routes continue to follow their source in full studio projects.
- Local undo stacks, meters, preview positions and playing state stay out of recovery files. Mix invalidates its prior print after undo or redo. Press **Return** to measure the current mix again.

Opening Mix from **Source → Shape** also freezes that Shape's FX audio when you return. A project bounce and Project Director will use the stereo input you heard, even if the instrument gesture differs from the imported clip. To refresh after editing that source, open Mix through Source's Shape again and press **H**. Shape opened directly from the instrument keeps its live gesture route.

Native tests cover grouping a drag, discarding a redo branch, bounded history, equal-length recording replacement, removal and restoration of media, delayed saves and reopening standalone Rack and Mix files. The tests compare decoded Rack output and the reconstructed stereo Mix with the state used to create each checkpoint. They use temporary directories and synthetic audio.
