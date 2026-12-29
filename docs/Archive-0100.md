# The extended field library

Search for the event and the material together. Try `barred owl hoot`, `pigeon wings`, `truck brakes`, `diesel engine start`, `sewing machine`, `woodpecker call` or `fountain water`. The number at the end of a field name identifies the Freesound upload. A recording can include more than one event. A much quieter layer can account for a search hit.

## What to listen for

These notes come from listening to prepared excerpts through 24 kHz mono previews. They describe the source material before the Blood encoding and scene processing. Use the recording number to distinguish similar search results.

| Search | Recording | Listening note |
| --- | --- | --- |
| Owl hoot | 221672 | A resonant call with a quieter answer. |
| Barred owl | 110988 | Two clear phrases over insects. Keep that night ambience in mind when layering another bed. |
| Pigeon takeoff | 104954 | Several wings accelerate together. For a single close flutter, try 120107. |
| Sewing machine | 239349 | Individual clicks make the changing speed easy to follow. |
| Diesel engine start | 423606 | The starter turns several times before the engine catches. |
| Truck brakes | 22885 | A sharp sustained squeal gives way to the engine. Audition quietly. |
| Wind howling | 113173 | The tone rises and falls inside a building. For wind through trees, try 319700. |
| Faucet | 41634 | A brief trickle hits a plate. Compare the continuous fountain in 317131, where the cicadas sit well behind the water. |
| Gravel footsteps | 245037 | Distinct footfalls with birds and air movement. For indoor wood, try 119132. |
| Light rain | 393442 | Fine, steady drizzle. The heavy rain in 58488 also has windshield wipers. |

## How to use the credit record

