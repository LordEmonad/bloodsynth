# Additional action classifier for Bloodhound

The [new specialist](../studio/plan20.blood) supplements the [92-event planner](Plan16.md). Both models are small sparse multiclass classifiers written and trained in Blood. A short description can now target one of another 58 performances. Examples range from a fluorescent tube humming, a blacksmith hammering and billiard balls clacking to a magical projectile, a portal and a frost spell. Each new route has a distinct playable primary voice. Some include a second responding layer.

## Training

The [trainer](../tools/plan20_train.blood) contains authored, synthetic noun and action sets per intent, additional free phrases and one reserved phrase per class. It expands compatible pairs in both orders and introduces spelling noise by dropping an internal character. This creates 3,640 positives, including 1,084 perturbed copies. These are variants of a much smaller vocabulary. It also fits a single rejection class on 328 descriptions from both an authored hard-negative list and a deterministic subsample of the older planner's fitting captions.

As in the earlier model, features include word identities, adjacent word pairs and character trigrams and four-grams. Stochastic gradient descent minimizes softmax cross-entropy over 28 epochs. The model stores 37,520 quantized coefficients across 10,758 observed features. The production app reads [packed weights](../studio/plan20_weights.blood) through the shared decoder. The original spelling and requested count, original recording selection, exclusions and clock are preserved. Explicit actions have priority. A confidence threshold, margin test, lexical compatibility check and additional safety conditions can reject an inferred action.

## Local development measurements

| Variant | Top label correct out of 58 | Accepted | Correct among accepted | Rejected other requests out of 60 |
| --- | ---: | ---: | ---: | ---: |
| Earlier experiment using all prior fitting captions as negatives and tighter thresholds | 43 | 27 | 27 | 60 |
| Selected model with subsampled ordinary negatives | 55 | 46 | 46 | 57 |

The first row is a training experiment on the same 58 new categories. Build 39 had no dedicated classifier for these categories. The earlier app could already realize some of the same meanings using other routes. Thinning the rejection set reduced the tendency to reject correct phrases with extra context. The three subsequent false positives involved a frost-covered object, throwing keys and a river made of another material. Additional compatibility checks address those cases at runtime. Neither row includes those final checks or prior explicit routing.

These are developer-authored cases used to select the setup. They cannot establish generalization, audible quality, gains over the entire previous app or user preference. A confident event label can still produce an unconvincing sound. Multistage descriptions depend on the existing clause planner. The classifier learns no dialogue or music.

## Reproduce

From a prepared source checkout with the pinned compiler and isolated cache, run

```sh
blood run --release tools/plan20_train.blood > target/plan20.blood 2> target/plan20.log
cmp studio/plan20_weights.blood target/plan20.blood
blood test studio --engine native --release -k Plan20 -k Plan16 -k Scene11
```

The earlier trainer source must be present because it supplies negative examples. No network, private recordings or listening-room votes are needed for training this component.
