# Timeline · 0.3 Mac preview

Press **⌘T** at the instrument or **T** in Cues. Timeline, Cues and the results of **Use edits** in Director share one cue sheet. Press **Escape** or click **Back** to return. A new session opens silently. Cues and Timeline share the running transport. A preview already playing in another workspace can continue across the switch. See [Playback](Playback.md).

## Try a layered sound

1. Press **Space**, then **L** to repeat. Drag across the ruler to audition a short section. Click once on the ruler to audition from that point to the end. **All** or **⌘A** restores the full range.
2. Select a layer by name or waveform. **S** solos it. **M** mutes it. Combine solos to hear a group. Mute wins if both are on. Use **↑** and **↓** to reach additional pages of five layers.
3. Try **[** or **]** to change the generator while the loop runs. Drag a waveform to move it in time. **50 ms** snaps the contact to a grid. **←** and **→** move it 10 ms. Hold **Shift** to move one sample. A riser ends at its contact.
4. Choose **Gain** or **Pan** under the tracks and drag through the graph. Select **Spectrum**, choose a dB amount and drag a rectangle over the sound. Use the four insert slots on the right to process that layer.
5. Drag **Layer WAV** and **Mix WAV** into the receiving application, or click either button to save a file. To keep editing, use **Save** in Timeline or return to the instrument and press **⇧⌘S** for the full studio project.

## Editing and playback

| Task | Controls |
| --- | --- |
| Add a synthesized layer at the playhead | **+ Layer** or **A** |
| Copy the selected sound and processing to the playhead | **Copy** or **⌘D** |
| Remove the selected cue | **Remove** or **Delete**. The last layer stays. |
| Change total duration | **+** or **−** adjusts by a second. Hold **Shift** for one minute. A cut that would remove a contact is refused. |
| Fit duration | **T** fits the sheet to its last clip. **⇧T** adjusts the selected clip to the sheet boundary. A riser extends back toward the start. |
| Zoom or move the view | **F** frames the selected layer. **V** zooms to the audition range or around the playhead. **H** and **J** move one view left and right. **⌘A** restores the entire sheet and audition range. |
| Adjust the selected voice | Drag Gain, Pan, Length or Pitch in the inspector. Cues also provides Brightness, Force and World controls. |
| Replace a sound with a WAV | **Link WAV** or **W**. Pick a local stereo file from the same folder as the other linked WAVs. |
| Blend a recording into a World voice | Press **Y** to select a World generator, then **W** to link up to 60 seconds. The mix starts at 50%. In Cues click **World** for distance, obstruction, room and recording blend. |
| Undo and redo | **⌘Z** and **⇧⌘Z**. One drag makes one edit. Up to 24 edits are shared between Timeline and Cues. |
| Reset one automation curve or all masks on a layer | Select **Gain**, **Pan** or **Spectrum**, then **Reset**. |
| Save stereo WAV | **E** for the mix, **⇧E** for the selected layer, **⌘E** for a measured master. |

## Long recordings and sessions

Each sheet and clip can run from 128 samples to two hours at 48 kHz. A sheet can hold 512 layers totaling up to 24 hours of clip time. Contacts remain signed and sample accurate. **Length** uses a logarithmic scale. For a long bed, set the sheet length and use **⇧T** to fill it from the current contact.

Use **W** to link a recording over 60 seconds as a **Sample**, even if a World generator is selected. Use stereo 48 kHz IEEE float32 RIFF/WAVE with a header up to 64 KiB and audio data in the final chunk. The recording retains leading silence and stereo timing. Linking resets voice settings to neutral and keeps Timeline inserts, automation and masks. It extends the sheet as needed. A recording that would cross the two-hour limit moves earlier to fit. For an untouched print, start with a fresh layer at the sheet start and solo it. Short recordings use the Foley hit treatment with onset detection. Kit bodies, edges and World blends each accept up to 60 seconds.

For WAVs over **128 MiB**, save with **⌘S in Timeline** beside the original recordings. Keep these files together. Portable studio projects, automatic recovery and project bounces require each source to fit the archive limits. Full-length playback, stereo WAV export, Finish and Bloodshot layers work from the linked files. Opening a long recording checks the header. Audio is read and checked in sections. A missing file or invalid sample can interrupt a later section. Reopen the sheet after changing a recording outside Bloodsynth.

Long waveforms and the spectral display show an eight-second detail around the playhead. Click the ruler to choose a different section. The display uses a local peak reference so quiet details remain visible. Automation still spans the entire clip.

