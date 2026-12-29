# Listen to the edit

Explore renders each arrangement through the mix before it scores the result. Open the take's `Review.json` and read `council.notes` from the top. The strongest objection comes first. If a close gets lost behind a metal scrape, solo the contact, bring back the scrape and try a short dip under the catch. Check the result against picture at matched volume. A brighter, louder hit may improve one measure and break the illusion of distance.

The seven roles are local signal tests. They run offline and share the rendered stereo pair. No listener has voted just because a take has a rank. Read [the trials](Trials-060.md) for examples and use a [blind comparison](Lab-050.md) before adopting a new preference.

## Read the evidence

| Role | Evidence | Useful check |
| --- | --- | --- |
| Physicist | Bass weight, tonal concentration, upper edge, tail, requested scale and material | Does the timber ring like metal? Does a small call carry too much chest? |
| Performer | Spectral rises, median spacing, similarity of successive attacks, tone stability | Does a run slow to walking speed? Did a split become a shower of fragments? |
| Designer | Occupied time, changing color, weight and requested style | Does the rain vanish between hits? Does a short game cue leave room for the next cue? |
| Mixer | Frequency-specific lift over the preceding bed, recovery and mono fold-down | Is a gate catch or lightning strike distinct from the rest of the sound? |
| Picture editor | A rise near the focus marker and a level for each scheduled gesture | Can you hear both the open and the close? Check a delayed arrival against the picture. |
| Quality engineer | Missing programme, samples over full scale, cancellation | Check source routing, phase and corrected delivery levels. |
| Listener | The gap from your selected project targets | Did the new approach move toward a sound you actually preferred? |

`roles`, `notes` and `penalties` have matching indices. The sum of penalties capped at 10 gives `council.loss`. A score of 6 or above, an overload, severe cancellation above 12 dB, effectively silent audio, a missing scheduled gesture or a marked hit with neither a clear rise nor sufficient local lift can trigger `rejected`. That adds six points to the search cost. Eligible takes rank first. If all three have serious objections, Explore withholds a recommendation. A rank is relative to this brief, settings and candidate pool. Check the full print with `analyze` separately.

### What the measurements mean

- At 48 kHz a 1,024-sample Hann window advances by 512 samples. Twenty frequency regions combine the energy of both channels. Position and mono loss come from the original channel samples. Rising energy is grouped over longer intervals for feet than for debris. `events` counts detected rises. A heel and a toe can merge, and an echo can count as a new event. `repetition` emphasizes high spectral similarity across the first 85 ms of successive rises.
- `focus` is in stereo frames. A verified cue sets `anchored`. Without one, the strongest window becomes the focus. `offset_ms` estimates the strongest nearby rise, biased toward the marker, at about 11 ms resolution. A value of 150 signals no clear rise in the search window. It does not mean a measured 150 ms delay.
- `masking_db` measures how far the first 85 ms lifts above an envelope from up to 128 ms of preceding audio, allowing some energy to spread to neighboring bands. A larger positive value generally means clearer separation. `recovery_db` compares against the period 128–352 ms later. A near-silent lead-in makes lift easy. A sustained bed can hide a good performance. Neither measurement can isolate a source.
- `marks` and `levels_db` pair each scheduled contact or phase with its strongest nearby window during the first 300 ms, relative to the strongest window in the print. Below −40 dB, a cue with gain at least −30 dB, fade-in under 100 ms and distance under 40 m counts as missing. Another layer can fill the same interval. Later phases receive this energy check while gesture-specific tests use the first action.
- The 48 entries of `trace` each pack eight frequency regions into a 64-bit integer. Preserve integer precision if moving a report. Each map is scaled to its peak before quantization. The comparison takes the square root of one minus cosine similarity. A distance below 0.025 warns of a close match. Increasing the gain alone gives no novelty reward. This comparison can miss differences in stereo position, phase and fine timing. It is a screening tool for the listening session.

## Keep a project preference

Start with one choice you can explain. For example, you may prefer a lighter step in a particular scene. Use a fresh output filename each time. Keep the prior file with your edit for rollback.

```sh
b="$HOME/Applications/Bloodsynth.app/Contents/MacOS/Bloodsynth"
"$b" director memory set steps realistic size 0.32 Walk-1.json
"$b" director memory inspect Walk-1.json
"$b" director explore "Walking on wooden boards for 3 seconds" Walk-A --family steps --intent realistic --depth quick --passes 2 --memory Walk-1.json
```

Listen to the new takes at matched loudness. If take 2 wins over take 1 for its changing texture, record that specific choice with the winner first. Use the actual take numbers you prefer.

```sh
"$b" director memory learn Walk-A/Take-2/Review.json Walk-A/Take-1/Review.json variety Walk-2.json Walk-1.json
"$b" director memory inspect Walk-2.json
```

Both `learn` and `set` accept an optional prior file as the last argument. The comparisons must be eligible, share family, style and action, and differ by at least 0.025 in both map distance and the named axis. A replayed pair, including a reversed vote for the same axis, is refused within that history. The file holds up to 1,024 choices. Use the original reports from a trusted run. The command reads saved evidence and does not authenticate or re-render a report. It cannot tell who listened.

Targets range from 0 to 1. Use −1 to remove a target if another remains. Unload memory to remove all influence. These are measured properties of the whole print, in this order.

| Axis | Higher values favor |
| --- | --- |
| resonance | Energy concentrated in a strong tone |
| size | Bass energy and a lingering body |
| attack | Sharper local rises |
| pace | More closely spaced events |
| variety | More changes in color with fewer repeated attacks |
| motion | Greater span of left to right energy balance |
| texture | Energy spread over more frequency regions |
| clarity | More lift over the preceding sound |
| restraint | More quiet time relative to the strongest event |
| space | More tail and stereo difference |

A first choice sets an unset axis to the winner's measurement. Later choices move an existing target toward the winner by `1 / (2 + min(8, prior choices on that axis))`. An explicit setting changes the value directly and preserves history. The listener cost is 3.4 times the root mean square gap on the enabled axes only. `memory_gap` is −1 when no file is applied.

Select the file explicitly for the project. Explore checks family and style. You can reuse a file across projects by choice. In the Explore window use **M** to load or clear a file. The command line accepts `--memory FILE`. Only the family, style and ten target values are needed for scoring. The local history stores counts and comparison digests without report paths, names, raw recordings or the frequency maps themselves. No global taste is changed.
