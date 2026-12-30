# Rack and Mix

Press **⌘2** and choose **Sketch** to browse 113 instruments. **⌘F** searches names, families and score keys. Try `flute`, press **↓** to choose a result, then **P** to try its suggested pitch. **[** and **]** change families without interrupting the current sound. See the [Rack instrument list](Score.md#browse-the-rack) for the complete set of new keys.

## Compare an effect with the master

1. Open **Rack** with **⌘2**. Select **Cinema drum** and click a few steps. Press **L**, then **Space**. The waveform marks attacks at their printed sample positions. The shaded section after the last grid line includes any release and room tail beyond the bar.
2. Press **↑** or **↓** during playback. The new voice takes over at the same point in the loop. A sound that has already decayed may stay quiet until the next attack. Turn Loop off to audition individual attacks with **One hit** on the first step.
3. Click **Mix** or press **⌘3**. The green transport identifies what you still hear. The highlighted Foley source tells you what the next mix will use. A new mixer follows a playing Rack up to 122 seconds and inherits its Loop setting. A saved mixer retains its previous route. **K** explicitly routes Rack to Foley.
4. To compare at the same point, enable **Loop** in both desks and click **Play Mix**. Adjust a fader and release it to hear the update. A live Rack route with equal print lengths lets the original preview and the master share one running audio unit. A different route, frozen input, longer bed or one-shot can start a new preview from the beginning.
5. Press **Esc** or click **‹ Rack**. The instrument selection stays in place. **Play Rack** or **Return** switches back to the Rack print. **Space** stops the sound you currently hear. Use **⌘Z** to undo a Rack edit from before your trip through Mix.

A loop always includes its printed tail. A change in print duration preserves the fraction played. Clearing a sketch, returning Home, leaving a Source session or losing window focus stops its preview. See [Playback](Playback.md) for other desks and [Recovery](Rack-Recovery.md) for the differences between local undo and a project checkpoint.

## Set up the window

**B** or **Hide bank** in Rack gives the waveform the full width. **B** or **Show bank** restores the instrument list. The arrow keys still work with the list hidden. On the Home instrument, **F** toggles focus. These two choices and the main window frame belong to the local Mac. Loading a project leaves those choices alone. A project records the instrument and score, and opens with audio stopped.

## What happens during a render

A background bounce uses its own snapshot. Subsequent edits change the working project. Rack and Mix report the queue status in their footer when space permits. The desk session can start the next queued job as the previous worker exits. **Studio → Show bounces** opens the destination.

The callback reads a complete preview at a time. While one replacement is blending, the editor keeps the latest pending edit. Switching desks can carry this pending edit along. The callback blends up to 64 frames at the beginning of the next block and only then releases the old buffer. A loop wrap during the blend continues reading the previous print from its beginning. A large score or mix can still occupy the interface while it renders. Streaming Timeline and Finish previews have separate refill deadlines.

## Development checks

Build the standalone studio test executable in a private checkout using the pinned Blood toolchain.

```sh
blood test --engine native --release -k 'workspace monitor'
blood build studio.main --release -o target/studio
target/studio --workspace-check
```

The check uses a permanently muted Core Audio output, a native offscreen window and temporary projects. It changes all 113 voices, visits Mix 113 times, compares the master 57 times, exercises a switch while a replacement is queued and checks two background WAVs against the unchanged snapshot. The frame counters must agree with complete loops plus the current position. [Callback tests](../device/rack_tests.blood) also check the blend across a wrap and count allocations and buffer copies.

During development, two offline captures each exercised 80 rapid changes over 327,680 stereo frames. All samples matched the printed sounds and expected blend within 0.0000001. Listening to the drum intensity changes gave five evenly spaced attacks. Switching between a decayed hit and a sustained noise produced abrupt bursts even though sample order was intact. These captures used the callback's rendering code and a scratch buffer. They do not measure physical output, device scheduling or perceived smoothness for every combination. Repeat the mouse and keyboard comparison above on the intended listening setup before signing off.
