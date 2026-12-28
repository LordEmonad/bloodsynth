# G1 player and listener evidence

The [qualification command](../app/qualification.blood) checks the consistency of exported receipts and an observer's manifest. **No human sessions are included here.** The [scripted listening fixture](../fixtures/listening.json) is useful for regression testing and is rejected as human evidence. Physical loopback, input hardware and release behavior outside the exercise still need separate checks under [G1](G1.md).

Use the same build for capture and review. Record the executable's build identifier and retain a copy with the raw receipts. Assign nonidentifying codes to observers and participants. Obtain agreement before exporting. Each receipt is an explicit local save. These commands read files without starting audio, using a microphone or changing a device.

```sh
target/bloodsynth qualify players /path/to/players.json
target/bloodsynth qualify listeners /path/to/listeners.json
```

Place each manifest and its receipts in the same folder. Each must be a regular, UTF-8 JSON file up to 1 MiB. Use simple sibling filenames ending in `.json`. Directory components and symbolic links are refused. Keep raw files unchanged. Output goes to standard output. Exit 1 means invalid evidence, 2 means incorrect usage, and 3 means a valid ten-person cohort missed the exercise threshold. Exit 0 reports a passing exercise or a valid listening summary. A listening summary alone cannot close G1.

## First minute

1. Recruit ten distinct people new to the instrument. Establish the same setup and instructions for everyone before starting. Include all ten first attempts, even if a participant needs help or runs out of time.
2. Start on the plate and ask the participant to strike, sustain motion and damp. Press **H** at the start of the timed attempt. Let the participant work independently. Observe any coaching and any release that failed to stop contact.
3. After completion or timeout, press **J** to export the result before starting another exercise. There is no automatic logging. Save exactly one receipt per participant. The checker rejects reused attempt identifiers. Avoid a practice run or replacing a failed attempt with a retry.
4. Enter the observations in a manifest. Review the raw receipts alongside the JSON report. If an attempt ends without a usable receipt, document the interruption separately and leave that cohort unqualified.

The manifest is one object with these required fields. Keep the original build and observer codes stable within a cohort.

| Field | Value |
| --- | --- |
| `protocol` | `bloodsynth/players/v1` |
| `build`, `observer` | Nonblank strings of up to 128 UTF-8 bytes |
| `observed_human` | Boolean true only for genuinely observed human sessions |
| `rows` | Array of ten objects, each with the five fields below |
| `rows[].participant` | Unique participant code, up to 128 UTF-8 bytes |
| `rows[].file` | Filename of the J export |
| `rows[].fresh` | Boolean confirming this person's first attempt |
| `rows[].unaided` | Boolean recording whether they proceeded without help |
| `rows[].missed_releases` | Nonnegative integer count observed during the attempt |

The J receipt uses protocol `bloodsynth/lesson/v1`, a 32-digit lowercase hex `attempt_id`, booleans `synthetic` and `completed`, and numeric `elapsed`, `slide_seconds` and `distance`. Durations are seconds. Distance is measured on the normalized plate. A completion requires at least one second of continuous movement covering at least 0.30 units, followed by damping before 60 seconds. Timeout is recorded at 60 seconds. Duplicate attempts and nonfresh participants invalidate the cohort. The command reports total completions separately from unaided completions. At least eight unaided completions and zero missed releases are required.

## Blind listening

Choose the fit change, listening conditions and planned rounds before collecting decisions. Use an edited mounting in Material and press **B** to compare that surface with its original under the same excitation. The ordinary comparison outside Material tests two different surfaces. Keep the participant blind to settings and answer assignment. Maintain comfortable playback levels and unchanged monitoring across a round.

Use ABX for identification. Hear A, B and X in full before voting whether X matches A or B. Preference mode asks which version the listener favors and allows ties. Press **S** to save each result after the decision. Do not expose the receipt or seed before voting. Use a new round for each subsequent trial. Retain incorrect choices, ties and any separately documented interruptions. Observe slow scrapes, changes in direction and releases for clicks in a separate listening log.

Use the same manifest fields as above with protocol `bloodsynth/listeners/v1`. Each of the 1–256 rows contains exactly `participant`, `file` and a boolean `blind` attesting that the participant was blinded. A person may contribute multiple rounds. A seed cannot appear twice.

The [Studio envelope](../studio/listening.blood) includes a protocol, synthetic marker, successfully completed label sequence and the [full trial result](../bench/trial.blood). Material comparisons also include the seven fit settings. The reader checks the following evidence.

- Two seconds of stereo at 48 kHz, aligned at the recorded offsets of 127 and 421 frames. The [regenerated stimuli](../studio/listening.blood) must reproduce the original RMS levels, common target, gains and peak ceiling on the same build.
- Completed labels match the requested sequence. The saved decimal seed and ordinal reconstruct the hidden assignment. The choice, correctness or preference must agree with that assignment.
- Scripted receipts and the reserved regression seed 336071 are excluded. Preference votes and ordinary surface identification are counted separately from material ABX.

The report gives descriptive counts without imposing a statistical threshold. Agree on an interpretation before reviewing results. The receipt format has no signature or participant identity. The observer remains responsible for consent, independence, blind conditions, fresh-player eligibility, build provenance and complete reporting. A modified receipt or invented roster can misrepresent those facts.

## Repeat the software checks

```sh
blood check app studio
blood lint app studio
blood test app --engine native -k qualification
blood test app --engine native --release -k qualification
```

[Tests](../app/qualification_tests.blood) exercise the scripted fixtures, changed votes and levels, attempt identifier format, movement boundaries, the exercise threshold and a missing release. The tests contribute no listener or player evidence.
