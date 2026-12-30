# Rack · 0.13.1 · Build 31

[Browse the instruments](Score.md#browse-the-rack) · [Rack and Mix](Workspace-030.md) · [Project recovery](Rack-Recovery.md)

The Rack holds 113 instruments across 14 families. The first 23 keep their project positions and score keys. The other 90 run locally in the score engine, including Core without recordings. They model keys, mallets, percussion, strings, winds, brass and vocal sounds, electric basses, leads and pads. Projects using these additions need a build with the expanded bank.

## Playing and listening

Choose Sketch, search with **⌘F**, and press **↓** to select a match. Switch between Felt upright and Tine piano to compare the attack on a soft step and a strong step. Try **P** on a bass and again on a flute. Each jumps to a different register while the steps stay in place. A new selection keeps the current pitch until you ask for the suggested one. Longer notes bring out the movement in the pads.

## Local checks

- On this Apple silicon Mac, the full build passed the Blood workspace check. Lint returned 42 advisories, all outside the changed Rack files. The source and direct dependency audit passed. The app opened and closed, and the Director worker, picture, impulse and window checks passed. The saved listening benchmark matched byte for byte.
- Targeted native development and release selections each passed 44 checks in Core. All 53 cinema tests passed in a separate audio and cinema workspace. Coverage includes instrument ordering, unique audio for a common test note, pitch extremes, velocity, grid placement, browser controls, undo, recovery and project recall.
- The muted workspace run visited Mix 113 times, compared the master 57 times, and delivered 653 callbacks with zero late callbacks or errors. Both queued WAVs matched. Offscreen AppKit checks exercised search and instrument selection at 960 × 640 and 1320 × 824.
- A three-track test with isolated grand piano, snare grid and Tape Haze events exported four-track MIDI and 48 kHz stereo float audio. The bounce matched the master in the stems folder. The local Full edition retained 12,587 recordings and 28,264 cuts.

## Listening evidence and limits

The first listening pass covered all 90 new sounds. Follow-up work addressed bowed attacks, piano hammer tone and snare and cymbal articulation. These are synthesized interpretations. Independent blind listening, testing on external hardware and the full product regression suite remain outside this Rack check.

For the 90 home-pitch renders, 880 ms notes at 80% velocity with 18% hall send and a 750 ms tail peaked at −13.12 dBTP or lower before preview gain. Each 88% note had higher RMS than its 35% counterpart in the nine editable comparison scores. A separate stress run, 16 steps per sound spaced 6,429 frames apart at MIDI 42 and 80% velocity, peaked at 0.581 or below. Other scores and levels can exceed full scale. The float export path retains those peaks.
