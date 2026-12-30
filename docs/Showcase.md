# Eight sounds from Core

Start with a [Core build](https://github.com/LordEmonad/bloodsynth#build-the-mac-app). The examples use built-in synthesis. You can listen without a recording bank, a provider or a microphone. Use a comfortable playback volume. The levels vary.

| Cue sheet | Duration | Listen for |
| --- | --- | --- |
| [Airlock](../fixtures/Showcase/01-Airlock.json) | 4 s | A light latch, escaping air and a low impact |
| [Cavern](../fixtures/Showcase/02-Cavern.json) | 4 s | A synthetic creature growl opening into a long room tail |
| [Behind the door](../fixtures/Showcase/03-Behind-the-door.json) | 8 s | Two close barks in steady rain |
| [Second bark](../fixtures/Showcase/04-Second-bark.json) | 8 s | A longer wait between the barks |
| [Hollow door](../fixtures/Showcase/05-Hollow-door.json) | 2 s | Three quick knocks with a much softer finish |
| [Motor pass](../fixtures/Showcase/06-Motor-pass.json) | 4 s | A motor spins up on the left and coasts down on the right |
| [Iron latch](../fixtures/Showcase/07-Iron-latch.json) | 2 s | The bolt releases, slides and comes to a heavy stop |
| [Spinning coin](../fixtures/Showcase/08-Spinning-coin.json) | 2.43 s | The rim bounces, wobbles faster and falls flat |

The final four are selected sound designs from the [synthesis study](Synthesis27.md). They were refined after listening. Only their generated cue sheets are included. For a quick experiment, copy the motor sheet, reverse the sign of `travel` and render the copy under a new name. Listen for the opposite direction.

## Hear the saved layers

From the repository root after building Core, run this once with a fresh output folder. Each WAV is 48 kHz stereo float32.

```sh
mkdir target/Showcase
for sheet in fixtures/Showcase/*.json; do
  name=$(basename "$sheet" .json)
  target/bloodsynth sound sheet "$sheet" "target/Showcase/$name.wav"
done
afplay target/Showcase/03-Behind-the-door.wav
afplay target/Showcase/04-Second-bark.wav
afplay target/Showcase/06-Motor-pass.wav
afplay target/Showcase/08-Spinning-coin.wav
```

## Recreate the comparison in Director

In the [app](Welcome-0120.md), choose **Behind the door**, create a take and load the suggested revision. Keep the rain unchanged. The saved sheets contain the resulting settings. To reproduce the edit on the command line, select layer 4 explicitly. Layer numbers here start at 1.

```sh
target/bloodsynth director new "Rain on a copper roof while a dog barks twice behind a closed door. Total duration 8 seconds." target/Showcase/Rain --seed 41 --passes 6
target/bloodsynth director edit target/Showcase/Rain/Cues.json "Move the selected layer 500 ms later" target/Showcase/Later --layer 4 --seed 41 --passes 0
cmp target/Showcase/03-Behind-the-door.wav target/Showcase/Rain/Take.wav
cmp target/Showcase/04-Second-bark.wav target/Showcase/Later/Take.wav
```

On the tested Apple silicon Core build each comparison is byte-identical. Successful `cmp` calls are silent. The second bark starts at sample frame 34,752 in the original and 58,752 in the edit. The difference is 24,000 frames, exactly half a second. The first bark stays at 4,656 and both rain layers span all eight seconds.

The [recording edition](Edition-0120.md) affects source selection. Check the app version and `target/bloodsynth sound edition` if you hear something different. For a listening report include the edition, take, time and the detail that sounded wrong. See the [ten-minute test](Alpha.md).
