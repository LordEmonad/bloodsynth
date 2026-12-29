# Bloodsynth 0.7.0 · build 22

Private Apple silicon preview for macOS 15 and later. This update covers the standalone app and the shared offline engine. The installed AU, VST3 and CLAP instruments stay on their previous builds. No distribution signing or notarization.

## Listen first

In **⇧⌘L → Models**, search for `ref.door.shut` and press **Return**. Use **Space** to play and **V** for the next take. Compare `object.impact-1`, `object.impact-1-glass` and `object.impact-1-steel` at the same settings. The first is short and low. The two high rings differ in pitch but are hard to identify by material alone.

Read the [five sections](Models-070.md) and [local analyzer](Modal-070.md) for provenance and use. Files 01 and 02 in the private listening pack compare the crystal recording with its fit. Files 04 and 13 compare a synthesized gravel sound with its second-generation fit. File 14 is a three-event local direction. Files 15 and 16 came from disposable connected project sessions.

## What ran on this Mac

| Check | Result |
| --- | --- |
| Native workspace tests | 1,154 of 1,154 passed in debug and again in release. Check passed. The 41 lint advisories matched the previous build log byte for byte. |
| Release build | Fresh offline Blood 0.0.23 source snapshot and cache. Six application link maps and three real-time IR audits passed. Existing measurement fixture matched exactly. |
| Catalog | 2,753 keys plus 82 legacy generators exposed to Director. 130 project operations. Frozen sections and reference counts checked in the native suite. |
| Full bank | 3,136 default renders, 278,226,685 frames. Includes all 692 reference takes. No invalid, nonfinite, near-silent or over-full-scale outputs in this run. On this Mac the clean CLI took 48.82 s wall time with other work active, 51,429,376 bytes maximum resident set. |
| AppKit | Used a separate disposable GUI build to search, switch door takes, adjust pitch and insert into Cues. The editor showed the new layer. Release window, picture, proof, workspace and Director checks passed. |
| Muted session | 210 UI frames, 31 resizes, 10 seeks. The last audio trace showed zero late callbacks, allocations, copies or faults. The deliberate 256-event overload dropped 192 control submissions as expected. Every accepted event retired. The device matrix was unchanged. |
| Saved work | Ten synthetic keeps reopened at the same attacks and boundaries. Thirteen cue sheets matched their source prints by numerical sample value. Some direct exports use negative zero at silent samples. Raw bytes can differ there. |
| Connected Director | Two live ChatGPT requests on disposable fixtures used the text and measurement route. One plan searched references and layered a latch with a door, then reviewed the result. The other fit a synthetic glass tap locally and sequenced it with the original. The saved projects reproduced both previews. |
| Cross-host | Eight integration tests passed. Catalogs, 13 cue renders and both project renders matched across the two hosts. See [shared audio](Shared-audio.md). |

## Open issues

Agent listening found convincing timing on the door, a recognizable short dog bark and paired gravel contacts. The reconstructed gravel has a rougher high end. The kettle includes a click and the thunder has a wind-like wash. Some engines, animals, cave echoes and close metal sounds remain stylized. Neither human realism nor blind preference is established. A real recording is still the strongest reference when exact identity matters.

This is a selected port. It does not include every row of the wider source inventory. The numbered profiles use simulated frequencies with authored damping and excitation. Recording-derived models use compressed measurements. Neither represents a complete acoustic simulation. The ranks measure how closely choices satisfy the implemented tests. Check the result by ear.
