# Storm offline stress check

```sh
target/bloodsynth storm 128
target/bloodsynth storm 64
```

Each command prints a JSON report. Exit 0 means the simulated invariants held. Exit 1 signals a failed check. Exit 2 rejects an invalid period. The default is 128 frames. Both runs use local memory and stdout. They open no audio unit, controller, microphone or media file.

## Event pressure

A deterministic Fisher–Yates shuffle seeded with 293771 puts 10,000 note and controller changes at one sample boundary. Two separate paths process the same permutation.

- The 24-voice electronic instrument handles every MIDI message directly before the next render. This stresses note stealing, release, member-channel pitch, pressure and slide. All 10,000 changes happen on the offline caller. Sending that many messages in a real callback would bypass the bounded live queue.
- The reference transport projects note and controller traffic onto eight sources as hits, gains and releases at frame 129. The 64 normal slots saturate. All 16 reserved releases must enter and all 80 accepted operations must retire. The remaining 9,920 changes are explicitly refused. A separate, fully occupied queue receives one additional release. Its emergency stop cancels all 80 entries, rejects the old generation and requires a fresh restart before a diagnostic hit can pass.

Both paths must return complete silence after panic. The test reconstructs the permutation and compares the admission counters and the output bits from both active spans. The compact signature in the report helps compare runs. The internal check compares sample bits directly.

## Four hours of time arithmetic

Each client clock advances in 64- or 128-frame spans, including a final short span when needed. Every boundary is checked against an independent absolute frame-count calculation. The unusual 47,999 Hz input catches bugs that might be hidden by common divisors. This measures frame counts only.

| Client rate | Calls at 128 | Calls at 64 | Final 48 kHz frames |
| ---: | ---: | ---: | ---: |
| 44,100 | 4,961,250 | 9,922,500 | 691,200,000 |
| 47,999 | 5,399,888 | 10,799,775 | 691,200,000 |
| 48,000 | 5,400,000 | 10,800,000 | 691,200,000 |
| 96,000 | 10,800,000 | 21,600,000 | 691,200,000 |

The signed project clock also checks 1,639,961 picture boundaries across 24000/1001, 30000/1001 and 60000/1001 fps. A four-hour delivery plan crosses midnight at sample 240,000,001. The check reassembles the five planned half-open spans and verifies absolute day and sample references. A second case splits two frames evenly across midnight with a negative start.

Fault cases cover zero rate, zero time scale, integer overflow, underflow, bad origin, unsupported schema, too many segments, zero segment size, out-of-range event source, nonfinite controller data, odd output length and discontinuous render requests.

## Evidence and limits

The release CLI on the development Mac produced the counts above at both periods. Each replay reached 24 active voices, 2,441 steals, all 16 reserved releases and exact panic silence. The diagnostics are synthetic. No sample stream is written during the clock walk. The accelerated checks give no thermal, memory-soak, physical I/O, uninterrupted playback or long-file throughput evidence. A real four-hour Picture session and the other G5 measurements remain separate release work.
