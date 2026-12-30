# Offline event planning in Build 37

The [event planner](../studio/plan16.blood) can infer a missing source or action from a short English description. It chooses among 92 event descriptions, or declines to choose. The existing clock, event compiler and sound library then realize that choice. The model reads text. Evaluation of rendered audio happens separately.

## Examples to try

| Prompt | Expected interpretation |
| --- | --- |
| two digital pips | two electronic beeps |
| dawn chorus at sunrise | bird chirps |
| live wire crackling | electrical sparks |
| clip clop | a horse moving on hooves |
| a chopper | a helicopter hovering |
| throttle blip | an engine revving |
| making a smoothie | a blender whirring |
| toast is ready | a toaster springing up |
| bacon frying | a sizzling pan |
| two snapshots | two camera shutter releases |
| a buzz in my pocket | a vibrating phone |
| a blinker | the ticking of a turn signal |
| freewheeling | a bicycle coasting |

These are development examples. A chopper can also mean a motorcycle. The selected interpretation is a guess. Name the source and action explicitly when that distinction matters.

## Fitting the planner

The [trainer](../tools/plan16_train.blood) contains 1,551 hand-authored synthetic training captions. They describe 48 original events, 44 additional everyday events and a class for abstention. The examples contrast actions such as a kettle boiling versus whistling, a phone ringing versus vibrating and a car starting versus idling. Negative captions cover vague noises and competing interpretations such as a camera zooming or a phone keypad. No customer descriptions, projects, recordings or network requests enter this training run.

A deterministic shuffle feeds 28 epochs of stochastic gradient descent on multiclass cross-entropy. Features include words, adjacent word pairs and character trigrams and four-grams with boundary marks. The model skips common function words and some descriptive modifiers. The command copy retains these details for performance. The trainer encodes each feature as an integer, so a hash collision can make unrelated word fragments share a weight.

The 8,042 observed features produce 747,906 possible feature and class combinations. Pruning terms with absolute weights below 0.045 and quantizing the rest leaves 39,260 stored coefficients. Each eight-byte entry holds a four-byte feature key, two-byte class and two-byte weight. Both evaluation and deployment use the same [generated Blood feature extractor and packed scoring code](../studio/plan16_weights.blood). The app needs no training files, external model runtime or account.

Two local training runs produced identical Blood files and evaluation logs with the pinned compiler. To reproduce from the repository root, use the build environment in the README.

```sh
blood run --release tools/plan16_train.blood > target/plan16.blood 2> target/plan16-metrics.tsv
cmp target/plan16.blood studio/plan16_weights.blood
blood test studio --engine native --release -k Plan16
```

## When a prediction can change the scene

The wrapper retains the existing local wording and spelling pass. A short, single-event creation request can acquire a canonical description before planning. The app preserves the supplied details in the command copy and reports changed wording. The planner checks for edits, questions, explicit model keys, negations, multiple actions, existing action routes and named actors. The predicted event must preserve the parsed count and pass the action router. An explicit recognizable actor can gain a compatible action only under additional restrictions.

The additional 44 classes each have a specific stock voice. An existing library match takes priority over these expansions. At the end of the [action router](../studio/action14.blood), the fallback checks the two-word prefix and scores the remaining words independently. It can choose the associated voice only if the remaining words still predict that prefix. The action then uses the ordinary count and timing path.

The model declines when the abstention class wins, the winning logit is below 3.75, or its lead is below 1.85 or 33% of the winning score. These thresholds are heuristics. Scores are uncalibrated, and the first choice can still be wrong. The classifier cannot invent a new sound source or reason through arbitrary dialogue.

## Evidence and remaining uncertainty

One description per event and 26 out-of-scope examples were excluded from gradients. The corpus authors also wrote the evaluation descriptions. Wording overlaps with the fitted phrases. These checks guided changes to training captions and rejection thresholds during development, so they provide no independent estimate of accuracy.

| Check on the packed model | Result |
| --- | ---: |
| Expected class ranked first before abstention | 82 of 92 |
| Known descriptions accepted after score thresholds | 63 of 92 |
| Correct class among those accepted | 63 of 63 |
| Out-of-scope examples rejected | 26 of 26 |

The model accepted 38 of the 48 original development descriptions and 25 of the 44 additional ones. Downstream routing can still handle some rejected descriptions. For example, the model declined the description of a metro rolling into a station.

Seven [Core tests](../studio/plan16_tests.blood) passed in native release mode. They check packed rows, abstention, protected wording, ten original event plans, distinct playable cues for all 44 additional events and four actual offline renders. The cue checks include training examples. These tests establish routing and count behavior. They do not establish perceptual realism, human preference or general prompt accuracy. A fresh set of listener-authored briefs with anonymous playback is needed for those judgments.
