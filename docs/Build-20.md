# Bloodsynth 0.5.0 · build 20

Private local Mac preview. The standalone app is the deliverable. Existing AU, CLAP and VST3 instruments remain on build 18. No distribution signing or publishing. No Bloodline integration.

Start in [Explore](Director-050.md). Press **⌘5**, then **E**. Change the sound family and creative direction. Press **Return** for three editable proposals. The new models and the [critic](Critic-050.md) work without a provider.

## What changed when we listened

The first walking example sounded like regular bursts of noise. Heel roll, sole load, plank flex and a quieter contact texture made the individual landings clearer. Some steps remain hollow or too wet. The airlock has a distinguishable pickup, contact and pressure release. Glass has a strong initial crack, with a bright ringing tail. The largest creature can sound like a motor. These are design observations from auditioned examples, with no independent listener panel.

[The 90-print comparison](Trials-050.md) covers 30 family and style combinations. All 90 reproduced from their cues. All 18 directional walking prints moved right to left. No detected clips, abrupt-edge failures or clicks in this set. The separate delivery analyzer passed **42 of 90**, including **11 of 30** top choices. High-frequency floor changes remain the main warning. Two minimal storms were too quiet. Rain sometimes masks lightning. No delivery thresholds were relaxed. The search can favor a gain adjustment with little audible change at matched levels.

## Project and engine checks

- **PressureLock** retained three cinematic airlock proposals with the contact at sample 60,000. **Silence** raised the gate's contrast from 10.4 to 13.7 dB by changing only the rain before sample 81,600. The stronger trial was unnecessary. Each recipe produced a portable project, a preview matching the full Cues bounce, and an offline replay with identical project and preview bytes.
- The combined Bloodshot source build matched the catalog and rendered all five leading example cue sheets and both project Cues signals byte for byte. The isolated sound comparison preserved 148 earlier outputs over two seeds, including eight older planner examples per seed. The current language parser separately fixes creature briefs that mention caves.
- On disposable projects, ChatGPT requested local exploration and critical inspection. A second review retained the proposed airlock and called out the risk on small speakers. Offline plan playback matched the WAV. Embedded audio and project controls matched after excluding request history. A second connected test restricted editing to the rain. Its chosen spectrum regions produced the exact local Silence preview. These checks used project measurements. No private listening pack was sent to a provider.
- The [blind lab](Lab-050.md) offers matched listening, voting and family preferences. The five demonstration pairs and five fresh pairs use 0.4.0 single-design requests with a budget of 24 passes against 0.5.0's top ranked pick with eight passes per finalist. Requests can stop early. Sketch search adds work, so this compares two workflows at different computational costs. The fresh briefs use seed 233. No 70% preference claim follows from these checks.

## Local verification

The first Studio check exposed a playback fault on a 24 kHz route. The device reported 480 frames. The default client requested 882 frames at 44.1 kHz and the transport requested 960 at 48 kHz. The output unit now accounts for the converted duration before starting the callback. The upper safety bound remains 8,192 frames. No rate, buffer size, volume, microphone or default-device setting was changed. Physical behavior on other routes remains unverified in this run.

- Blood 0.0.23 in private build trees. Check passed. Native development and release each passed all 1,104 tests. Lint reported 41 existing advisories. The real-time intermediate representation checks and link map audit passed.
- Window drawing and text entry, 23 Rack edits, 23 transitions through Mix, 12 master comparisons, two identical queued outputs, render worker cancellation, preview, apply and undo passed. The Mac Explore window created a cinematic airlock, switched among all three designs and refused a new scene after locking a layer.
- The signed practice player accepted a complete A stream, kept voting locked across an interrupted B and unlocked after a complete replay. The practice pair remained unvoted. This verifies playback progress through Core Audio. Acoustic output at the listener's ears is unmeasured.
- The 120 s silent run processed 116,219,904 frames. Muted transport went through 37 wraps and rack through 72 with zero late callbacks in the recorded runs. The offline listening fixture matched. Picture timing, Forge, Glasshouse project, strict Finish analysis and 10 exported game assets passed. These short checks leave overnight stability and physical latency open.
