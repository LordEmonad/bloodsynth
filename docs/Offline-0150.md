# Offline Director · What the model learns

## How it works

Try “I wanna hear a pooch barking a couple of times” and compare “A dog barks twice.” Director keeps the original text. For a new local description it can interpret a request prefix, a common inflection, a repeated sound word, a narrow spelling error or a phrase such as “every 500 ms.” Inspect the interpreted wording in the phases of the Director report. Protected model names, edit commands and existing locks have their own paths.

Director uses the event plan to find eligible local sources and construct alternative performances. It can look for related objects, actions and materials when an exact search fails. Eligibility and exclusion checks stay in force. The learned model uses the audio of a performance to estimate a small set of acoustic traits. Rules select relevant tag groups from the description. The learned weights say which combinations of audio measurements support each tag. An unfamiliar tag contributes nothing. This is supervised machine learning with a closed vocabulary. There is no generative language model, network request or user-specific training in this path.

The model can sometimes distinguish a ringing impact from a dull one. It cannot prove that the object is the one in the prompt or confirm the absence of incidental voices. The event clock, onset counter, stereo balance, dynamics, masking checks and existing mix safeguards provide separate evidence. The report may show an estimate, unresolved wording and an acoustic measurement for the same event.

## Training and inference in Blood

1. The Full build renders eligible library entries once from the CC0 portion of the original and expanded archives. [Recording credits](licenses/field/Archive.md) and [expanded library notes](licenses/field/Extended.md) cover the sources and dataset labels. Tags include search annotations. Only field.a and explicitly marked CC0 field.x entries are eligible. The tool rejects BY entries, duplicate source IDs and derived cuts. No user recordings or projects are involved.
2. [Feature extraction](../studio/trait15_features.blood) uses the same 48 kHz stereo measurements at training and scoring time. The 28 inputs describe eight frequency bands, envelope shape, attack, decay, transient activity, roughness, periodic repetition and spectral balance. Gain, seed, names and source identifiers are excluded. Each standardized feature also has a squared term, giving 56 model inputs.
3. [The trainer](../tools/train15.blood) groups neighboring Freesound IDs in blocks of ten. The block number modulo ten assigns blocks 0–6 to fitting, 7 to validation and 8–9 to evaluation. This reduces overlap between consecutive takes. It cannot isolate every uploader, session or device. Measurements and labels from the evaluation split never enter the fit or the inclusion decision.
4. For each predefined word group with at least 20 training positives, the trainer learns a one-versus-rest ridge regression. A shared Cholesky factorization solves the regularized equations. The regularizer is 0.12 times the number of training rows. Scores are scaled using the training RMS. A word group qualifies with at least four validation positives and validation AUC of 0.68 or higher. These choices are engineering limits for this release.
5. [Runtime ranking](../studio/trait15.blood) clips each score to [−2, 2], averages up to three eligible groups and adds a cost between 0 and 0.52. A poor score can trigger up to two more attempts for a short single action, or one alternate for an eligible short scene event. Explicit pins and legacy mix-only operations bypass automatic ranking. Timing, attribution, clipping and exclusion gates remain independent. Isolated scene scores describe an event before the complete mix.
6. The [separate waveform checks](../studio/listen15.blood) can detect a miss in the apparent number of attacks, direction of travel or level change. They operate on candidate audio in the offline worker. No training, feature extraction or model work is added to the live audio callback.

## Reproduce

Use a separate Full source tree, Blood 0.0.23 and an isolated offline compiler cache as in the [edition guide](Edition-0120.md). The extraction command writes compact measurements, source numbers and tag text to standard output. Keep that file private. Both model generation and scoring are Blood code. The optional measurement commands below leave the checked-in model untouched.

```sh
target/bloodsynth sound training-rows > target/training.tsv
blood run --release tools/train15.blood -- target/training.tsv > target/weights.blood 2> target/evaluation.tsv
cmp target/weights.blood studio/trait15_weights.blood
```

