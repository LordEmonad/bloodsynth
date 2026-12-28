# Mix a shot

Use `mix` to bring dialogue, a supplied bed and effects into one 48 kHz stereo print. The offline mixer works entirely with local WAVs. It does not play the result, monitor a microphone or fetch material. The [studio mixer](../pkg/cinema/mix.blood), [ducker](../pkg/cinema/mix_duck.blood), [room send](../pkg/cinema/mix_reverb.blood) and [meter](../pkg/cinema/meter.blood) come from Bloodshot's audio modules and operate on Blood audio buffers without an editor dependency.

## Try a mix

Build the [command line](../README.md) and choose unused output paths. Generate a five-second template, replace the filenames and adjust trims to fit the shot. The example refers to your own voice.wav, bed.wav and contact.wav.

```sh
target/bloodsynth mix example > mix.json
target/bloodsynth mix meter voice.wav
target/bloodsynth mix check mix.json
target/bloodsynth mix print mix.json ShotMix --stems
target/bloodsynth mix meter ShotMix/master-24.wav
```

Check renders the full programme in memory and reports the result. Print adds a new directory with a stereo float32 `master.wav`, a dithered PCM24 `master-24.wav` and `report.json`. Publication stages files beside the destination and preserves existing outputs. A storage error after publication warrants inspecting the destination before retrying.

For one second of effects, this smaller edit takes 24,000 source frames from a 48 kHz WAV. The first contact lands 129 frames into the file.

```json
{
  "start": -120,
  "length": 48000,
  "clips": [
    {"bus":"foley","file":"contact.wav","at":9,"length":24000,"gain_db":-3.0,"fade_out_ms":12.0}
  ],
  "foley_gain": [{"at":0,"db":0.0},{"at":24000,"db":-6.0}],
  "foley_send": 0.25,
  "reverb": {"decay_s":0.7,"return_db":-4.0,"flush_tail":true},
  "target_lufs": -18.0,
  "ceiling_dbtp": -2.0
}
```

## Timeline and signal path

| Control | Meaning |
| --- | --- |
| `start`, `length` | Signed absolute programme start and positive duration in **48 kHz frames**. The exclusive end is start plus length. |
| Clip `at` | Absolute signed 48 kHz placement. The resampled region must fit fully inside the programme. |
| Clip `first`, `length` | Original source frame offset and count. Zero length selects the remainder. Trimming precedes rate conversion. |
| Clip `gain_db`, `fade_in_ms`, `fade_out_ms` | Gain from −120 to +24 dB and raised-cosine fades. All default to zero. |
| `level_voice` | Default true. Adjust each trimmed voice region toward −18 dBFS active RMS, with at most 18 dB of gain or attenuation, then apply its clip gain. |
| `voice_gain`, `music_gain`, `foley_gain` | Each array holds strictly increasing points. Point `at` is an **offset from programme start**. Gain interpolates in dB and holds at either end. Empty arrays leave gain unchanged. |
| `music_duck`, `foley_duck` | Independent attenuation keyed from the automated voice. Each defaults to 8 dB depth, 8 ms lookahead, 6 ms attack, 130 ms release and −34 dB threshold. Set `depth_db` to zero to disable. |
| `early_reflections` | Optional reflections on the foley bus before ducking, from 0 to 1. Default off. |
| `voice_send`, `music_send`, `foley_send` | Each sends 0–1 of the post-duck signal to a shared stereo room. All default off. |
| `impulse` | Optional local WAV for convolution. Requires an active send. With no impulse, the room uses a modulated feedback delay network. |

Use `mix example` to see all room controls. For the synthetic room, positive `tail_s` selects a tail of up to 12 seconds. Zero derives it from decay plus pre-delay. Convolution adds the converted impulse length minus one frame. Silent sends add no tail. Set `flush_tail` false to stop at programme end.

With `--stems`, the four float WAVs `foley.wav`, `music.wav`, `voice.wav` and `room.wav` align to the same start and include any tail padding. Sum them in that order and apply the same master to reproduce the float print. Their direct sum is the **pre-master**. The float master is authoritative. For aligned broadcast delivery, use the separate [delivery workflow](Delivery.md) with the required printed material.

## Read the measurements

The report gives active RMS per bus before ducking and a final measurement using K-weighted gated loudness and a four-times oversampled true-peak filter. The mastering stage uses linked lookahead limiting and caps upward gain at 24 dB. Defaults are −16.5 LUFS and −1.6 dBTP. Choose −36 through −6 LUFS and −12 through −0.1 dBTP with the target below the ceiling. The ceiling takes priority. Silence stays silent and reports −120. Quiet or sparse material can miss the requested loudness.

`within_half_lu` checks the requested target. The nested `audio.passed` applies the independent default gate of −24 through −12 LUFS, at most −1 dBTP and zero clipped samples. Print refuses clipped or over-ceiling float masters. Meter the final PCM24 separately when its exact numbers matter. These measurements do not judge dialogue clarity or replace listening.

## Limits and checks

Use a 1 MiB or smaller JSON edit with 1–256 clips, at most 120 seconds of programme and up to 4,096 gain points per bus. WAV inputs can be mono or stereo, 8–192 kHz, up to 64 MiB and 12 million frames each. Repeated reads count toward the 256 MiB input budget. The impulse can span four seconds after conversion. Relative media paths resolve beside the edit. Traversal and relative symlink escapes are rejected. Unknown fields fail decoding.

The [CLI tests](../app/mix_tests.blood) check signed trim placement, gain ramps, independent left and right impulse arrivals, reopened master measurements and output protection. [Bus tests](../pkg/cinema/mix_tests.blood) check a voice key ending within lookahead and a sample-exact master reconstructed from the four stems. Other imported tests exercise 997 Hz calibration, TPDF, voice leveling, duck recovery and tail handling. All signals are synthetic.

## In Shape

Command-3 opens Mix. Choose Shape, Cues or Rack with **H**, **C** or **K**. This renders the chosen session source into Foley at sample zero. The initial Cues and Rack examples are available before editing. The chosen source refreshes on reentry. The Rack route accepts prints through 122 seconds. **V** and **B** choose local stereo WAVs through 60 seconds for Voice and Bed. **I** loads a stereo impulse through three seconds. Room send feeds the impulse when loaded and the synthetic room otherwise.

**1–3** select buses. **M** mutes and **S** solos. Drag a fader, double-click to reset it or use Tab and arrows. The stereo bars show pre-duck peak levels, with a 50 ms window during playback. Edits invalidate the cached master. Use Return to measure, **P** to inspect the master, Space to audition at quarter monitor gain and **E** to write float WAV to a new filename. Back retains settings and imported sounds until you quit Bloodsynth. The JSON command above provides detailed timeline placement, automation, PCM24, delivery stems and reports.
