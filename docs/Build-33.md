# Bloodsynth 0.13.3 · Build 33

This local Mac build adds expression to all 113 Rack instruments. See [the playing guide](Score.md#play-with-expression) and [the original bank checks](Build-31.md).

## Play

Set four steps to the same strength on Wire snare. Switch **R** off and on and compare the contacts. Try **A** on Velvet PWM for a clipped stab or a slower onset. In Sketch, drag individual steps vertically for 1–100% of Intensity. On Tine piano, listen to the change from quiet to firm steps, then increase Dynamics with **D**.

The articulation and response controls act on the active sketch or one selected score track. Each print restarts the four-stroke sequence. This keeps repeat exports aligned. One isolated hit in a repeated print always replays the same take. MIDI carries the note velocity set by the player. Save JSON to keep the synthesis settings and WAV to keep the rendered sound.

## Scope of local verification

- The same 65 selected native tests passed in development and release in a Core checkout. Tests exercised Rack edits, MIDI, project recovery, undo, step dragging, search, switching tracks, playback, scoring and a selection of Director scenarios.
- An isolated native release run passed 66 tests, including three additional measurement fixtures. A two-note render of each of the 113 original instruments, with an extra grid strike for drum voices, matched the pre-expression float file byte for byte with expression omitted. Tested settings used a 48 kHz stereo master, velocities 0.35 and 0.87, each voice's suggested register and 36,000 output frames per instrument.
- Each voice produced distinct renders for Natural, Short, Accent and Soft at the test pitch. The repeating-stroke and dynamics checks include repeatability, mixed grid and note timing, pressure-dependent timbre and damping. These sounds use local synthesis.
- With all 16 steps at MIDI 42, velocity 0.8, 6,429-frame spacing, 880 ms notes, 18% hall send, 65% Dynamics and round robin on, Natural peaked at 0.580 or below and Accent at 0.683 or below. Other pitches, patterns, gains and overlaps can exceed full scale.
- On the timed mechanical walker and destruction test, seed 43 and six passes, the offline Director report matched the signed Build 32 reference byte for byte. The later Director timing work continues separately.
- The Full release build passed its source inventory, six linker-map checks, direct dependency audit and native window, picture, launch, Director and impulse checks. The listening benchmark matched the saved fixture byte for byte. The muted workspace run made 113 Rack changes, 113 trips to Mix and 57 master comparisons, with 936 callbacks, no late callbacks and no reported errors. Both queued renders matched. A 30-note, six-track round-robin export gave identical stereo audio in the release executable, signed app and stem package. The MIDI and eight stereo WAVs exported successfully.
- The separate signed Build 34 candidate includes the same 27 Rack source and test files. It reproduced all three listening tests for articulation, round robin and dynamics byte for byte. Its instrument list and recording edition also matched.
- The development and release selections cover this change. Independent blind listening, third-party DAW testing, a complete product regression run and distribution notarization are outside this local check.