Core uses the same checked-in [weight data](../studio/trait15_weights.blood) with synthetic performances. The training pack is unnecessary for inference. Core timbres may differ from the recordings used for fitting.

## What the numbers mean

The local run used 5,761 distinct audio sources, with 4,042 for fitting, 566 for validation and 1,153 for evaluation. 56 tag groups passed the validation gate. Mean per-tag held-out ROC AUC was **0.813** using the clipped score. For a tag, AUC measures how often a randomly drawn tagged example ranks above an untagged example, counting a tie as half. See [the per-tag results](Trait15-results.csv). For instance, thunder had 25 test positives and AUC 0.943, while machine had 37 and AUC 0.621. Very small positive counts make several estimates unstable. An absent tag can also mean the description was incomplete.

AUC does not measure prompt success or predict how often somebody prefers the output. A short solo performance, a dense scene, a recording and a synthesized replacement can have very different error rates. Different prompt wording still changes the plan. Listen to final WAVs and compare a fixed set of fresh briefs on every revision. Do not treat the absence of mix warnings as a positive listening judgment.

## Larger local audio-language models

For a future open-vocabulary listener, test **CLAP2-XXS** first against this baseline. It maps audio and English text into a common vector space. Score each event with a compact positive description. Check counts, exclusions, order and stereo on the original stereo render. [RiTTA](https://aclanthology.org/2025.emnlp-main.173/) makes a useful case for testing event relationships separately.

| Candidate | Relevance to this Mac |
| --- | --- |
| [LAION CLAP2-XXS](https://huggingface.co/laion/clap2-xxs-audioxl-s1B) | Both encoders total 27.3 million parameters, about 109 MB at 32 bits per weight. One 224-component float vector per 12,587 recordings would occupy about 11.3 MB, excluding model, buffers, cuts and metadata. |
| [CLAP2-XS](https://huggingface.co/laion/clap2-xs-audioxl-s1B) | 48.3 million parameters with 320-component vectors. In [table 11 of the paper](https://arxiv.org/pdf/2611.11592#page=54), Clotho text-to-audio retrieval goes from 28.3 to 31.1 between XXS and XS, while MACS goes from 18.3 to 18.1. Larger weights alone do not predict the best result on this library. |
| [Original LAION CLAP](https://github.com/LAION-AI/CLAP) | A 48 kHz comparison point. The [unfused checkpoint](https://huggingface.co/laion/clap-htsat-unfused/tree/main) is about 615 MB. The public runtime depends on an external ML stack. |
| [tinyCLAP](https://www.isca-archive.org/interspeech_2024/paissan24_interspeech.pdf) | Distillation substantially shrinks the audio encoder. Open text still needs the matching text encoder and projection. A small audio checkpoint by itself cannot score arbitrary new text. |
| [Qwen2-Audio-7B-Instruct](https://huggingface.co/Qwen/Qwen2-Audio-7B-Instruct/tree/main) | The published repository is about 16.8 GB. This is a poor first choice for scoring several alternatives on an 18 GB unified-memory Mac. Unquantized weights alone leave little room for the OS, app and inference buffers. File size is not measured resident memory. |

The [CLAP2 architecture and front end](https://arxiv.org/pdf/2611.11592#page=50) would need a native Blood tokenizer, 32 kHz analysis path, 128-bin log-mel transform, patch and position encoding, transformer blocks, pooling and normalization. Precompute the fixed library vectors, then embed the prompt and the top few newly rendered events on demand. Compare the Blood port to published reference outputs before trusting the scores. Measure cold load, memory, latency per candidate, sound-effect retrieval, paired blind preferences and confusing near-neighbors on this Mac. Check distribution terms before packaging any third-party checkpoint.

None of these external weights or inference frameworks is in Build 36. The larger model comparison is research, with no local speed or accuracy claims for those checkpoints.
