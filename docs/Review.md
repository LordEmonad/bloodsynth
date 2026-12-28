# Review a frozen candidate

Use `target/bloodsynth review template` to print an **empty, synthetic** JSON form. Save a copy outside the repository for the facilitator. `target/bloodsynth review FILE` checks a regular UTF-8 file of at most 1 MiB and prints an audit report. It reads no audio, contacts no participants and publishes nothing.

| Exit | Meaning |
| --- | --- |
| 0 | The template printed, or a supplied ledger is eligible for human review. |
| 1 | Unreadable file or invalid JSON schema. |
| 2 | Wrong arguments. |
| 3 | Missing, synthetic, inconclusive or blocking evidence. |

**The report always keeps `release_authorized` false.** This tool checks the arithmetic and consistency of a facilitator's declarations. It cannot authenticate people, consent, independence, payments, source ownership, blinding, levels, hashes, build provenance or creative work. Keep the recordings and raw receipts available for independent inspection. No human result is bundled here.

## Freeze the study

Use protocol `bloodsynth/review/v1`. Before rehearsal, record the 12 pseudonymous participant IDs in `original_roster`, balance assignments, set acceptance checklists, freeze the tested build and seal the rules and roster together. Record separate BLAKE3 digests in `build_hash` and `frozen_rules_hash`. All digests are 64 lowercase hexadecimal characters. Enter an independent observer ID. Leave the synthetic flag on for drills. Set `observed_human` and `frozen` only when supported by the source documents.

### Prepare a blind listening pair

`target/bloodsynth review pair reference.wav candidate.wav NEW_FOLDER 183742 > private.json` prepares one comparison. Provide aligned, distinct stereo WAVs at 48 kHz with the same frame count, up to 60 seconds. Select a new, independently randomized seed per pair. Keep the key and seed away from participants. Distribute only the two WAVs after a successful exit. Discard incomplete folders on any failure.

Both files use the same float encoder and anonymous filenames. The pair is attenuated to the quieter RMS with 0.10 RMS and 0.90 peak ceilings. The command checks the final levels and sends the orientation, original and share BLAKE3 hashes, frames and measured dBFS values to the facilitator. It never submits a vote. Archive the key separately from anonymized listener responses. Sample alignment, held-out provenance and blinding still need a facilitator.

### Sound family trials

The form lists 21 families. Keep at least one clean held-out performance per family. For each trial record a unique ID, patch, source and output hashes. A sound lead and a distinct independent listener submit blinded observations on identity, expressive range, fatigue and defects. Use randomized A/B order and keep the key hidden until votes are locked. Enter `candidate_side` as A or B and `choice` as A, B or tie. Give a reason even for ties.

Enter measured levels after matching, in dBFS RMS over the same selection. The validator uses a 0.10 dB tolerance within [−90, 0) dBFS. Also check full scene dynamics, quiet and dense transitions, masked dialogue, mono, headphones and small speakers before setting `scene_checked`.

An empty `objection` means no defect was reported. For an objection retain the original trial. Append a fresh blind evaluation using the same family, patch ID, held-out source and comparator. Set `previous` to the disputed trial ID, explain the fix and supply a changed result hash. A recurrence stays open. Reusing a candidate, skipping the retest or filing a separate clean patch cannot erase the objection. The file allows 256 trials.

### Paired professional crossover

Each professional keeps their normal tools, reusable libraries and templates. Give both arms equivalent resources, two unrelated rehearsals and unseen comparable A/B briefs. Record every outside creative step in `trips` or explicitly enter “none”. The blank form prebalances both tool and brief order. Keep contributors out of the 12.

| Discipline | People | First Print cap | Revision cap |
| --- | ---: | ---: | ---: |
| Instrument | 4 | 40 min | 10 min |
| Film | 2 | 30 min | 8 min |
| Game | 2 | 30 min | 8 min |
| Musician | 4 | 20 min | 5 min |

Enter positive elapsed milliseconds through accepted delivery. Include searching, playback, rendering, relinking and corrections. Retain failed attempts, record `failure`, and leave failed acceptance flags false. Test reopening and protected material separately. Missing comparisons block eligibility and never acquire invented timing values.

Savings are fractions computed per participant as (usual − candidate) / usual. The complete cohort needs a median revision saving of at least 0.30 and a nonnegative first Print median. The report breaks out instrument, post and musician groups and flags group slowdowns for investigation.

For both first and revised outputs enter paired hashes, matched levels and three different independent specialists' blinded votes. One pair earns one majority verdict per round. A split without a majority is a tie. A round needs a decisive verdict somewhere and at least as many wins as losses. Duplicate output evidence, a missing panel or an all-tie round blocks eligibility.

### Voluntary return

Offer another brief on equal pay with unrestricted tool choice in days 1–30. Record offer and outcome days. Keep the original twelve as denominator, including departures. Use `creative` only for substantive delivered work with a distinct output hash and a contribution description. Use `other`, `departed` or `no_response` otherwise. Record where the participant switched back, including “none” when appropriate. Nonresponse closes at day 30. A missing row remains incomplete.

The threshold is eight verified creative returns out of twelve. Treat this as a pilot with individual results. It cannot establish wider market demand.
