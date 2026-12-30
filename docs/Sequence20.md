# Bloodhound timing relations in Build 40

The [offline trainer](../tools/sequence20_train.blood) fits a seven-way multinomial model to 422 unique, authored synthetic timing fragments. The 1,117 observed terms include words, word pairs, prefixes and suffixes. Stochastic gradient descent runs 62 shuffled epochs with weight decay and a deterministic seed. A packed pair of bytes represents each weight in the [generated model](../studio/sequence20_weights.blood). The project uses Blood for the trainer, inference and tests.

The model distinguishes a delayed last contact, increasing or decreasing pace, a rest, overlapping sounds, a sequence and abstention. [Runtime checks](../studio/sequence20.blood) constrain when those predictions can alter the event clock. They check for a compatible action, reject actor changes in a timing suffix and preserve explicit units. A spoken number of hits can describe a total or a first subgroup. A separately requested rest can precede an inferred pop. The final [cue scheduler](../studio/clock17.blood) places each cluster of layers together.

On 90 separate, authored synthetic fragments the packed classifier alone matched 76 labels. The examples share vocabulary and authorship with the fitted captions. Six of 18 out-of-scope fragments received false positive labels before the runtime guards. Eight in-scope fragments were rejected. Briefs mentioning a new actor, exact numeric gaps or multiple competing timing relationships can still need explicit phrasing. This is a limited diagnostic of language interpretation, independent of recording realism.

Run these from a private prepared workspace with the pinned toolchain.

```sh
blood run --release tools/sequence20_train.blood > target/sequence20.blood
cmp target/sequence20.blood studio/sequence20_weights.blood
blood test studio --engine native --release -k Sequence20 -k Story10 -k Rhythm18 -k Clock17 -k Scene11 -k Syntax14
```

The native checks include rendered silence before a pop, cue spacing, parallel starts, negative cases and order. The synthetic corpus does not contain user notes or audio.
