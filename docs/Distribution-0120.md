# What can travel with Bloodsynth 0.12

The [MIT license](../LICENSE) covers the original Bloodsynth code, tests and tools. Keep the separate notices for the adapted code, datasets and performances. This review used the retained files and local renders. It did not contact any services, check a live license page, authenticate uploaders or authorize publication.

## Choose the contents first

| Edition | Included material | Distribution review |
| --- | --- | --- |
| Core | Synthesis, adapted algorithms, numerical models and earlier spectral references. No playable Field recording payload. Field metadata and credits can remain visible in source. | Preserve the notices below. Check the older reference evidence, names, artwork, source history and release contents before publishing. |
| Essential | An optional 238 Field performances with 548 shorter cuts. | All 238 have individual CC0 entries in the retained FSD50K records. Include the three original ledgers, the selection credits, the cut map and collection notice. This is the reviewed starter candidate. |
| Expansion | The remaining 12,349 Field performances and 27,716 cuts, including BY and curator-only rows. | Keep private. Verify uncertain credits individually and review incidental content before considering wider distribution. |
| Existing projects and exports | Selected takes, rendered files, prints, project imports and user recordings. | Keep the original project and applicable source credits together. Review any additional media separately. |

A pack manifest lists the performances actually included. Its accompanying archive ledgers describe the **whole** source collection. Their presence does not mean that every recording ships in the pack. A cut, retimed layer or rendered print can still carry the parent recording’s credit.

## The Field audit

We joined the two model indexes to the [original evidence](licenses/field/Evidence.csv), [extended evidence](licenses/field/Evidence10.csv) and three ledgers. The 12,587 distinct IDs map to 3,419 uploader names. All 1,218,505,515 encoded coefficient bytes matched their archived model hashes. The tool checked 28,264 cut intervals against 9,548 parent recordings. It treats the parent as the source of the license.

| Recording evidence | Parents | Cuts | Treatment |
| --- | ---: | ---: | --- |
| [Original FSD50K](licenses/field/Archive.md) and [additional FSD50K](licenses/field/Extended.md) individually listed CC0 | 5,367 | 10,592 | Only reviewed IDs can enter Essential. The original ledger documents the common CC0 value for every listed ID. The additional ledger stores a per-row URL. |
| Additional FSD50K CC BY 3.0 | 3,990 | 7,335 | Never selected for Essential. Preserve uploader, original title, recording URL, license and changes for every use. |
| [FoleySet](licenses/field/Record.md) with a collection-level CC0 assertion | 3,230 | 10,337 | Held out. The 2,836 earlier and 394 additional rows lack a retained per-ID license crosswalk. The original ledger describes 449 FSD50K overlaps in aggregate. |

FSD50K by Eduardo Fonseca, Xavier Favory, Jordi Pons, Frederic Font and Xavier Serra and FoleySet by Sunshiyu Wang and Alexander Lerch have separate CC BY 4.0 collection credits. Retain the full author, curator, source, terms, disclaimer and changes sections of the ledgers. Bloodsynth selects, relabels, trims, converts, adjusts levels and encodes the performances. Source intervals are half-open at 44.1 kHz. Prepared intervals and cuts are at 48 kHz. The earlier evidence records the prepared WAV and model digests. Only the additional ledger includes a full source PCM digest. Verification here recomputes coefficient digests. Rechecking the earlier source audio requires the original material.

### What the starter covers

The selection contains 59 impacts and props, 42 footsteps, 50 machines, 38 weather and environment recordings, and 49 creature recordings. There are 176 original and 62 additional FSD50K entries from 191 uploader names. The 30,741,407 prepared frames are about 10 minutes 40 seconds. The coefficients occupy 22,247,051 bytes before pack metadata.

The first pass used model keys, tags, titles, individual credit records and known exclusions. The automated screen flags 268 archive rows across all groups, including 91 individually listed CC0 rows. Examples include speech, music or license terms, ambiguous background content and malformed title characters. Original title bytes for 77895, 80689, 103183 and 111905 contain legacy control characters. The export marks them visibly without guessing a replacement. Flags are review prompts. A clean title cannot establish the contents of a performance.

Listening to dry model renders and eight example mixes changed the selection. We removed 45 preliminary choices and added 37. In particular, 429322, 153282 and 74924 had voices among the footsteps. Other exclusions included chatter around animal calls, a short bark that sounded like a bubble, a piercing door squeak and wind noise on a microphone. The replacements include gravel crunch 419931, indoor steps 423710, paired barks 390804 and 390805, longer howl 398430 and metal door 429130. Room tone, incidental animal sounds and handling noise can remain. Short cuts can change the impression of a call or a gait. The quality review used 24 kHz mono listening copies. Ownership and third-party consent remain separate questions.

### Check a scene

Run `bloodsynth sound credits FILE` on the final saved cue sheet or project. Repeat after substitutions, cuts and prints. Keep the list with the exported audio. Check the [additional ledger](licenses/field/Extended.md) for any BY sources and preserve attribution through edits. Describe changes such as trimming, pitch changes, gain and mixing. Keep collection credits when distributing the datasets or adapted selections. Inspect user imports, externally generated audio and older flattened files independently. A bare WAV cannot reconstruct a lost list of source IDs. A CC0-only search filters BY recordings. It does not establish individual provenance for a FoleySet row.

