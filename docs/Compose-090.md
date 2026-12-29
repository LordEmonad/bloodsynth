# Compose with the local sound library

In **⌘5 Director**, leave the provider off. Enter a new sound such as “A rusty iron gate opening with chains in a rainy alley” and click **Compose**. **Gate + rain** fills the brief for you. Press Return to submit that example. The Compose button runs locally even with a provider selected. Use the ordinary connected send action when you want a model involved.

A compares the original arrangement with B, the local refinement. Compare the attack and the end of the tail as well as the middle. A louder version can sound better simply because it is louder. Use **Trials** to see which edits Director kept. **Apply** moves the proposal to Cues, replacing the current sheet in one undoable change. Leave locks in place if the scene should stay intact. You can solo the chain, move a contact, change its gain or replace the recording.

## Give Director an audible event

- Try “Boots walking from gravel onto wooden decking”. Then try “Six heavy boots in a tunnel”. A free walk can keep one recorded gait. A fixed count, a surface change or an approach can use individually scheduled contacts. A recording can contain more than one contact.
- Try “A brass key ring bounces on stone in a stairwell”. The intervals between contacts shorten and the bounces lose energy.
- Try “A dog barking behind a closed wooden door during a storm”. Listen for the barrier, the distance and any secondary event that competes with the dog.
- Use “then” between actions. See [the current timing guide](Compose-0100.md) for absolute starts, total duration and review limits.
- For a precise starting point, search **⇧⌘L → Models** for a [cut](Cuts-090.md). A project recipe can pin the first layer by its exact model key.

## How the sound is built

Director reads a limited English vocabulary for the foreground, motion, materials and surroundings. For each role it ranks local recordings by metadata, remaining time and the kind of event needed. It can keep a performance intact or retrieve a measured interval from a recording. It can add procedural bodies, resonances, wind or other supporting sounds. All layers use one 48 kHz clock. Pitch, level, placement, distance, obstruction, room send and travel remain editable.

An ordinary six-pass run tries three arrangements. With one to three passes it tries two. At zero it uses one and skips refinement. Director compares measured renders, tag relevance and substitutions. A strong DC offset counts against a proposal. The [local review](Judge-090.md) compares solo layers and the summed output. If a proposed volume increase exposes a transient or excess offset, it can try up to three successively smaller boosts. Each accepted result still has to pass the safety and improvement checks.

The report gives initial and final error for the selected arrangement. It also records the candidate leads, individual edits, source keys and placement. A lower error cannot tell you whether the mechanism really sounds like the one you described. Incidental sounds, inaccurate labels, multiple actions inside a cut and the wrong sense of scale remain possible. Rooms and creatures use approximations. Try a different seed or replace the offending part.

## Reproduce a take

Run from the source directory. Use a fresh output folder for each request.

```sh
target/bloodsynth director new "A gate opens with chains in the rain" Gate --compose --seed 41 --passes 6
target/bloodsynth sound sheet Gate/Cues.json Replayed.wav
cmp Gate/Take.wav Replayed.wav
target/bloodsynth project example Test.bloodstudio
target/bloodsynth director project run Test.bloodstudio GateProposal --plan fixtures/Director/Compose.json
```

**Original.wav** is the starting mix of the winning arrangement. **Take.wav** is the final print. **Cues.json** contains the editable performance. **Review.json** contains the analysis. These are newly rendered scenes. They retain the source obligations of the [field collection](Field-080.md). The code contains compressed coefficients from recordings. The storage format does not waive rights or turn a finite recording into a physical simulation.

The [project operation](Director-operations.md) accepts the same brief and adds a lead key, family override, room and supporting detail controls. Authorized providers can request it, inspect the measured result and edit the same Cues controls as a local plan. The named ChatGPT route uses text and measurements. Generating audio, evaluating proposals and saving edits all happen locally.

See the [100-request method](Trial-090.md) and [build results](Build-24.md) for an account of what worked and what failed.
