# Bloodhound in Bloodsynth

Bloodhound is Director's local collection of small, trained models. It helps turn a description into an editable plan and choose between performances. For example, “the truck won't start” should yield a struggling starter followed by quiet. The machine classifier identifies a failed attempt. The engine builds a performance. A listener checks the rendered samples and Director can try another take.

All training code, inference, model parameters, scheduling and rendering here are Blood. The weights are fitted from scratch. There is no imported model checkpoint, assistant running in the app, network request, microphone input or background training on a user's sessions in this path. It uses the available edition's built-in voices and recordings. Connected features remain separate.

## Build 42

Read [the new comparison](Build-42.md) before drawing conclusions about realism. The [field search](Archive22.md) combines action words, measured attacks and reviewed recording boundaries. The [learned Foley voices](Learn22.md) and [contact models](Contact22.md) add editable options across editions. The Build 41 acoustic networks remain in use. Personal ratings have no automatic effect on weights.

Use [the Listening Room](../tools/room20/README.md) to compare 0.19.0 with 0.20.0. The new log is `~/Library/Application Support/Bloodsynth/Listening Room/Bloodhound-42.json`. Keep it private. For each file, use the exact version in the session. A and B change sides. The study at `../Bloodsynth Listening Tests/Bloodhound 0.20.0/` contains the original requests, raw Director outputs, review criteria, integrity hashes and an answer key. Read `Blind/Notes.md` only after guessing.

## Build 41

Start with [the comparison and limits](Build-41.md). The current Full and Essential scorers blend [four new acoustic networks](Acoustic21.md) with the previous predictions. Core keeps the Build 40 broad scorer. The largest audible changes come from [recording choice](Field21.md), [contact dynamics](Physics21.md), [sequencing](../studio/performance21.blood) and [effects](Effects21.md). More accurate recording tags still leave open whether a scene sounds real.

The previous room compared 0.18.0 and 0.19.0. Its ratings file is `Bloodhound-41.json`. The private comparison under `../Bloodsynth Listening Tests/Bloodhound 0.19.0/` retains the key, unmixed cue sheets, original takes, WAV hashes, first guesses and scores. The original apps are preserved under `~/Applications/Bloodsynth.rollback.noindex/Build41.*/`.

## Realism training handoff

**Goal for the next agent.** Make everyday sounds recognizable and believable before the listener sees the prompt. For an imagined effect, use convincing physical textures and motion. Preserve deliberate stylization when the user asks for it. Correct timing, clean levels and stereo movement cannot compensate for the wrong source.

