# Bloodsynth for Mac

This is an Apple silicon development build. It starts with audio output, rolling history and MIDI input off. There is no microphone prompt. Turn down your listening level before enabling audio. Preview, Play and Enable keys request the default output even when the main field is muted.

Open **Studio** with **⌘K** from the instrument. On narrow windows, click the four squares next to Bloodsynth. Select with arrows or Tab and press Return. Escape closes the menu. **⌘1–6** jumps to Cues, Rack, Mix, Inspect, Director or Arrange from the instrument and Shape.

**Back** or **Esc** returns to the instrument after a direct shortcut or Studio menu launch. Tools opened inside Shape return to Shape. In **Rack**, press **L** and **Space** to compare sounds over a running loop. [Drag prints, capture MIDI and send layers to Bloodshot](Integration.md).

The session survives trips back to the instrument. The gesture and WAV editor have separate patches, undo histories and arrangements. Both share Cues, Director, Rack and Mix. On a changed input, Arrange refreshes the rendered sound and keeps the guide and timing. Confirm collection rights again before delivery. Source remembers its treatment and active trim edge. Playback, live keys and MIDI never restart automatically.

Try **⌘7** for [Forge](Forge.md), **⌘8** for [Sound DNA](DNA.md) and **⌘9** for [Finish](Projects.md#finish). Open **Glasshouse.bloodstudio** from Examples with **⇧⌘O**. Return to the instrument and press **⇧⌘S** to save a [portable project](Projects.md). Save a reserved Keep phrase separately. Studio keeps recovery snapshots after returning to the instrument and during idle pauses there. Work still open inside a tool can be lost in a crash. The quit warning covers unsaved project snapshots, queued prints and the reserved phrase.

In Shape, **7/8/9** select Core, Foley or Studio. **Command-1/2/3/4** open Cues, Rack, Mix and Inspect. The [cinema guide](Cinema.md) walks through building a layered impact, mixing it and checking the master.

From either the field or Shape, press **Command-5** for [Director](Director.md). Try a layered effect, lock the contact and refine the tail. The first audition is the current cue sheet. Applying a proposal updates Cues. Save layers with **⌘S** in Director, save the sheet in Cues or export audio before you quit.

Director works offline by default. Choose **AI models** to [connect ChatGPT, Claude or Fortytwo](Director-providers.md). These accounts receive your brief, measurements and relevant controls when you click **Send**. To share a WAV excerpt, use the separate [Audio model](Director-model.md) option. **Listen** and **Refine** always run locally.

## Review a project direction

Open [Project AI](Director-project.md) with **⌘0** on the instrument. Select a focus, freeze any tools you want to preserve and type an edit. **Open plan** loads a local recipe. **AI models** selects a connected model for free-form directions. Compare the proposals, then **Use edits** or **Use + bounce**. Return to the instrument to undo the whole change with **⌥⌘Z**. The eight most recent accepted directions travel with a saved project.

## From one gesture to a shot

1. Press **Return** on the field to move the example. **R** starts and finishes recording. Click and drag or hold Space and use the arrows. **D** damps the plate. Command-S saves a gesture. Command-E prints stereo WAV.
2. Press **P** for Shape using the current gesture. For an existing recording press **I**, choose a local stereo WAV, trim it and press **P** in Source instead. Shape accepts up to one minute, resampled to 48 kHz. The waveform and spectrum always describe the selected input. The Original / Residual switch changes what feeds the sound model.
3. Use **[** or **]** to choose a model. The three buttons beside Original load presets into B. Keys **4, 5, 6** do the same, including at compact widths where the labels are P1, P2, P3. Try Break with 4 for Window or 5 for Split timber. Select Protect, then Pin B and Vary. For a voice try Creature. Press **1** for pinned A, **2** for B and **3** for the difference. Space plays B or stops an active preview. Match reduces the louder RMS for comparison. Neither it nor monitor gain changes exports.
4. Pin B stores a starting state. Use **T** to punch the second half or drag a range on the waveform. Drag vertically in the spectrum to select a frequency, left to cut or right to boost. The mask is applied throughout the selected source. In Punch, both auditions run through the same current effects after the source edit. Difference includes changed decay outside the edit. Enable Draw and drag left to right on the waveform to trace gain. Clear removes the stroke and turns off Punch. Command-Z undoes one edit.
5. For an instrument choose an electronic model and press **Return** to enable live keys. Play A S D F G H J K. Z and X switch octave. These keys play the synth directly. The recorded source blend and offline effects are heard in the rendered B preview. Press Return again to close the keyboard output. M cycles available MIDI sources and disconnects after the last one. Tab selects a macro, arrows adjust, R renames, L learns a CC. The range endpoints can be reversed. CC 64, 74 and channel-mode messages are reserved.
6. **Command-S** saves a reusable JSON patch with both versions, controller settings and gestures. Command-O loads one. Command-E exports B. F freezes B while live keys are off. Editing invalidates the cached print. Use **Command-K** to keep a new print in the local shelf. An external link is checked on explicit verification. A gesture without a linked WAV saves audio only. Save the patch and gesture separately to edit them later.
7. Press **N** to Arrange the current sound. G opens an SDR H.264 movie or a timed PNG list. The monochrome guide is a 160 × 90 proxy. Audio in the movie is ignored. The end of picture sets the cut and trims anything later. The view accepts up to 120 seconds and 7,200 frames. Scrub the ruler, use left and right to nudge one sample, up and down to go to adjacent guide timestamps. Without a guide those keys step 2,000 samples. M sets the contact at the cursor. Drag Room to move the sound and its tail together. Draw a gain envelope across Direct from left to right. Z clears that motion. A adds a second sound at the cursor and S repositions it. Delete clears it.
8. **I** sets In, **O** includes the current sample and sets Out immediately after it. L toggles looping. Space previews this interval, F restores the whole shot and E saves a full-length mix. The selected 48 kHz print wraps inside the output callback, including ranges shorter than one buffer. The cursor follows submitted samples. Device latency and display refresh can offset what you see. Choose matching endpoints to avoid a click. A contact marked during playback affects the next print. R opens the collection rights confirmation, C collects to a new folder and D auditions the verified delivery. Escape returns one screen. Save or collect before quitting. Arrange preserves edits while you switch tools.

## Shape without a mouse

Press **/** to show the shortcut card. Press any key to dismiss it. Tab and Shift-Tab move between macros. Left and right adjust the active control. Option-Up and Option-Down focus the six effects. Option-1 through Option-5 toggle the processing stages. Shift-Left and Shift-Right adjust mask gain. Shift-Up and Shift-Down move the center by a semitone. Command-Left and Command-Right adjust the selected macro minimum, Command-Down and Command-Up its maximum. Shift-L resets its range and assignment. CC1 controls vibrato and CC11 expression until learned by a macro.

New patches use sound engine version 2. Loading a version 1 patch keeps its original offline render path, including both A and B. Live keys always use the current synth. Save your work before using Shift-R to reset to a new patch. Undo restores the earlier patch. Source presets set effects. Instrument and sound model presets preserve your effects, assignments, strokes and pin.

## Moving work

The collected Delivery folder contains a timeline, media, the shape patch, input, stems and master. Keep that whole folder. The picture guide is external. The offscreen source, direct sound with its gain moves and room return are printed. The mix timeline remains editable. The source model and mask can be revised by opening input.wav through Source, entering Shape and loading shape.json. Reapply the direct gain moves if you render a replacement. The mix and delivery cover the entire cut, including silence.

Keep the older app and a copy of your projects when changing builds. Existing .bloodtake files and earlier shelf items remain readable. The shelf is under ~/Music/Bloodsynth. A missing or changed recording can prevent replay verification. Its saved print remains available. To roll back, close the app, switch to the old build and use your pre-upgrade copy of the shelf. Do not ask an older build to write into a newer shelf.

## Limits of this build

The app is a local development build. Source analysis, guide decoding, audition rendering, verification and collection run on the control thread and can take time. The UI exposes the fixed Shape signal chain. Use the command-line graph tools for custom networks, conform for proposal review and library for indexed searches. The learning projects are synthetic sound effects. They contain no music or spoken dialogue.

The app bundle's command-line program is Contents/MacOS/Bloodsynth. Run it with --help. The reference files in Resources/Help describe the commands and test protocols.