## Other code, models and artwork

| Component | Retained evidence and checks |
| --- | --- |
| Blood and vendored audio | [Blood MIT text](licenses/blood/LICENSE), [Unicode license](licenses/blood/UNICODE-LICENSE.txt) and [third-party notices](licenses/blood/THIRD-PARTY-NOTICES.md). The [dependency inventory](release.md#license-inventory-and-operating-system-boundary) identifies the upstream revision for the pinned compiler and local `pkg/audio`. Keep compiler caches, toolchain binaries and SDK files out of the source package. |
| Bloodshot | [Bloodshot MIT text](licenses/bloodshot/LICENSE) for adapted cinema audio, time, analysis and verification code in `pkg/cinema`. The editor and other projects’ media are outside this distribution. |
| Instrument formats | AU, VST3 and CLAP use Blood code and local ABI declarations. Their package manifests depend on `resonance` and `engine`. Keep the original and Blood notices in each binary bundle. The reviewed tree contains no separate host SDK or validator package. Check branding and any subsequently added SDK files before distributing plug-ins. |
| Native sound ports | Keep [the complete Library directory](licenses/library/). See [Foley](Foley-070.md) for FoleyKit, sfxwright and SFX Forge, [procedural ports](Plink-070.md) for plinkfx, STK, Engine Sound Synth and 8bit-sfx, and [Glorb](Glorb-070.md). Preserve MIT texts and the STK permission notice. FoleyKit and plinkfx include separate sound dedications. |
| Modal data | The [modal source map](Modal-070.md#source-and-conversion) identifies the glass experiment from lmr9’s Freesound 178177 preview, thirteen adaptations under the [Phya zlib notice](licenses/library/Phya.md) and 34,121 numerical frequencies from [ImpactMat](licenses/library/ImpactMat.md) under CC BY 4.0. Preserve the transformations and credit Hyebin Cho, Bumsoo Kim and Joon Son Chung. No source geometry is included in those profiles. |
| Earlier recorded references | [Earshot](licenses/library/Earshot.md) code and [692 per-take credits](licenses/library/Credits.md) for 309 designs. The profiles synthesize from spectral measurements. The upstream credits identify 440 BigSoundBank, 200 Freesound, 33 Versilian and 19 Kenney takes as CC0. Several takes can share one source. Of the Freesound rows, 36 cite Openverse metadata and a preview. Review these secondary claims at source before relying on them for a public rights statement. |
| Artwork and documentation | [Fold](../bundle/art.blood) and the [icon container](../bundle/icon.blood) are generated in Blood. The [Welcome](screens/Welcome.png), [Director](screens/Director.png) and [Forge](screens/Forge.png) screenshots show the interface and examples. Review branding, screenshot reuse and documentation terms separately. The code license alone does not document a trademark grant. |
| Fixtures, platform and services | The reviewed fixtures contain project examples, test vectors and measurements. Exclude working recordings, exports, credentials and account traces. Apple frameworks and fonts, external validation tools and optional provider clients are separate installations. Review any later additions to the package. |

## Reproduce the checks offline

Use the [pinned Blood compiler](../README.md#build-the-mac-app) and a private temporary workspace. The [audit tool](../tools/rights12.blood) has no product dependencies. Set `SOURCE` to the current checkout and `PACK` to the Essential pack directory. The package verifier needs the current source indexes and ledgers but no full archive. The separate historical audit needs `ARCHIVE` pointing to the retained 0.11 source tree with both complete field banks.

```sh
umask 077
work=$(mktemp -d)/Rights.noindex
mkdir -p "$work/tool" "$work/results" "$work/cache"
cp "$SOURCE"/tools/rights12*.blood "$work/tool/"
cd "$work"
export BLOOD_OFFLINE=1 BLOOD_CACHE_DIR="$work/cache"
printf '%s\n' 'Workspace { toolchain:"0.0.23", members:["tool"] }' > workspace.blood
printf '%s\n' 'Package { name:"tool",entry:"tool.main",caps:[.Fs,.Env,.Stdio] }' > tool/package.blood
blood check
blood lint tool
blood test tool --engine native --release
blood build tool.main --release -o Rights12
./Rights12 starter "$SOURCE" "$PACK"
```

`starter` rebuilds the exact selection from the pinned metadata and checks the complete manifest, credit files, expected part names, lengths and BLAKE3 of each recording in the pack. Unknown files, extra recordings and mismatched credits fail. The general [pack builder](../tools/pack12.blood) supports other selections for private use. Its format check alone does not certify the starter list.

```sh
./Rights12 create "$ARCHIVE" "$work/results"
./Rights12 verify "$ARCHIVE" "$work/results"
```

`create` requires an empty existing destination and creates private files. `verify` recalculates them and compares every byte. `Essential.keys` is the sorted pack-builder input. `Essential.tsv`, `EssentialCuts.tsv` and `Notices.md` are the selected provenance, cut map and collection notice. Keep these three together alongside the pack. `All.tsv`, `Cuts.tsv`, `Exclusions.tsv`, `References.tsv`, `Summary.txt` and `Checksums.tsv` are audit records. The reference join checks the source index, take numbers and upstream credit descriptions. It does not reauthenticate the upstream recordings. Preserve previous results and review changes before updating any pin or selection.
