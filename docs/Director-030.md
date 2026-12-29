# Revising one layer in Project Director

Open Project Director with **⌘0**. The arrows beside **Next edit** choose a single cue by zero-based index. Use **←** and **→** or click the arrows. Press **L** or click the layer name to clear the restriction. The setting applies to the next request. An earlier proposal keeps its own edits. Choose **From proposal** to build on the selected branch.

1. Open the [Breakwater plan](../fixtures/Director/Breakwater.json) on a disposable [example](Build-16.md). Select **From proposal**, then **Finish** and **Only 0 · Driving rain**.
2. Try “Soften the rain while keeping lightning at 7:00” locally. For the next request try “A little quieter.” The proposals start from the selected patch and preserve timing. With a named model, request up to three calls if you want a second review. Each Send can use your connected account.
3. Compare **1** for Before, **2** for After and **3** for Difference. On a playing comparison, the editable transport swaps prints at the same relative position. Keep Loop on for repeated passes. The difference is the untrimmed B minus A with safe monitoring gain. It requires the same signal, start and length. Processing through a shared effect can make other sounds appear in this difference even if their source layers are unchanged.
4. Inspect the observations before **Use edits**. **Save plan** keeps the combined operations. Accepting a chain counts as a single undo on the main instrument with **⌥⌘Z**. Use **⌥⌘Y** to redo.

## What the restriction protects

The worker accepts changes to the selected layer’s tone, level, texture, pan, space controls, strip effects, automation and spectral regions. It rejects changes to other layers, timing, seed, voice, paths, solo, mute, routing or any other desk. Measurements and staged deliveries remain available. Existing locks still apply. This is an editing restriction, separate from what the provider can read. As before, named accounts receive text and measurements with numbered controls. Details now include gain and pan curves and spectral regions on the target, plus up to six seconds of isolated **measurements**. They receive no WAV. The optional audio model remains a separate, explicitly selected route. History sharing starts off.

The scoped worker measures the layer before shared Finish, starting at its overlap with the monitored section when available. A short overlapping cue can be a useful reference. Director finds the strongest window of up to 100 ms in the shortest overlapping cue, then compares both layers at those exact frames. Negative dB means that cue sits below the edited layer, a reason to listen for masking. The comparison cannot identify every foreground sound or establish audibility. The A/B warning compares the isolated change against monitor trim. Shared processing can change that relationship. Check the complete export separately.

Local layer edits understand simple relative directions such as “softer”, “brighter”, “2 dB quieter”, “drier” and “more room”. Variations try different amounts. For open-ended briefs use a connected model. The model receives the isolated reading on the first call and the new measurements on review. It can still decline or misunderstand the request. Use the scope again when applying a saved plan to a different project, because the operations alone do not store request permissions.

## Reproduce from a saved Breakwater session

Use fresh destinations. The two commands below work offline. Each output includes a saved project, the reusable plan and a preview. Aligned edits also include `Difference.wav`.

```sh
target/bloodsynth director project run Pier/1/Project.bloodstudio Softer \
  --only-layer 0 --focus finish --brief "Soften the rain while keeping lightning at 7:00"
target/bloodsynth director project run Softer/1/Project.bloodstudio Quieter \
  --only-layer 0 --focus finish --brief "A little quieter"
```

Use `--focus finish --only-layer 0` again when replaying that saved plan with `--plan`. Focus selects the reference used for the comparison. If you leave it on another signal, the plan can produce a correct master without an aligned difference print.

## Private Mac checks

Build 17 failed the first local request at the scene operation. The new revision path edited the rain in place. Four native tests exercised target validation, protected timeline operations, private context, actual curve values, a locked strike at sample 20,160,000, two edits, accept, undo, redo, durable reopen, replay and exact difference samples. The transaction test uses a short synthetic bed in a twelve-minute session.

Two signed-in ChatGPT requests with two calls each ran through Project Director on disposable copies of the twelve-minute Breakwater example. The second request shared only the example’s recent directions. Both drafts were retained after review. The first lowered rain color from 0.57 to 0.48. The second lowered it to 0.44 and moved gain from −8 to −9 dB. The curve, density, seed and other layer settings were unchanged. The full isolated Lightning stereo WAV and meter matched byte for byte over 134,400 frames at 7:00. The joined operations reproduced the second preview and full Finish export byte for byte. Both full masters measured −18 LUFS, with true peaks of −2.27 and −1.88 dBTP and no clipped samples. The revised master decoded completely.

In a mono listening pass from 6:54 to 7:06 the bolt and low roll stood out a little more on the revision. The bed remained hiss-heavy and the steps were difficult to distinguish. This was an informal comparison. No independent preference votes were collected. A later local replay with the new overlap diagnostics showed why a louder fader comparison can mislead. The isolated rain fell 1.9 dB RMS, while loudness matching shifted B up 1.7 dB relative to A. The strongest 100 ms of Steps moved from 9.3 to 7.4 dB below the rain before Finish. Those newer diagnostics were verified locally after the connected calls.