Before sharing a sound, check each source in [the extended credits](licenses/field/Extended.md). The recording license is per source. Keep the uploader, title, recording link, license and change description for each [CC BY 3.0 recording](https://creativecommons.org/licenses/by/3.0/). [CC0](https://creativecommons.org/publicdomain/zero/1.0/) applies to the rights held by the dedicator. Collection credits are separate. Keep those with the collection or its adaptations. Encoding a clip in Blood does not transfer rights. A source’s license cannot guarantee clearance of incidental material. No publication is implied by these local tests.

Two collections contributed recordings.

- [FSD50K](https://zenodo.org/records/4060432) provides event labels and an uploader-supplied license URL, title, tags, description and name for each file. The selector accepts only the exact archived CC0 1.0 and CC BY 3.0 URLs. Every assigned event must be on the effects list. It then screens uploader text for rights conflicts, voice, music, composites and synthesis. Only selected ZIP members are requested. A recording’s current web page may differ from the archived metadata.
- [FoleySet](https://doi.org/10.5281/zenodo.20735877) supplies additional performed effects. The authors describe their CC0 selection in [section 4 of the paper](https://arxiv.org/pdf/2606.25980). Their CSV lacks individual license fields. This pass excludes the Human category, prior IDs, known conflicting license evidence and ambiguous source URL mappings. It also screens descriptions for specific physical actions and unsuitable content. The selector discards ambiguous identical waveforms even if several uploaders claim the same recording. A Foley label can describe a prop’s intended role.

## How the excerpt is chosen

The selector reads the original mono 44.1 kHz PCM and removes long quiet edges with guard time. Short actions can keep their recording’s full attack and decay. On longer recordings it measures power every 10 ms, groups events separated by less than a quarter of a second and limits each interval’s contribution to the score. This gives a group of active frames a chance to outrank a single click. If the strongest group fits, it keeps up to 70 ms before and 160 ms after the event. The maximum excerpt is 5.9 seconds. Where a sustained sound has no suitable short break, it selects a three-second window and penalizes loud edit points. The last step fades the edges and converts to two identical 48 kHz PCM16 channels. There is no stereo information in these recordings.

The importer rejects very quiet or malformed sources, mismatched channels and incorrect durations. A separate scan flags more than 1,000 near-full-scale samples per million, absolute mean above 0.015 of full scale, a continuous near-silent stretch over 1.5 seconds or peak-to-RMS ratio over 100. Those excerpts are omitted. Each retained source has a fingerprint of its full original PCM and another of the prepared WAV. These checks catch digital defects and exact duplicates. They cannot certify realism, identify every voice or detect every related take.

The separate [overlap checker](../tools/archive10overlap.blood) looks for repeated performances even when the upload has been trimmed or rescaled. It uses sample signs around local peaks to locate candidate pairs, then checks actual waveform correlation over an alignment spanning at least 70% of the shorter excerpt. It also compares 10 ms energy contours for different uploads by one person. A match is a reason to inspect a pair. Two different water drops can have almost identical loudness curves. Conversely, a repeated recording with a new background or substantial editing can evade both checks.

## What passed the private intake

The encoder accepted all 6,733 new excerpts across 2,108 uploader names. FSD50K contributed 6,339 and FoleySet contributed 394. Of these, 2,743 carry CC0 and 3,990 carry CC BY 3.0. The 865,605,491 frames span 18,033.45 seconds at 48 kHz, averaging 2.68 seconds each. There are 944 excerpts under one second and 675 over four seconds.

Each new full-source PCM fingerprint differed from the other new fingerprints and the 5,859 in the earlier intake. After curation, the overlap scan across those 12,592 recordings found no waveform correlation above 0.975 in 48,116 candidate comparisons. It samples likely alignments, so this result cannot establish that every performance is different. Listening also changed the search terms. For example, recording 452631 has a pronounced wood creak and clunk without a clear walking rhythm. Its search name uses `wood-floor-creak`. Its credit still gives the curator’s original walk label and uploader kyles.

The [release checker](../tools/archive10ledger.blood) matched each packer row to the intended prepared WAV and its source evidence. The regenerated credits matched [Extended.md](licenses/field/Extended.md) byte for byte. All 16 recordings discussed above appear in the packed set.

| Private 0.10.0 record | SHA-256 |
| --- | --- |
| Intake `manifest.tsv` | `dfc0c9f89ded96618848ef7a8be739b28d0219803cc2de07213d81e1c3b6aabd` |
| Encoder `bank.tsv` | `15f0510be17e93993bbc14239764b56891b53177d4b207339516f7cacf2627d9` |
| Credits `Extended.md` | `216e88260c471a54934f73e5319afca13b66a5e459c9a67d1a196562a579598c` |

## Repeat the private import

Keep all working files in an isolated directory ending in `.noindex`. Use the pinned toolchain and an external Blood cache. The product and its unit tests never need a network connection to play a model. Only a fresh source acquisition needs downloads.

1. Create independent `tool.main` packages for the importer and the FoleySet selector, with `.Fs`, `.Stdio`, `.Env` and `.Process`. Copy [archive10](../tools/archive10.blood), [archive10audit](../tools/archive10audit.blood) and [archive10terms](../tools/archive10terms.blood) to the importer package. Copy [archive10foley](../tools/archive10foley.blood) to a separate package under `fx/`. Build each with `blood build tool.main --release` and an explicit output name. Run `blood test tool --engine native --release` and `blood lint tool` in each workspace.
2. For FSD50K, verify the metadata, ground truth and documentation checksums in the credits. Keep only the split archives’ central directories for indexing. The importer pins six digests and documents the precise directory ranges. Create `zip`, `raw`, `wav`, `source`, `trim` and `retired` directories. In `omit.ids`, list the prior Freesound IDs and all FoleySet IDs. Reserve FoleySet for its own cross-check. Place the introduction to the credit list through the “Recording credits” heading in `header.md`. To reproduce a release, put column one of its credits table in `keep.ids`, one ID per line, excluding the header.
3. In `fx/`, reuse the verified FoleySet CSV as `source.csv`, original exclusion list as `excluded.ids` and the previous candidate hashes as `hashes.tsv`. List all earlier bank IDs and exclusions in `old.ids`. Create `omit.ids` for additional manual exclusions. The first selector pass writes `review.tsv` and `extract.txt`. Review these, extract only those named files from the checksum-verified archive and rerun the selector. It writes `additional.tsv` after comparing source hashes and listing conflicts in `duplicates.tsv`.
4. Put the previous FSD50K candidate IDs in `prior.ids`. Run `archive10 prior PATH_TO_OLD_RAW_DIRECTORY` to combine their fingerprints with the previous FoleySet ledger. Keep that immutable `prior.tsv`. Run `archive10 review` and `archive10 plan`. Review the selected rows, record further exclusions in `rejected.ids` and rerun the plan before acquisition. The generated curl lists request bounded individual members. Observe the host’s shared quota across all lists. Retry only incomplete or failed transfers.
5. Run `archive10 8500` to process the available set up to the given limit. The importer checks member headers against the pinned central directory. System funzip verifies decompression and CRC. FFmpeg applies the Blood-selected interval, fades and rate conversion. Keep `manifest.tsv`, `licenses.tsv`, `credits.tsv` and the WAVs together. Run `archive10 audit` and require an empty `flags.tsv` before using the packer. It compares full source fingerprints with the previous 5,859 candidate files and each other, checks prepared PCM, rebuilds the metadata joins and checks exact credit alignment.
6. In a space-constrained private workspace, `archive10 retire 500000` reopens and verifies each eligible compressed member of at least 500,000 bytes, then verifies its selected interval and prepared WAV. It saves a receipt with the compressed, original PCM and prepared WAV digests, member path, source URL, range and license before removing that temporary compressed member. The next plan skips those IDs. Ordinary audits use the saved source evidence and freshly check the prepared WAVs. `archive10 recheck` requires all original members and is for fresh source workspaces. A prepared WAV by itself cannot reconstruct the full original.
7. Build the overlap checker as its own `tool.main` package. Pass the old FSD50K directory, old FoleySet directory and new archive directory in that order. Review `overlap.tsv` and `contours.tsv` with the source credits and audio. On conflicting attribution across a near-identical group, exclude all questionable new members. Record exclusions in `rejected.ids`, repeat preparation and run the audit again.
8. Feed the accepted rows to [fieldpack10](../tools/fieldpack10.blood). Build [archive10ledger](../tools/archive10ledger.blood) in a separate `seal/` package under the archive directory. From `seal/`, pass the absolute path to the packer’s `bank.tsv` as the only argument. The checker reads each delivered WAV, verifies its digest and frame count, and matches its name, tags, source interval, source fingerprint, uploader and license to the intake records. It rejects duplicate IDs or unresolved audit flags. Use the resulting `Extended.md` for release credits and retain `accepted.ids`, `unused.ids` and `totals.txt` for the audit.

No additional independence or realism is assumed from multiple IDs. Natural ambience can contain noise, distant activity and incomplete actions. Audition the prepared and rendered versions at a comfortable level. Check the source credits before external use.