This was the plan for the transition from **0.18.0 Full, Build 40**. Read the [human follow-up](Build-40.md#human-listening-follow-up) and the [Listening Room format](../tools/room20/README.md). The feedback guided diagnosis. The installed model has no fitted human preference weights.

### Listen before changing the model

On the review Mac, keep the following inputs private and read-only. Keep audio, ratings and notes outside the repository.

- The original session is at `~/Library/Application Support/Bloodsynth/Listening Room/Bloodhound-40.json`. Use each clip’s filename and version. A and B change sides. A zero is missing feedback, and two 1s mean both takes failed.
- The matching 81 WAVs and blank manifest are inside the preserved Build 40 Listening Room in `~/Applications/Bloodsynth.rollback.noindex/Build40.*/Bloodhound Listening Room.app/Contents/Resources/`. The sibling folder `../Bloodsynth Listening Tests/Bloodhound 0.18.0/` contains the debrief, credits, WAV hashes and separate fresh and repeat comparisons. An R prefix on an app filename denotes a repeat clip.
- Have the lead agent actually hear every clip. Give independent listeners anonymous audio first. Record what object and action they hear before showing the prompt, criteria or previous scores. Then compare source identity, naturalness, timing and unwanted sounds separately. Mark uncertainty. Distinguish listening from code checks and waveform measurements.

### Find the cause of each miss

| First cases | What to isolate |
| --- | --- |
| Basketball, dog bark, motorbike, balloon pop, skateboard | Compare a real reference, the unprocessed candidate, its rendered solo and the full mix. Check the attack, body resonance, texture, decay and variation. Preserve the skateboard pan. |
| Wine glass, gate, thunder | Mute individual layers to locate the unwanted thud, jingle or metallic strike. Check whether the noise is baked into the recording. |
| Fluorescent light, microwave, bowling | Check that the sustained buzz, fan before the beeps and pin crash each have a source, enough time and an audible place in the mix. |
| Owl, toast scrape, keyboard, purr, delayed third knock | Keep these successful examples as regression checks. Preserve the positive human judgment even where automated reviewers disagreed. |

For each case, trace the interpreted action, eligible recordings, shortlisted candidates, chosen source and final mix. If the right sound never enters the shortlist, fix [retrieval](../studio/takes16.blood), coverage or synthesis. If a credible candidate loses, inspect [ranking](../studio/rank16.blood) and [selection](../studio/select16.blood). If the solo sounds right and the mix fails, inspect [composition](../studio/compose9.blood), processing and layers. Document which change helped by comparing one change at a time.

### Train and evaluate

1. Reserve new everyday prompts, paraphrases and unseen source recordings before tuning. Keep related recordings, excerpts and paraphrases together when separating training from evaluation. Keep the reviewed set for development. Respect edition, attribution and source restrictions.
2. Build comparisons for the **same request** using several eligible performances. Include clean but wrong materials, convincing timing with a fake source, missing phases and intrusive layers. Keep both-bad outcomes separate from preferences. The nine scored pairs alone are too small to establish generalization.
3. Train in Blood offline. Test whether the learned scorer picks the more convincing performance when both versions have the same words and timing. Compare with Build 40 and the same candidates without the new scorer. The [experimental confidence predictor](Build-40.md#did-prior-ratings-predict-what-worked) performed worse on ranking when audio was added. It remains outside Director.
4. Compare anonymous, level-matched playback across several seeds. Retain original renders to check loudness, dynamics and explicit instructions. Report wins, ties, both-bad cases, regressions and missing outputs separately on familiar and untouched briefs. Label AI and human assessments separately. Keep the baseline if the candidate lacks convincing evidence on new sounds.
5. Deliver a new local Listening Room session with independent scores and notes. Give it its own log and immutable clip mapping so Build 40 feedback survives. Preserve the previous verified app, the user’s open work and editable Director cues. Follow the repository’s pinned build, native tests and release checks.

## What happens on Create

1. [Read the brief](../studio/scene11_read.blood). Preserve explicit sources, negatives, units, selection and edits. A [sparse classifier](Plan16.md) can supply a missing action when a short description is sufficiently specific. Another [classifier](../tools/state17_train.blood) learns predicates such as a machine catching, failing or spinning down. Rules verify whether that action makes sense for the subject.
2. [Schedule the performance](../studio/compose9.blood). Choose eligible sources, synthesize layers, calculate distance and movement, and enforce the event clock. [Intervals](../studio/clock17.blood) and [changes of pace](../studio/rhythm18.blood) are explicit constraints. [Object handling](../studio/contact17.blood) and [action-specific voices](../studio/verb18.blood) use authored choices. The learned models and these rules work together.
3. [Audition candidates](Takes16.md). On an automatic request the local worker may try different sources, seeds or balances. It measures the mix and, on supported paths, the lead in isolation. Four [neural networks](Ear16.md) estimate broad traits. A [pairwise ranker](../studio/rank16.blood) adds narrower actions. A second [listener](../studio/coach17.blood) compares channel energies in 10 ms windows with the requested performance.
4. [Keep or reject a change](../studio/judge9.blood). Technical checks, source eligibility and requested features constrain which alternate can win. The [selector](../studio/select16.blood) uses relative costs, which have no interpretation as a probability that a user will like the result. The app keeps editable cues and reports evidence. A detailed report can still miss the main thing a person hears.

## Training and limits

[Build 40](Build-40.md) extends the components below. A [second planner](Plan20.md) adds 58 action categories, and a [timing classifier](Sequence20.md) recognizes phrases about order, pacing and rests. The [hybrid listener](Ear20.md) adds boosted trees to the neural scores. [Twenty specialist comparisons](Detail20-results.csv) help distinguish actions on similar objects. The new models improved several recurring examples. The number of convincing matches on 32 fresh prompts stayed level.

| Component | Supervision and evaluation |
| --- | --- |
| Event language | 1,551 synthetic captions, 92 events plus abstention. The compact model stores 39,260 coefficients. It accepted 63 of 92 development descriptions, all correct, and rejected 26 out-of-scope examples. The authors used these examples for tuning. |
| Machine phase | 379 synthetic predicates, 610 features, seven labels including abstention. On 48 reserved descriptions the classifier alone got 36 of 36 positive and 8 of 12 negative cases right. Guards remain necessary. |
| Audio traits | 5,761 CC0 recordings. Four 28 → 96 → 56 networks with 32,864 weights and biases. Fit on 4,042 recordings, selected on 566, evaluated on 1,153. Mean ROC AUC across tags went from 0.8126 to 0.8423. Related-sound discrimination was harder at 0.7211. See [splits and per-tag results](Ear16.md). |
| Finer actions | 298,944 training pair presentations with hard and random negatives from the same fit set. Validation retained 43 concepts. See [scores by concept](Rank16-results.csv). Pairs include reuse. Labels come from metadata. |
| Timing and motion | Five linear ranking heads fit on 80,281 generated comparisons. Each head sees eight measurements. The 209 procedural source voices are split by index into 168 training and 41 reserved voices. The same generator produces both partitions. |

To train the last listener the [trainer](../studio/coach17_fit.blood) renders procedural effects and derives stereo energy envelopes. It constructs pairs with one controlled change, such as an extra contact or an interrupted sustain. Background texture, decay and balance vary with the seed. Logistic ranking learns from the difference between the two feature vectors. Both performances can be hard to tell apart. The local app reads real rendered samples at inference.

| Relationship | Fit pairs | Reserved pairs | Correct preference | Tie | Wrong preference |
| --- | ---: | ---: | ---: | ---: | ---: |
| Contact count | 15,769 | 3,849 | 3,031 | 323 | 495 |
| Stereo crossing | 16,128 | 3,936 | 3,936 | 0 | 0 |
| Level change | 16,128 | 3,936 | 3,936 | 0 | 0 |
| Continuity | 16,128 | 3,936 | 3,704 | 12 | 220 |
| Clean onset | 16,128 | 3,936 | 3,193 | 519 | 224 |

The first four heads were added in Build 38. A simple first generator gave every head a perfect score. Adding masking and decay exposed count errors. A noise-floor estimate raised strict count wins from 2,837 to 3,031 on that harder development check. The last head was added in Build 39 after listening exposed a thump before a hiss. These are constructed comparisons used for development. They establish neither generalization to unfamiliar recordings nor the quality of generated scenes. The motion and gain interventions are particularly easy to separate. [Actual listening results](Build-39.md) are reported separately.

## Reproduction

Use the [pinned offline toolchain](../README.md#build-the-mac-app) in a private development copy. The [event language](Plan16.md) and [audio trait](Ear16.md) notes give the corresponding commands. Only the acoustic trainers require the CC0 feature table from Full. A Core build can reproduce the other fitted weights. Write generated files separately so a failed process cannot truncate a working model.

```sh
blood run --release tools/state17_train.blood > target/state17.blood
cmp target/state17.blood studio/state17_weights.blood
target/bloodsynth sound train-motion > target/coach17.blood
cmp target/coach17.blood studio/coach17_weights.blood
blood run --release tools/rank16.blood -- target/ear16-training.tsv > target/rank16.blood
cmp target/rank16.blood studio/rank16_weights.blood
```

## What informed the design

- [WavJourney](https://arxiv.org/abs/2307.14335) separates planning from execution. [Genopatch](https://soniccharge.com/synplant) provides a commercial precedent for iteratively finding synth settings from a target. An editable result and iterative search both have prior art.
- [CompA](https://proceedings.iclr.cc/paper_files/paper/2024/hash/43c18853329c7504996b255252b6cb1f-Abstract-Conference.html) uses closely matched examples to expose compositional mistakes. [RiTTA](https://arxiv.org/html/2412.15922v1) probes relations such as count and negation. This motivated comparisons that isolate a single audible difference.
- [Kuan and colleagues, Table 2](https://www.isca-archive.org/interspeech_2026/kuan26_interspeech.pdf#page=4) measured 89.8% agreement on event presence and 93.5% on order under the condition that all target events were judged present. Those numbers concern their judges and data. [ELSA](https://www.isca-archive.org/interspeech_2026/suzuki26_interspeech.pdf) also illustrates the importance of separating order from event detection.
- [T2A-Feedback](https://arxiv.org/html/2505.10561) separates multiple criteria for feedback. [Tango 2](https://tango2-web.github.io/) uses preference pairs for audio generation. Here, [RankNet's pairwise idea](https://www.microsoft.com/en-us/research/wp-content/uploads/2005/08/icml_ranking.pdf) is applied to compact, measured features. The synthesis engine keeps producing the waveforms.
- [DCASE's perceptual evaluation](https://arxiv.org/html/2501.08587v1) distinguishes sound quality from how well a sound fits. Our local listening rounds rate the requested details separately from technical signal checks.

The reviewers used during development are AI listeners. Their votes trained an [experimental predictor](../tools/room20/fit/confidence20.blood) that performed poorly relative to a language-only baseline. It stays out of the app. The [Listening Room](../tools/room20/README.md) keeps ratings on the listener’s Mac. Nothing reads them for training automatically. A future preference study should retain a new blind split, group recordings by session where available, include ties and both-bad judgments, and check agreement with human listeners.
