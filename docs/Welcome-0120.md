# Your first sound

A fresh launch opens **Describe a sound**. Type a description or choose one of the eight examples. The first row covers impacts, footsteps, machines, weather and creatures. The second row combines actions into a scene. Selecting an example fills the text field so you can edit it.

**Create sound uses offline Director.** It’s still in early development. Bugs can cause missing actions, incorrect timing or an unexpected sound. Try one action first. If a detailed brief keeps missing the mark, choose **AI models** in Director and try a [connected model](Director-providers.md). It can help interpret the instructions. Check what will be shared before pressing **Send**.

**Return** or **Create sound** makes a take on this Mac. Sound is enabled on launch. Creating a take leaves playback stopped. Wait for the waveform, then press **Space** to hear it. Press **Space** again to stop.

## Move one bark

1. Choose **Behind the door** and keep the suggested text. Press **Return**.
2. Press **Space** to listen for the dog and rain. In **Guide**, choose **Load edit** or press **Y** outside the text field. The suggestion moves the second bark half a second later and asks to keep the rain unchanged.
3. Read or change the suggestion. **Return** makes another take. **1** plays the earlier version and **2** plays the revision. Use **[** and **]** to switch takes.
4. Choose **Use take** or press **⌘Return** to put the result into Cues. In Director, **⌘Z** undoes that change. **Save layers** keeps an editable file. **WAV** exports the finished stereo sound.

If you edit the original description, the guide offers a general exercise instead. Use the up and down arrows to select an event or layer. **Y** loads a suggestion to make it 3 dB quieter. Check the selection, then press **Return**.

## Check what Director understood

Click **Original plan** above the editor, or press **H**. Select an event with the up and down arrows. **G** switches between plan events and individual layers. The left and right arrows turn pages in the guide. **N** selects the next event with a possible issue.

- **Mapped** means Director assigned a control or source. Listen to check how it sounds.
- **Estimate** describes an approximation. Try a more specific material, motion or distance.
- **Unresolved** identifies a detail without a distinct assignment. Try naming the object and giving it a separate action.

These notes describe the original plan. Later edits can change the layers. Older takes may have no notes. **Critique** and **Meters** review the sound. **S** plays the selected event or layer alone.

## Local processing and optional providers

The start page shows the recording bank available in this build. Core uses the built-in sounds. A recording count describes the installed bank, including in the full Studio edition. The examples use the available local sources, so different banks may sound different.

**AI models** opens the provider picker. In Director, choose **Offline** or the current provider name at the bottom right, or press **M** outside the editor. Opening the picker sends no description. **Connect** and **Refresh** are separate account actions. A connected provider requires a click on **Send** for each request. The audio option can share a short excerpt. Check the disclosure first. See [provider details](Director-providers.md) and [audio model details](Director-model.md).

**⇧⌘I** in Director, outside text fields and panels, opens a save dialog for a local Markdown test report. It omits prompts, file names and audio. Review the file before sharing it. Nothing is sent automatically.

## Navigate by keyboard

On the start page, **Tab** and **Shift-Tab** move through the field and controls. **Return** activates the focused control. Outside the field, **1** through **8** load an example. **Esc** goes to the instrument. **⌘K** opens Studio, **⇧⌘O** opens a project and **⌘O** opens a gesture.

From the instrument press **⌘5** for Director. In Director, press **Tab** to enter the description, **Esc** to leave the field and **B** to return to Examples. **Esc** in Examples restores the previous description. **Edit in Director** carries the new text back without creating a take. Both that choice and **Create sound** return Director to offline processing.
