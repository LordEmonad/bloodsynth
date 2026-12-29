# Find and shape a recorded sound

Open **⇧⌘L → Models**. Search for `knife scrape kitchen`, `gravel walk`, `bottle clink` or `door squeak`. Search `field` for the new collection, `FoleySet` for performed gestures or `FSD50K` for a wider range of recorded events. Each numbered result names one source. The number at the end is its Freesound ID.

- **Space** auditions the selected sound. **Try Director match** recalls the tested correction for the default take. **Return to base** restores the unedited model. **Director kept base** means there was no better result under the acceptance rules.
- **Find by WAV…** analyzes a local mono or stereo file up to 30 seconds. Use a short, isolated gesture where possible. It searches the field collection, renders six candidates and refines the closest one. The result is a suggestion. It can be unrelated if the collection lacks a good match.
- **Fit WAV…** builds a small resonance or texture model from your own audio. It is useful for editable tones. A string of separate impacts is a difficult case for this kind of fit.
- **Next take** changes the performance of a field model. Select a different result for an independent recording. **Reset** returns to seed 41.
- **+ Cues** adds the editable result at the playhead. **Save sheet…** keeps a short recipe. **Blood code…** includes the actual coefficients with the field instrument, so no WAV or lookup of that source is needed to play the export.

Changing pitch or scale also changes event speed. A higher pitch can finish early. Lowering it can crop the tail inside a fixed cue. Extend the cue to hear the rest. Room, brightness and force can change the peak level. Leave headroom in a mix.

## Direct it

Describe an action and an object together. “Someone walking slowly on gravel” asks for a slow performance. “A dog barking twice” looks for a recording with two observed barks. A small number of excerpts have extra listening notes about specific counts, winding down, background noise or an engine settling to idle. The word search favors these when relevant. Other entries rely on their source labels. An exact number, environment or sound quality can still be missed. Check the selected name, listen to the entire take and pick another if needed.

Try “recorded footsteps on gravel”, “a dog barking” or “a wooden door closing”. Exact names override word search. The original measured profiles, physical voices and creative scenes remain available by name. A field cue starts from the tested controls. Use seed 41 and zero additional passes when comparing with a stored calibration. Other creative passes can move away from it.

A connected Project Director can browse with `inspect.models`, create or revise a cue, use `cue.fit` with `text=auto` for a local audio search, and call `cue.match` to test adjustments against a project signal or a second layer. A short list of matching names and settings travels with the brief. Clips stay on the Mac for these operations. The separate audio provider mode can send an excerpt if explicitly selected. See [Match](Match-080.md).

## Repeat a comparison

Run from the repository with a fresh output folder. Replace the paths to use other examples.

```sh
synth=target/bloodsynth
key=field.a.glass-bottle-clink-135039
"$synth" sound models "bottle clink" references
"$synth" sound model "$key" Base.wav
"$synth" sound calibration "$key" Matched.wav
"$synth" sound calibration "$key" Matched.blood
"$synth" sound compare Reference.wav Matched.wav
"$synth" sound refine Reference.wav auto Closest.json 6
"$synth" sound sheet Closest.json Closest.wav
"$synth" project example Example.bloodstudio
"$synth" director project run Example.bloodstudio Check --plan fixtures/Director/FieldMatch.json
```

The sample plan puts two glass clinks one second apart and asks Director to bring the second closer to the first. Reopen the proposed project to continue editing. No connected provider is needed.

## What is in the code

Each definition holds a lossy model of an excerpt. It captures a specific performance including room tone, incidental noises and recording defects. It cannot simulate every way of exciting that object. It also carries a real storage cost.

1. Two independently screened collections supply short mono gestures. Both channels of the prepared WAV contain the same 48 kHz audio. The packer makes a common comparison reference with a sample peak of −3 dBFS. Resampling, excerpts, channel conversion and level changes happen **before** the comparison.
2. A 512-sample sine window advances 256 samples at a time. A lapped cosine transform retains signed coefficients. Sixteen groups per hop have independent scales. The lower bands and strong upper bands receive more precision. Quieter upper bands share pairs of codes. Overlap and addition reconstruct each gesture.
3. Blood compiles the coefficients directly. The cue stores the stable key and controls. Rendering uses no original file, network, external decoder or model service. Decoding and analysis run outside the real-time output callback.
4. The short search index measures the synthesized model at seed 41. It summarizes 44 frequency bands, 24 envelope positions and 12 attack positions. It checks for a shortened tail as well as matching the overall event duration. Only a rendered candidate can win.
5. Each source gets three small calibration trials. Level is tested first, followed by color moves in opposite directions. Retention requires a lower aggregate error, a separate validation check, bounded component changes, peak headroom, and no loss in waveform SNR. An unchanged result is valid. An optional longer match can change more controls.

## Reading the evidence

Base SNR is ten times the base-ten logarithm of reference energy divided by squared sample error. Higher is closer. It uses the full excerpt with no time shift or subsequent level correction. The separate matching score combines measured differences in spectrum, timing, envelope and level. Lower is closer. Validation checks additional properties, including autocorrelation, channel balance and dynamics. None of these numbers is a probability of sounding real. A quiet gain correction may improve a score without an audible difference.

The repository stores original IDs, uploader credit and preparation notes in [Record](licenses/field/Record.md) and [Archive](licenses/field/Archive.md). [Evidence](licenses/field/Evidence.csv) gives the per-key comparison, chosen controls and BLAKE3 digests of the prepared WAV and coefficient string. The app carries the same records under `Contents/Resources/Licenses/Field`. Credit for dataset curation is separate from the recording licence. Treat a Foley label as a description of the intended sound. A prop can stand in for the named object.

## Reproduce the bank

Use a fresh private work area outside search. Keep the source archives and prepared WAVs there. The two acquisition tools and credit ledgers document their own inputs. The subsequent tools are standalone Blood entry points in namespace `tool` with the pinned workspace's `sound` and `audio` dependencies. Studio does not execute any ingested code.

1. Place the checked four-column manifests under `record/` and `archive/`. Each line holds a slug, terms, prepared WAV leaf and Freesound URL, tab separated. Put the clips in each collection's `wav/` folder.
2. Run `tools/fieldpack8.blood` with an empty `out/`. It rejects unsafe source text, excludes duplicate IDs and coefficient strings, and checks level and reconstruction. Rebuild the isolated sound package with the generated index and sets.
3. Run `tools/fieldaudit8.blood 0 1 3` into `audit.tsv`. For parallel runs split by first index and stride and merge by numeric column one. Run `tools/fieldrecipe8.blood` for calibration and evidence.
4. Run `tools/fieldnearest8.blood 0 1` into `signatures.tsv`, then run it without arguments. Compile with the resulting search index and calibration table. `tools/fieldblind8.blood 0 1 256` tests recognition using audio alone on evenly spaced source rows and a repeatable altered capture of each.
5. Recheck the exact credit and evidence sets. Run catalog renders, shared-host playback and listening checks before promoting a Mac build. The bank substantially increases compiler cache use, especially for workspace tests.
