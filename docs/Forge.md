# Forge

Open **Forge** from Studio. Choose a sound, hit Space and draw a rising line on **Scan**. Pick **Wave B** and change the cycle. The faint line is Wave A. Switch to **Volume**, draw a second attack, then play again. **Pin** keeps a copy so you can compare the original and the edited sound.

Forge renders a monophonic one-shot when you play or finish an edit. Loop repeats the whole print including the tail. Playing another key replaces the preview. Auto auditions sounds as you browse and starts off. Playback stops if the window loses focus. Monitor gain is 25% of the exported signal. The separate [live instrument](Voices.md) handles polyphony and MIDI.

## Browse and edit

The 1,000 deterministic factory combinations cross ten oscillator families with ten time contours and ten timbre and space settings. Each family changes the cycles, modulation ratio and register. The drum bank adds a transient pitch drop and shorter amplitude decay. These are synthetic interpretations of names such as Glass and Choir. Search by any words in any order or a number fragment. Click a star to save a slot, then click the saved count to filter. Surprise draws from the current results. A dot after a title marks a modified patch.

| Action | Keys |
| --- | --- |
| Play or stop, loop | Space, L |
| Find a sound, accept search | ⌘F, Return |
| Previous or next result, page | ↑ ↓, ← → |
| Play consecutive keys | A W S E D F T G Y H U J K |
| Shift an octave, step one key | Z X, [ ] |
| Pin draft, compare A and B | P, B |
| Switch to modulation and tuning, load cycle | M, I |
| Reload factory version, undo, redo | R, ⌘Z, ⇧⌘Z |
| Open JSON, save JSON, save WAV | ⌘O, ⌘S, ⌘E |
| Leave text entry or return to Studio | Escape |

Each drag is one of 32 undo steps. Draw in either direction. Reset restores one lane from its original factory patch. Invert reflects vertically, Reverse reflects horizontally and Smooth averages immediate neighbors. Cycle endpoints stay joined. Automation lanes span the body of the note, from 100 ms to 8 seconds. Pitch center is the played pitch, with a maximum range of ±1 octave. Tone and Filter combine to set the cutoff. Width detunes and separates a second oscillator. Phase FM, Noise and Drive add harmonics, texture and saturation.

Use **Load cycle** with a stereo PCM or float WAV. It fills the selected oscillator, defaulting to A on automation pages. The louder channel is used to avoid cancellation. A 16–4,096 frame file is treated as one cycle. Longer clips use a zero crossing and correlation search in the first two seconds. Complex or unpitched material may produce an unusual waveform. The normalized 64-sample cycle travels with the patch. No source audio path is required.

## Modulation and effects

**Mod / FX** switches the sliders. Tune A4 from 400 to 480 Hz, choose 12–53 equal divisions per octave and offset by ±100 cents. Key 69 is the reference before fine tuning. Keys outside 12 EDO show numeric indices. The range is 24–96. The sine LFO starts at zero each time. Choose Scan, Pitch, Filter, Gain, Pan or Phase, then raise Depth and adjust the rate from 0.1 to 18 Hz. Pitch modulation also follows Pitch depth.

Echo returns staggered cross-channel taps, and Space feeds a four-delay room. Set Delay to Auto for the factory timing or adjust the first tap up to 480 ms. FX mix scales both sends. **FX off** bypasses both returns. The 48 kHz stereo renderer reconstructs periodic harmonics, removes oscillator DC, applies a soft output ceiling and fades the end of the bounded tail. Long echoes fade within the 9.6-second maximum print.

Save an editable JSON patch or drag the WAV button to a file destination. Clicking WAV saves a stereo Float32 print. Both use the displayed A or B. Editing returns to B. Studio projects keep the draft, pin, favorites, search and selected lane. Project stems use the draft. Playback and undo history do not travel with the project.

## Command line

Use the built Bloodsynth executable. Patch numbers here start at 1. The JSON slot starts at 0. Choose new WAV paths.

```sh
bloodsynth forge list "glass ripple"
bloodsynth forge preset 58 > glass.json
bloodsynth forge render glass.json glass.wav
bloodsynth forge render 58 original.wav
bloodsynth forge check 1 100
bloodsynth forge check
```

The gate checks finite samples, silent endpoints, absolute peak at most 0.90, RMS at least 0.001, absolute per-channel mean at most 0.01 and distinct BLAKE3 WAV digests. It suggests one audition candidate per family by closeness to RMS 0.145, peak 0.65 and crest ratio 4.5. This is a level check. Different digests do not establish perceptual variety or replace listening.

A local Apple silicon Blood 0.0.23 release run rendered 122,995,200 frames in 6.488 seconds including checks and encoding. All 1,000 WAVs were distinct and passed. Maximum peak was 0.73788, minimum RMS was 0.03710 and maximum absolute channel mean was 0.00487 or less. Offline synthesis alone took 8.774 ms at the 95th percentile and 9.317 ms at worst. These figures exclude device and UI latency. Native tests in [forge_tests.blood](../studio/forge_tests.blood) cover bank addressing, search, editing, persistence, modulation, level bounds, tuning, cycle extraction and geometry without opening a sound device.
