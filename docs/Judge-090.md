# Hearing a composite

The local reviewer listens to each layer separately and then to the entire rendered scene. It can rebalance a footfall against a splash, soften a sharp edge or move the body of a hit closer to its attack. It cannot tell whether a real foot actually stepped in a puddle.

## Audition the result

Start at a comfortable volume. Compare the initial print with the selected take. Try a second comparison at matched loudness. A louder print can immediately seem better even if the event itself sounds wrong.

- Follow the main action. Does a falling object make contact before its echoes? Do smaller bounces weaken? Is the step still clear underneath the fabric?
- Check the setting. A close object should usually have a distinct attack. A distant one can lose detail. Check whether the tail and background seem to occupy the same place.
- Solo questionable layers. If a room tone has a second event in it, choose another recording. Fader changes can hide that event without removing it.
- Compare on headphones and in mono. Retain the version that serves the scene.

## What the measurements mean

A lower loss means that a print fits this search's targets more closely. Compare loss within the same request. A score of 0.1 cannot be translated into a percentage of realism or a probability of human preference.

1. **Separate layers.** The reviewer renders the same 48 kHz stereo layers used for playback. It caches their pre-fader audio. A new color, pan or room setting causes that layer to render again.
2. **Contacts.** Filters approximate bass, midrange and high-frequency energy on both channels in 5 ms intervals. The loudest 30 ms window gives a short-term level for each part. A layer's first substantial rise gives a rough onset.
3. **Competition.** The reviewer checks which bands the main action occupies at the same time as another sound. It also considers adjacent intervals, with greater weight on material immediately following the main contact. This is an energy heuristic. It cannot establish what an individual listener will hear.
4. **Perspective.** A background bed normally sits lower than a body or scrape. The intended faders influence these targets. Nearby splashes follow their own footfalls. The review allows variation between steps and looks for unexpected changes of level in a series of weakening impacts.
5. **Full print.** Each candidate plays through the stereo sum. The reviewer checks integrated loudness, true peak, sample clipping, edge jumps, abrupt transients, DC bias and mono compatibility. It also evaluates broad ranges of weight, brightness, width, punch and decay. Family and words such as “heavy”, “quiet” and “cave” influence these ranges.
6. **Decision.** A proposal needs a lower total loss and must pass separate checks for level, abrupt changes, DC, stereo correlation and regressions in layer balance and tone. A lower loss may trade one quality for another. Listen for the trade.

## Reading an edit history

The trial log gives the action, score, loudness, peak, acceptance and any rejection reason. The distance field in a composition trial measures competition, role balance, response timing and repeated-contact dynamics. It is independent of the final loudness target. The first trial can be only a fader move. Later trials include relative balance, response timing, tone and space. The local reviewer stops after ten consecutive rejections or at the requested budget.

The usual target is −20 LUFS with a ceiling of −1.8 dBTP. Quieter scenes can target −25 LUFS. Peak margin takes priority on brief transients. If the proposed starting sum already exceeds the ceiling, the reviewer first applies a protective trim to its editable faders. The comparison baseline includes that trim, even when requesting zero search passes. Both prints retain their actual fader values. There is no hidden final limiter.

The main contact, strikes and step clocks remain fixed. A supporting body, detail or room response can move at most 15 ms from its starting time. The reviewer preserves the seed, source key, pitch, length and layer order. It handles 2–16 internally generated layers on a new sheet up to 12 seconds, with at most 96 requested trials. It runs outside the audio callback and needs no AI service, microphone or file access.

## Development checks

Four native tests cover deterministic replay, protection of the main clock, bounded response shifts, impact order, keeping an editable protective trim and rejecting linked or excessive work. A separate small development exercise used only existing procedural sounds. Each row used one 2-second print, a main sound and two supporting voices, and the same text about heavy movement in a hall. The reviewer had six passes. These prints were deliberately mixed for testing. They are separate from the 100 creative requests.

| Main and supporting sounds | Initial loss | Selected loss | Kept |
| --- | ---: | ---: | ---: |
| Concrete strike, wood knock, glass ring | 2.509 | 0.790 | 4 |
| Two footfalls and fabric drag | 3.526 | 1.056 | 6 |
| Gate opening, mechanism, steel plate | 2.530 | 0.469 | 4 |
| Drizzle, driving rain, window wind | 2.615 | 2.220 | 2 |
| Howl, vocal tract, gale | 2.080 | 0.935 | 5 |

Listening to 24 kHz mono monitoring copies, the footfalls and gate action became clearer. The rain changed very little. The glass ring remained prominent in the impact even though the loss dropped substantially. These judgments come from a sighted review and have no independent listener ratings.

A separate upper-bound exercise used 16 procedural layers, each 12 seconds long, on a 12-second sheet. Six passes and an independent mix of the winning sheet took 1.02 seconds in a small release executable on this Mac. Its maximum resident set was 101,236,736 bytes. The second mix matched sample for sample. This exercise excludes library search, recording decoding, app memory and generation of alternatives.

Source files include [the analysis](../studio/judge9_bands.blood), [the search](../studio/judge9.blood) and [native checks](../studio/judge9_tests.blood).
