# Taste profiles in Director

A taste profile records five optional sound targets on this Mac. Start with one kind of sound, such as mechanical impacts. A target that suits that sound could move rain or a voice in the wrong direction. You can save separate profiles for different jobs.

## Compare, choose and refine

1. Press **⌘5** to open Cue Director. Try “A heavy airlock sealing in 4 seconds”, then “Make it wider”. Use **Depth** or **D** to cycle through 6, 12, 32, 64, 96 and off. Depth limits how many local trials Director may attempt. Search can stop earlier. Off renders the draft without extra search.
2. Use **1** and **2** to compare the before and after prints. When both have a measured loudness, playback matches them to the quieter side. Equal-length A/B prints can switch during playback at the same position. In **Meters**, the white ticks show the other print. Orange dots under the bars show targets for that result.
3. Select **Prefer A** or **Prefer B** to learn from the pair. A vote turns the local profile on. It leaves the sounds and the project unchanged. Repeating the same choice on a take adds no votes. You can reverse the last choice on that take while its learned values still match the current profile. Saving or reopening audio alone never votes.
4. Press **T** or click **Profile** to inspect the targets. Drag a control to pin its value. Use ↑ and ↓ to select a control, ← and → to change it by one percentage point and Delete to clear it. Pinned controls ignore votes. **Clear** reopens a control to learning. Turn off **Use for local searches** to bypass the profile.
5. Choose **Refine** to try those targets. **Critique** or **R** opens the listening notes for the resulting take. **Trials** shows kept and skipped edits with measured levels and scores. Use ← and → or the page buttons to browse. **Use take** remains a separate decision.

Exit the prompt field with Escape before using keyboard shortcuts.

## What the profile learns

Each vote measures the actual A and B audio again. A silent or ungated print cannot teach the profile. A control must differ by at least two percentage points to count. If nothing eligible differs, Director leaves the profile unchanged. For example, raising only the level should not teach a preference for brighter sound.

| Control | What it estimates |
| --- | --- |
| Weight | Low-frequency energy |
| Brightness | Upper-frequency energy |
| Width | Stereo spread after accounting for channel balance |
| Punch | Peak contrast against the surrounding sound |
| Tail | Energy remaining after the peak |

The first eligible choice sets a control to the preferred print’s measured value. Later choices move it toward the winner by 8–25% of the remaining difference, depending on the contrast between the prints. These measures cannot tell which aspect motivated a vote. Pin or clear unrelated controls before refining.

Explicit descriptor goals take priority over profile values. The profile never changes the loudness target or peak ceiling. **Reference WAV** analyzes a stereo recording up to 60 seconds and supplies all five targets, overriding the profile. **Clear reference** restores the usual brief and profile behavior. The reference distance runs from 0 to 100. A decrease means the measured characteristics moved closer. It cannot establish sample identity or artistic quality.

## Storage and sharing

- The working copy stays in memory. **Save as…** writes a small JSON file with the five numbers, pin mask and comparison count. **Open…** replaces the working copy with a saved profile. Save before changing projects or closing Director. **Reset** asks for a second click and clears the working copy. To replace a saved profile, explicitly save the reset copy over that file.
- Project Director (**⌘0**) shares an existing Cue Director working copy. In Project Director select **Cues** and try “Use my profile” locally. A Project Director session without an existing Cue Director copy can open a saved profile directly. Save to keep that choice beyond the session. **Learn locally** uses accepted project edits separately.
- In the Mac app, select a connected text model and enable **Include targets on next Send** in the room where you want to use the numbers. One Send can include multiple authorized Project Director review rounds. The option clears on a send attempt, on switching rooms or opening the model chooser. **Share history** is independent. Reference measurements can accompany a connected request. The profile file, its name and its vote count stay local.
- A project can retain the effective goal values in a take report or an accepted search plan. The native interface keeps the editable profile and permission to share out of the project. Review exported reports and plans before sharing them.

## Command line

Run in a private empty directory with the release CLI on your path. These examples stay local.

```sh
bloodsynth director new "A heavy airlock sealing in 4 seconds" Draft --passes 32
bloodsynth director edit Draft/Cues.json "Make it wider" Wide --seed 42 --passes 32
bloodsynth director taste learn Taste.json Wide/Original.wav Wide/Take.wav B
bloodsynth director taste set Taste.json punch 0.61
bloodsynth director taste inspect Taste.json
bloodsynth director refine Draft/Cues.json Personal --passes 32 --taste Taste.json
bloodsynth director refine Draft/Cues.json Reference --reference Wide/Take.wav --passes 32 --taste Taste.json
```

The command line accepts `weight`, `brightness`, `width`, `punch` and `tail`. Values from 0 to 1 pin a control. Use `-1` to clear it. The command `bloodsynth director taste reset Taste.json` writes a neutral profile over a recognized file. The save and reset paths reject unrecognized content. Passing `--taste` to a provider command explicitly selects the profile for that request. Effective numerical goals can be shared.

## Development evidence

In a synthetic airlock comparison, the wider B print measured 41.2% width and 53.5% punch. After learning B and pinning punch to 61%, a 32-trial refinement reached 28.9% width and 48.3% punch from 26.3% and 45.9%. A 96-trial budget stopped at 66 and reached 29.9% and 49.2%. The separate reference run superseded the pin and reduced measured distance from 10.3 to 5.3. Giving it a larger budget yielded the same distance.

Listening to level-matched offline copies, the wider comparison had a more diffuse release. The personalized and reference refinements sounded closer to the draft. Those trials demonstrate partial progress and leave room for stronger spatial edits. The preference in this fixture was selected to exercise the workflow. It does not represent a listener study.

The [native tests](../studio/taste_tests.blood) cover real rendered comparisons, pins, reversal, file replacement safeguards, reference precedence, compact layouts and the actual text prompt for a single opted-in project request. The prompt test uses no network connection.
