# Bloodsynth for Mac · DAW integration

The [Mac installer](Installer.md) lets you choose Studio, VST3, Audio Unit and CLAP independently. Leave only **VST3** selected for a standalone plug-in with all 1,708 Rack choices and the twelve Shape presets. The [VST3 guide](VST3.md) explains live playback from prepared notes. AU and CLAP offer the twelve Shape presets. Use Studio to render a Director scene or a specific mix.

## Try a handoff in a minute

1. Open Bloodsynth and press **⌘2**. Rack starts with a cinema drum. Click a few steps to add hits. Press **L** and **Space**, then pick another instrument. The loop keeps running. Press **Space** again to stop.
2. Drag **⠿ WAV ↗** from the top bar onto an audio track or into Finder. Drag **⠿ MIDI ↗** onto an instrument track to edit the notes. A single click opens Save. The receiving application decides which file types it accepts.
3. Click **Back** or press **Esc** to return to the instrument. Rack opened inside Shape returns to Shape. Press **⌘1** for Cues. Load a cue sheet with **O**, or start with the four example layers.
4. Press **3** for Space. Select an emitter, choose **Fly-by**, and click **Run path** to watch its motion. **G** writes a new [game and spatial package](Game.md). **Esc** returns to Cues. Press **B** to create a separate Bloodshot project.

## Drag audio

The grip on a WAV button starts a native [AppKit dragging session](https://developer.apple.com/documentation/appkit/nsview/begindraggingsession%28with%3Aevent%3Asource%3A%29). Drag at least five points. The pointer can leave the button. Finishing a long render may take time. A click still opens Save.

Press **⌘T** for a processed, time-aligned layer or the full [Timeline](Timeline.md) mix. **⇧⌘L** exports a saved [Library](Library.md) version. Cross-app acceptance depends on the receiver.

| Window | WAV contents |
| --- | --- |
| Cues | Complete unmastered stereo sheet, including linked samples |
| Director | Selected final B take, independent of solo and playback matching |
| Forge | Synthesized patch |
| Sound DNA | Resynthesized profile or morph |
| Finish | Processed stereo print, including during a dry comparison |
| Shape | Current B print, including a frozen print when present |
| Rack | Sketch or active score mix |
| Mix | Measured master |
| Arrange | Full mix from start to end |
| Source | Selected region and treatment at the source rate |
| Keep | Trimmed reserved phrase, which still needs a separate Keep save |

Dragging first writes a local file under **~/Music/Bloodsynth/Exports**. An unchanged print can reuse its file after content verification. An edited file is preserved. Cancelling a drag leaves the exported file in place. Keep the file if your DAW references it. Copy the media into the receiving project before moving it or cleaning up. Renders do not use the preview volume reduction. Check levels before playback.

## Perform and save MIDI

Open **P** for Shape. **Enable keys** starts the electronic voice engine on your default output. Select a MIDI input by cycling **MIDI off**. Keys and controller input are separate, so silent recording also works. **A S D F G H J K** enter notes while recording. **Z** and **X** change octave. For MPE, use separate member channels. Pitch bend, slide (CC74), channel and poly pressure, notes, pedal and other channel messages are retained.

- **Free** starts recording immediately with **Rec** or **⌘R**. A free take stores elapsed time with a 120 BPM reference.
- Click **Free** to select **Clock**. Choose an input that carries MIDI Clock and transport. Press **Rec** to arm, then start or continue in the sending DAW. Stop in the DAW or press **⌘R**. Clock follows 24 ticks per quarter. It uses the first incoming pulse as the beat origin and measures tempo per quarter, including the final partial beat. Continue starts a fresh take at the current location. It does not read Song Position Pointer. With fewer than two usable clock pulses, export uses elapsed time.
- Clock recording can continue while you work in the DAW. Switching away silences local keys, turns off MIDI Learn and ends a Free recording. A disconnect or reset ends recording. The cap is 131,072 messages including clock pulses or 30 minutes. A take stays in memory between tools. Save it before quitting. Click or drag **⠿ MIDI** to export a [standard MIDI file](https://midi.org/standard-midi-files) with the original channels, or use **⌘M**. Export adds releases for notes and sustain still held at Stop.
- Choose a Core electronic voice to reinterpret the notes with the current settings. Use **⌥M** to audition or stop. **⌥-drag MIDI** exports this performance as a 48 kHz stereo WAV. **⇧⌘M** opens Save for the WAV. This renders up to two minutes of recorded input, mapped controllers and up to nine seconds of decay. It uses captured time and the electronic synth. Sample treatments and the Shape insert chain belong to the separate B print. Save MIDI separately to keep the notes editable.

**Rack** uses **M** for MIDI export. Each audible score track becomes a named track in a format 1 file at 960 PPQ. Mute and solo apply. It preserves note starts, velocities, tempo and the rendered grid timing, including swing and humanization. Pitches round to semitones, and drum roles use common channel 10 drum keys. A same-key retrigger releases its predecessor. Choose the receiving instruments in your DAW. Use WAV for the exact timbres, glides, mix and effects.

## Use the plug-ins

The developer archive includes [Audio Unit v2](AU.md), [VST3](VST3.md) and [CLAP](CLAP.md) instruments for Apple silicon. No files are installed by the standalone application. All three formats play up to 24 voices. Open the VST3 editor for the full Rack. Open the plug-in editor or the host’s parameter list. The AU view depends on host support. Hold a note during playback and raise **Beat pulse** to hear quarter-note modulation follow host position and tempo. The DAW owns scheduling and automation. The standalone app and the three plug-ins do not share a live transport or project state.

## Send the layers to Bloodshot

With both source trees, [shared audio](Shared-audio.md) runs the same synthesis code in either host. Use the export below when an editor needs individual WAV clips.

**B** in Cues writes an HD 60 fps project with a separate stereo float WAV per layer. Move, trim or mute the resulting clips independently. A clip starts on the frame before or at its first sample. Leading silence inside the WAV preserves subframe timing. The final frame can include up to 799 samples of zero padding. In-range contact markers use the containing picture frame. Layer order follows the sheet. The export is audio-only, ready for picture. Save the original sheet and any linked files to retain synthesis controls.

```sh
target/bloodsynth foley bloodshot "target/Under the Ice/Cues.json" "target/Bloodshot Layers"
target/bloodsynth game export "target/Under the Ice/Cues.json" target/GameDemo
target/bloodsynth game verify target/GameDemo
target/bloodsynth score midi Score.json Notes.mid
```

Bloodsynth includes the audio and SFX package implementations from the checked Bloodshot tree and adaptations of all ten files from its audio module. Film-specific interfaces such as timeline keyframes, timeline clip wrappers and picture rendering run in Bloodshot. The two applications are independent. Project-specific recordings and sample kits stay external.
