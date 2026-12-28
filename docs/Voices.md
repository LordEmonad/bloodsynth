# Electronic voices

Open Shape with **P**. Try a held key twice, first at low velocity and then with pressure. Raise Motion, release the key and listen for the change in the attack and tail. With a stereo source selected, compare the offline print with Blend at either end. Offline playback uses that source as both a direct layer and a pressure envelope. Live keys synthesize independently of the source and offline effects.

## Four engines

Every sound has two oscillators and four modulation operators. The engine has 24 stereo voices. `resonance.voice_preset(mode, variation)` and `resonance.voice_name(mode, variation)` expose three starting points per mode. Both arguments are zero-based in Blood. The Shape model number includes Source at zero.

| Shape | Mode | Starting points | Sound and controls |
| --- | --- | --- | --- |
| 1 · Subtractive | 0 | Brass relay, Felt bass, Pulse strings | A saw and variable-width pulse feed two filter poles. Velocity and pressure open the filter. Slide changes duty cycle. |
| 2 · Wavetable | 1 | Glass reed, Night choir, Broken radio | A smooth scan through a fundamental, a reed layer and an upper band. Strike energy brightens the opening. Color, slide and pressure can restore that edge as the note settles. |
| 3 · Additive | 2 | Copper tine, Drawbars, Soft celeste | Twelve partials fade toward a simpler held sound. Slide shifts the even and odd balance. High Motion shortens the bright attack. |
| 4 · FM / PM | 3 | Ceramic key, Rubber wire, Bent bell | A frequency modulator and cascaded phase modulators feed one carrier. Color changes their ratios. Motion and pressure increase modulation depth. |

**Drive** adds saturation. **Spread** detunes the second oscillator and changes stereo width. The side component changes inside a single note and cancels on a mono sum before the output bound. Zero Spread produces equal channels on a new note. **Release** controls the tail and influences the contour. High Motion gives a faster rise and a larger attack-to-sustain difference. The renderer smooths continuous tone adjustments. A stolen lane crossfades from its last stereo sample over 48 frames. Half-open render partitions share the same voice state.

## Input and safety

- The master is MIDI channel 1. Member channels 2–16 have independent ±48-semitone bends, pressure and slide. Master bend spans ±2 semitones. The implementation assumes this lower zone and fixed ranges. It does not negotiate MPE zones or RPN values.
- CC1 adds 5.35 Hz vibrato. CC11 applies smoothed expression. Master and member expression multiply. CC64 sustains released notes. CC74 changes slide. Channel and polyphonic pressure are supported. Note-on with velocity zero releases a note.
- CC123 releases all notes on its channel, across the zone on the master. Sustain still applies. CC121 resets that channel's pressure, bend, pedal, slide, wheel and expression controls. CC120 or system reset silences the whole keyboard immediately at the next processing boundary and clears controller state.
- The CoreMIDI callback copies short channel messages into a bounded 512-entry ring. The control thread orders up to 512 pending messages by raw Mach timestamp and arrival order. A future attack cannot block a due release. Events are held until the poll clock reaches their timestamps. CC120 and system reset deliberately preempt that wait and invalidate the backlog. A malformed timestamp, queue loss or pending overflow requests silence. A focus change can call `MidiInput.discard()` and `Keyboard.panic()` together.
- Dispatch remains limited by polling cadence and the next render block. This is not a sample-accurate MIDI playback scheduler. The output queue has 256 slots, handles up to 64 messages per block and uses an independent panic cutoff. A new connection matches the selected device's unique ID.

## Reproduction and evidence

Shape v1 prints use [the original one-note renderer](../resonance/voice_legacy.blood). Shape v2 uses [the current synth](../resonance/voice_render.blood). The first version's linked stereo contour and saturation are preserved. A release comparison against revision `bc1c312` reproduced all four original Crossing gesture Shape WAVs byte for byte. Four fixed print hashes guard the isolated legacy renderer.

The lower saw and pulse registers use polynomial discontinuity corrections. Above 0.07 cycles per sample they crossfade into short harmonic sums. Wavetable interpolation is cubic with separate spectral fades. Additive partials taper before Nyquist. FM modulation indices taper earlier in the upper register. Saturation uses the divided difference of an antiderivative. These controls reduce aliases and do not guarantee zero aliasing for arbitrary time-varying input.

[Independent tests](../resonance/voice_reference_tests.blood) compare upper-register saw and PWM against Fourier sums, table interpolation and partial pruning against analytic trigonometric samples, and a high modulated carrier against a clean sine. The drive test removes the only two legal odd harmonics by independent projection. It requires the remaining power fraction to be below 40% of that of the direct transfer on the same high-frequency fixture.

[Behavior tests](../resonance/voice_behavior_tests.blood) check all twelve presets, mono and stereo output, attack and release, controller isolation, reset and old prints. [Host tests](../device/midi_tests.blood) exercise packet alignment, future ticks, reversed order, equal timestamps, loss, panic, guarded output and overload in memory. Release IR traversal covered the keyboard and MIDI callbacks in device, studio and app builds. The bounded synth is 12,912 bytes on this build. It is copied into and out of host storage once per block. No live controller or speaker test was conducted. Physical latency, reconnect behavior, listening quality and hardware callback timing still require separate measurements.
