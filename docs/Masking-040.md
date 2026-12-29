# Hearing footsteps through rain

**Make the footsteps clearer** asks Project Director to find space in the background. The original footsteps stay at the same level and time. Director renders three alternatives locally and offers a reversible edit to the competing layer. A request can stop without a proposal when the signals do not compete or the trials would harm the mix.

## Try it on a copy

1. Open the 12-second **Crossing** or twelve-minute **Breakwater** example from the [0.3 preview](Build-18.md). For Breakwater set the Timeline playhead to 6:54. The footsteps occupy the first four seconds of the preview, then lightning hits at 7:00.
2. Press **⌘0**. Choose **Cues**, or **Finish** if its input is Cues. Use the [layer arrows](Director-030.md) to choose **Only 0 · Driving rain**. The selected layer is the sound Director can change. A lock on the footsteps is fine.
3. Use Local and enter **Make the footsteps clearer**. Review the first observation for the selected trial and remaining competition. The next lines list the monitored range, frequency cuts, gain in contrast and change in overall level for each trial.
4. Compare **1** and **2** at the same point, then **3** to hear the difference. Listen for a sudden return of rain after the steps, a pitched tap instead of a sole, or thinning in the middle of the scene. A shared effect or output gain can also appear in the difference. Keep the original if the rain no longer sits naturally.
5. **Use edits** commits the proposal as one undoable change. **⌥⌘Z** undoes it. In Timeline, review or change the new spectral regions. **Save plan** preserves the actual cuts for replay on the same source.

With one rain bed and a single audible footsteps cue, Local can choose the bed automatically. From its default Gesture focus it switches to Cues. If there are several competing layers, select the one to edit. For several walks, use an explicit foreground index in a plan. An ambiguous or muted foreground needs attention before continuing. Frozen Cues or Take and a lock on the chosen bed prevent the search.

## Use the tool from a plan

Indices start at zero. Here **index** selects the bed to edit and **value** selects the foreground to protect. Use 2 for Breakwater or 1 for Crossing.

```json
{
  "listen": "finish",
  "steps": [
    {"op": "director.unmask", "index": 0, "value": 2}
  ]
}
```

An omitted value or −1 requests detection. An explicit zero means foreground layer zero. Director prefers a single identified footsteps layer, then a single audible overlapping cue. For arbitrary content, provide both indices. The two layers must differ. `timeline.unmask` is the separate command for removing a spectral region.

Run in a fresh output folder. The first command searches locally. The second repeats the chosen numerical regions on the original project. Replaying a saved plan on a different arrangement can target different sounds.

```sh
target/bloodsynth director project run Breakwater.bloodstudio Clear \
  --focus finish --only-layer 0 --brief "Make the footsteps clearer"
target/bloodsynth director project run Breakwater.bloodstudio Replay \
  --focus finish --only-layer 0 --plan Clear/1/Plan.json
```

The original comparison is `Before.wav`. The selected branch has `1/Preview.wav`, `1/Difference.wav`, `1/Plan.json` and `1/Project.bloodstudio`. Named account providers can request the tool. The search, samples and effect processing stay local. The text route can share control values and measurements for review. The **Only** restriction applies to editing. Providers still receive control context about other layers. The audio route is a separate explicit choice.

## How the comparison works

The [worker](../studio/pilot_mask.blood) finds the first overlapping section in the monitor window, capped at eight seconds. The [meter](../studio/pilot_mask_meter.blood) renders that section with the foreground present, then again with it muted. Subtracting those two prints estimates what the foreground contributes through shared processing. This can include changes in a compressor or reverb. Finish uses up to two seconds of preroll and measures before final loudness targeting.

A 1,024-sample Hann window advances 512 samples at 48 kHz. The transform combines power from both stereo channels in eight frequency bands. The original foreground determines which time and frequency cells carry weight. The worker estimates where that foreground competes with the rest of the mix and checks that the selected bed contributes energy there. It uses the same weights on every trial. The reported contrast averages band power ratios in dB, limited to −36 through +4 per cell. A gain of 3 dB on this scale does not mean a 3 dB fader change. The separate 100 ms cue comparison measures broadband levels before Finish.

The [search](../studio/pilot_mask_search.blood) compares narrow and wider cuts. For sparse activity it can make a shallow opening plus narrower cuts near individual contacts. Several overlapping regions soften transitions. The score rewards up to 4 dB of relief and penalizes changes in mix level, brightness and depth of cut. Candidates must improve contrast by at least 0.35 dB. The worker checks clipping, peaks, abrupt steps, stereo correlation, DC and excessive level loss. It leaves existing masks and curves in place. The operation costs eight render slots and shares the strip's limit of 16 spectral regions. Shared processing, transform windows and filter tails can extend an audible change beyond the marked edges.

## Evidence from the private Mac workflow

The build 18 local worker declined the restricted brief on both examples. In a development build for 0.4, the same copies produced different choices.

| Check | Breakwater | Crossing |
| --- | --- | --- |
| Overlap, 48 kHz frames from sheet start, end exclusive | 19,872,000–20,065,200 | 113,000–428,000 |
| Chosen treatment on rain | Trial 3, five staggered cuts and seven contact cuts | Trial 2, five staggered cuts, original high-frequency region retained |
| Weighted foreground contrast | −8.1 → −5.4 dB | −5.7 → −1.7 dB |
| Local mix RMS change over the overlap | −2.1 dB | −1.7 dB |
| Elapsed time for one local release run, including preview and project | 3.19 s | 1.80 s |
| Full Finish print | 720 s, −18.00 LUFS, −2.26 dBTP | 12 s, −19.20 LUFS, −5.45 dBTP |

Both full stereo WAVs decoded completely with zero reported clips. In Crossing the input peak was −29.45 dBTP and the output peak −5.45 dBTP. The short-print master reached its +24 dB gain limit and landed 1.2 LU below the requested −18 LUFS. The analyzer passed the result. Changing the foreground or master to chase this target would exceed the layer restriction.

The signed-in ChatGPT text route on a disposable Breakwater copy requested the search plus four inspections. It kept the first proposal after reviewing the measurements and noted residual masking. Two calls and local processing took 21.15 seconds. The connected preview and the local preview matched byte for byte. The numerical plans, automatic foreground plans and reopened projects reproduced both local previews. Isolated footsteps matched byte for byte on both projects. Lightning and rain during the strike also matched the original isolated renders on Breakwater. The [four targeted native tests](../studio/pilot_mask_tests.blood) passed in release mode, including a locked foreground, full strip refusal, opposite-phase stereo and exact replay.

In an informal mono listening comparison, the individual contacts on Crossing were easier to follow. The rain sounded thinner as the walk passed. On Breakwater the paired taps were more apparent, but remained pitched and partly covered. The selected treatment reduced the abrupt return of the rain heard in an earlier trial. These observations come from listening to the prints, separate from the provider's text review. There was no independent listening panel. For the realism of a contact itself, see [what Director measures](Listening-040.md).
