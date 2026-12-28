# Silent synth and transport endurance

Run the release CLI from the Bloodsynth root. This example asks for two seconds of foreground work.

```sh
blood build bloodsynth.main --release -o target/bloodsynth
blood test app/endurance_tests.blood --engine native --release
target/bloodsynth endurance 2
```

`endurance SECONDS` accepts whole durations from 1 to 86,400 seconds. It works continuously on one CPU thread and checks elapsed monotonic time after each complete cycle. The final cycle can extend past the requested duration. Progress appears every second for short runs, every ten seconds through five minutes and once per minute on longer runs. Interrupt with Control-C to stop early. It creates no background job, audio files or device connections.

Each cycle performs two 4,096-frame stereo renders. One uses fixed blocks and the other uses uneven blocks. The harness compares both channels bit for bit, checks finite samples and peak limits, forces eight voice steals, exercises member pressure and pitch bends, and verifies silence after panic and signal after retrigger. The first 48 cycles cover every combination of twelve presets and four sample rates from 44.1 to 192 kHz.

The transport checks compare fractional host spans with exact 48 kHz frame counts at each block edge. A separate in-memory transport starts before frame zero, releases at a block boundary, stops and restarts, then rejects an event from the old generation.

The CLI exits with 0 on success, 1 on a failed check and 2 on invalid arguments. A successful report includes elapsed milliseconds, completed cycles, synth blocks and frames counting both passes, peak absolute sample and longest cycle in nanoseconds. A failed check identifies the fault and cycle. The replay test deliberately changes a single sample to verify detection.

This is synthetic offline evidence. It does not test physical audio deadlines, host sessions, hardware stability, thermal limits or listening quality. Only the elapsed duration of a completed run counts as endurance evidence.