A running preview adopts edits at audio block boundaries while preserving the loop position. A new audition range starts at its first sample. Monitoring limits peaks to one quarter and tapers loop cuts. Switching between Cues and Timeline keeps playback going. Losing app focus stops it. Playback buffers up to eight seconds at a time. Many simultaneous layers or spectral edits can take longer to prepare than the buffer allows. Use offline export for uninterrupted delivery.

## Signal path

Clips up to 30 seconds render as one unit. Longer sustained sounds join deterministic variations with two seconds of overlap. A one-shot such as a bell strikes once and can ring for up to 30 seconds, leaving silence after the decay. Long recordings read the corresponding source frames at each seek. Within each section, stereo time and frequency masks run first, followed by the four inserts from top to bottom. Gain and balance curves run after the inserts. The cue fader sets the level in the final mix.

- **Spectrum** shows a 128-column, 24-band map of the processed clip. Frequencies run from 0 to 24 kHz on a quadratic scale. A mask changes the gain of the chosen frequencies within its time range. The stereo transform uses 1,024 samples with a 256-sample hop and overlapping Hann windows. Edges are gradual. Up to 16 masks can overlap. Combined boost is capped at about 12 dB.
- **Inserts** offer low pass, high pass, drive, stereo echo, width and compression. Click the name to cycle, Shift-click to go backwards. Drag the line beneath the slot to set the amount. Click **On** or **Off** to bypass without losing the setting. **Move** swaps adjacent slots. Echo tails are cut at the clip boundary.
- **Gain** runs from silence through unity at the midpoint to twice the level at the top. **Pan** attenuates the opposite channel. The center leaves the source stereo balance intact. Drawing fills gaps between consecutive pointer positions on a 33-point curve. Curves and masks scale with clip duration.

Timeline writes edits independently from the linked audio. Reset or bypass never overwrites the source. Project Director can apply the same controls with `timeline.mute`, `timeline.solo`, `timeline.fx`, `timeline.automation`, `timeline.spectrum` and `timeline.clear`.

**Smooth** reduces sharp bends in the selected Gain or Pan curve. Each pass keeps both endpoints and leaves the other lane alone. In Spectrum, choose a depth and **⌥-click** inside a rectangle to change its gain. **⇧-click** removes just that rectangle. When masks overlap, the most recently drawn one under the pointer takes priority. Undo restores the previous edit. Try these controls on the rain in [Panel](Sound-030.md).

## Files and recovery

**Timeline Save** or **⌘S** writes editable JSON with cues, processing and spatial paths. Save beside the linked WAVs. **Open** or **O** in either editor accepts this JSON, raw Cues sheets and supported contact lists. **Save cues** in Cues writes a standalone source sheet that omits Timeline processing. A full **.bloodstudio** project includes the processing and embeds linked media.

The unmastered 48 kHz float stereo mix honors mute and solo. A layer WAV ignores mute and solo, includes its own effects and leaves silence around the clip so every export aligns at the sheet start. The ruler selection only changes audition. Dragged files remain in `~/Music/Bloodsynth/Exports`. Use a compatible receiving app or import the file manually. A two-hour stereo WAV uses about 2.76 GB. Allow enough free space for each print. Offline saves can pause the editor.

**⌘E** measures the entire mix and applies a constant gain targeting −18 LUFS with a −1.5 dBTP ceiling. Strong transients can keep the result below the loudness target. The export checks the processed signal again before publishing. Use [Finish](Projects.md#finish) for other targets or a stereo effects chain. Cues also exports processed Bloodshot layers. Game, 5.1 and AmbiX exports require sheets up to 120 seconds and clips up to 30 seconds.

While editing, Timeline and Cues checkpoint changes after a short delay and when closing the editor. Look in **Studio → Show recovery files** under `Timeline-…`. Sort by modification time and open the latest **Timeline v1.json** or **Timeline v2.json** with **O** inside Timeline or Cues. If that copy is incomplete, try the other. Keep the sibling WAVs with them.

If a recovery WAV is missing, press **⇧O** in Timeline. Choose the recovery JSON first and the original WAV second. The exact file contents must match, including the WAV header. This restores a copy beside the journal without overwriting a conflicting file. Repeat for each missing recording. From the command line, use `target/bloodsynth sound relink "Timeline v1.json" "Original.wav"`, then reopen the journal.

Recovery preserves as much of the 24-step history as fits in 32 MiB of JSON and 4 GiB of media, including undo and redo. Supported long Timeline recordings stream in 1 MiB blocks. The first copy and verification can take time. Earlier missing sources can shorten the history. Portable studio projects still have separate embedding limits. For large sessions, save editable Timeline JSON alongside the WAVs and back up the whole folder.

[Studio projects](Projects.md) · [Cue sheets](Cinema.md) · [Project Director](Director-project.md) · [DAW integration](Integration.md)
