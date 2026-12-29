# Sound Library

**⇧⌘L → Models** opens the [built-in model library](Models-070.md). Choose **My files** to return to your own recordings and versions. A local fit lives in Models until you leave Library. Save a sheet or add it to Cues to keep it.

Press **⇧⌘L** on the instrument. Library keeps a local collection under `~/Music/Bloodsynth/Library`. Each entry contains an independent 48 kHz stereo WAV, analysis and, for Forge captures, the editable patch. Your original files stay in place.

## Build a collection

1. Open **Forge** with **⌘7**, select a patch and press **Escape**. Open **Library**, type a title and click **Capture**. The input button cycles through Gesture, Rack, Forge, Sound DNA, Timeline mix, Source, the selected timeline layer and Finish. Prepare the source in its editor first. **Import** accepts local WAVs up to 60 seconds.
2. Type a collection and tags, then click **Save labels**. **Star** adds a favorite. These labels apply to all versions of a title. Reusing the exact same title with changed sound creates a new version. The previous version stays in the library.
3. Press **⌘F** and type words from the title, collection or tags, or try measured labels such as *short*, *bright*, *deep*, *wide* or *punchy*. Every word must match. ASCII matching ignores case. **Favorites** narrows the list. **Versions** includes older captures.
4. Choose a sound and click **Similar**. This clears the word filter and ranks other items by measured bass, brightness, stereo spread, attack, tail and relative duration. The selected reference is excluded. Click **Similar** again to leave this search. These are acoustic estimates. Search does not contact a model.
5. **Space** auditions the selected result. **L** toggles looping. Use **↑** and **↓** while playing. **Load Forge** restores an editable patch. **Load Source** opens a captured WAV as source material. Return to the instrument and press **⌘7** or **I** to edit. **⌥⌘Z** at the instrument restores the previous session checkpoint.

## Keep a variation and reuse its edits

Choose a sound and click **Vary +** or press **V**. Each press makes a new version with its own WAV. **Versions** shows previous takes. The name, favorite and tags still group them together. **Verify replay** or **R** rebuilds the selected sound and compares it with its stored print. A plain imported WAV has no earlier steps to replay. Vary it first.

Click **Pin recipe** on a variation. Choose a different source of the same kind and click **Apply recipe**. Forge recipes move the target's eight controls toward the same seeded values. WAV recipes repeat the saved Finish settings. Existing steps on the target run first. A recipe can contain up to 16 steps. A silent or clipped result, an unchanged step or a duplicate under the same title is refused. The recipe can take time to render.

Back up the numbered journal, WAVs and `Recipe-*.json` files together. The extra files store the original entry, each seed and amount, any Finish settings and expected audio digests. Losing one can leave a playable print without its edit history. A mismatched chain cannot be transferred. These steps only describe Library variations.

## Export

Drag **WAV** to a receiving application or click it to save. A selected layer retains its timing, silence and processing. Use [Timeline](Timeline.md) for direct layer drags. Click **4 variations** to create a fresh folder and reveal it in Finder. Each variation has a WAV, editable JSON settings and a meter report. Forge changes eight synthesis controls. Other sources up to 60 seconds use Finish variations. Batches reject duplicate, silent or clipped prints. Rendering is synchronous.

Back up the entire Library folder. The numbered JSON files form an ordered journal and the WAV filenames identify their contents. Leave them together. The journal supports 8,192 changes per library. Missing or modified audio cannot be exported as the original. Recapturing identical audio can restore a missing file. A conflicting file is preserved. Reopen Library after another process changes the journal.

## Command line

Choose a fresh folder for the example. Numbers after `forge` select a factory preset from 1 to 1,000. Other numbers identify immutable local entries. List entries to find their IDs.

```sh
cli=target/bloodsynth
db=target/DemoLibrary
"$cli" library forge "$db" 71 Tower
"$cli" library forge "$db" 410 Glass
"$cli" library label "$db" 1 1 Cathedral "soft bell"
"$cli" library forge "$db" 72 Tower
"$cli" library history "$db" bell
"$cli" library favorites "$db"
"$cli" library find "$db" Cathedral
"$cli" library near "$db" 1
"$cli" library export "$db" 1 target/First.wav
"$cli" library add "$db" target/First.wav Reference
"$cli" library batch "$db" 2 4 target/Variations
```

The CLI accepts 1–32 takes. It stages the whole batch before creating the result and refuses existing destinations.

For reusable edits, start with another empty directory. The first two variations become entries 3 and 4. Transfer both steps from 4 to Glass, creating 5. A seed must be positive. Amount defaults to 0.30 and can range above zero through 1.

```sh
cli=target/bloodsynth
db=target/RecipeLibrary
"$cli" library forge "$db" 71 Tower
"$cli" library forge "$db" 410 Glass
"$cli" library label "$db" 1 1 Cathedral "soft bell"
"$cli" library favorites "$db" bell
"$cli" library vary "$db" 1 41 0.30
"$cli" library vary "$db" 3 151 0.20
"$cli" library apply "$db" 2 4
"$cli" library recipe "$db" 5
"$cli" library replay "$db" 5 target/Replay.wav
"$cli" library export "$db" 5 target/Stored.wav
cmp target/Replay.wav target/Stored.wav
```
