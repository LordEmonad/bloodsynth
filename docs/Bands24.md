# Learned contact synthesis and Director

Development work for BS-X.122. All training, synthesis and tests are Blood. Real recordings informed the fits. Only generated pressure and spectral gains are compiled into the instrument. Each render uses new seeded excitation. The installed app is unchanged.

## Playing the voices

| Key | Event | Director behavior |
| --- | --- | --- |
| `gesture.pan-fry` | Continuous tiny oil bursts with larger spits | One bed for a recognized frying request |
| `gesture.dash-relay` | Alternating pull and release in one cue | One relay in a parked car |
| `gesture.hook-release` | Groups of separating hooks under tension | One peel, with duration set by the pull |
| `gesture.coin-edge` | Wood impact, rim modes and irregular wobble | Audition explicitly. Automatic drops retain `gesture.coin-wobble` |
| `gesture.gravel-step` | Single weight transfer with heel and toe scatter | One event per footfall, placed across the listener |
| `gesture.ball-floor` | One inflated contact, with pressure and cavity modes | One cue per hard basketball impact. Free rebounds lose energy |

Previous keys retain their original renderers. New automatic plans can change. “Parking garage” now selects the existing diffuse large space. A plain garage or workshop keeps its shorter room. This is an approximation. Both connected design guides describe event counts for the generators. Existing provider opt-in and audio sharing behavior are unchanged.

## Method and research

[NoiseBandNet, Barahona-Ríos and Collins](https://arxiv.org/abs/2307.08007) motivates time-varying band gains. [DDSP-SFX, Liu et al.](https://arxiv.org/abs/2309.08060) motivates explicit transient synthesis. [A General Framework for Learning Procedural Audio Models of Environmental Sounds](https://arxiv.org/abs/2303.02396) connects learned textures with separate event control. [Simi-SFX](https://arxiv.org/abs/2412.18710) discusses conditioning and training transient estimates alongside spectral reconstruction.

This is a small adaptation. It does not reproduce those networks or train end-to-end on waveforms. For each event type a 12-input network with 16 softsign hidden units and 45 linear outputs learns a shared mean contact trajectory. Each millisecond is encoded by normalized age, a bias and ten localized time features. Training minimizes weighted squared errors on 44 log band levels and a separate broadband level, all relative to the peak millisecond. Each network has 957 parameters. Time is the only varying network input. The trainer evaluates the fitted function once per millisecond and exports quantized dB values. No neural runtime is required.

The generator interpolates those gains, controls transient strength with the separate pressure estimate and sums random-phase components in each band. The noise approximation is sparse for short grains. Additional physical modes, filtered noise and clustered events model the impacts, bursts and motion. Pitch, surface response, gain laws, movement and event scheduling remain designed controls. A static shape baseline with a time-varying level is competitive. There is no evidence yet that a neural fit beats directly interpolating the mean trajectory.

## Reproduce the fit

Use Blood 0.0.23 outside the workspace. Copy [the trainer](../tools/bands24_train.blood) to an empty directory alongside an inputs directory. Run `blood run --release bands24_train.blood -- inputs levels24.blood` with a fresh output name. The class splits and crop windows are in the trainer. Files must be 48 kHz two-channel little-endian float32. Only the first channel is analyzed.

Local files are the original 44-byte-header WAVs from the Full source edition, using `bloodsynth sound model KEY inputs/ID.wav 41`. Find keys by the trailing ID in [Evidence.csv](licenses/field/Evidence.csv). Retain the attribution and dataset caveats for [FoleySet](licenses/field/Record.md) and [FSD50K](licenses/field/Archive.md). Local IDs are 94227, 402600, 267713, 119831, 91482, 235481, 645451 and 342413.

Additional CC0 nonmusical sources were checked on Freesound. Their HQ MP3 previews were decoded to headerless ID.f32 input files using FFmpeg, limited to 45 seconds. This import step handles file format conversion only. Analysis, fitting, export and synthesis are Blood. The app needs none of these files. Source hashes below identify the exact preview versions.

| ID and uploader | SHA-256 |
| --- | --- |
| [114306 JDougherty](https://freesound.org/people/JDougherty/sounds/114306/) | 0ab771936169a3fc2d8a9a1ec56fd62b2db3ec1829eba6189565f4792ba870ac |
| [195994 ProductionNow](https://freesound.org/people/ProductionNow/sounds/195994/) | 289306b7a67c5655403b51106cc0ad5a6cf03854959fa02013d71b5f8c5ab0d3 |
| [629304 greatsoundstube](https://freesound.org/people/greatsoundstube/sounds/629304/) | fc1523eb61ec26d0f04c4e48ae11d2265f59013c5c1dfc64d1849f5fe9cfcc2e |
| [396308 cribbler](https://freesound.org/people/cribbler/sounds/396308/) | 80fa108e97ca4e9a37c249afb5dd08b2137ffd04e5283d227c367a4855c2110a |
| [319760 zmobie](https://freesound.org/people/zmobie/sounds/319760/) | 1448177fe8e82d941b5d2575953cecdeab648ad1f2ce60ab2022cea3858ab6d3 |

## What the scores measure

Each row compares the prediction with the mean log trajectory from a different recording. Lower mean absolute band error in dB is better. Events within the same recording are correlated. The two relay rows use the same pair of source recordings.

| Contact | Fit IDs | Held out | Fit / test events | Fixed shape | Network |
| --- | --- | --- | --- | --- | --- |
| Fry | 114306 | 94227 | 81 / 48 | 4.60 | 4.30 |
| Relay pull | 195994 | 629304 | 7 / 7 | 10.54 | 9.90 |
| Relay release | 195994 | 629304 | 7 / 7 | 11.14 | 10.74 |
| Hook | 402600 | 267713 | 38 / 10 | 5.84 | 5.57 |
| Coin | 119831, 91482 | 235481 | 8 / 2 | 8.16 | 8.39 |
| Gravel | 645451 | 342413 | 25 / 28 | 6.17 | 5.98 |
| Ball | 396308 | 319760 | 9 / 1 | 8.00 | 7.97 |

The ball difference is negligible and the coin result regressed. These are feature-level scores before the physical layers. They cannot establish realism or preference. The current gravel still breaks into discrete clusters and the ball has some drum character. A repeated fit gave identical generated Blood.

## Local checks

The recording-free Core passed check, release builds, 18 selected native sound tests, 39 selected native studio tests, app smoke, Director preview, cancel, apply and undo, and the dependency audit. Lint printed 42 existing advisories. Full passed check and a release CLI build. All six original automatic requests and seven explicit plans gave identical WAVs across Core and Full. The earlier six saved sheets replayed byte-for-byte in Core. Alternate wording and seed checks used Core. The full test suite, independent listener preference and live provider autonomy remain open.

## Connected Director experiment

A reviewed Project Director plan for a new robot brief used eight editable layers. The automatic baseline chose friction, taps and a vocal source. Both were rendered in the same Core build. A chat-based designer wrote and revised the plan, using actual listening and meter feedback. The existing named integrations receive text and measurements. Audio review requires a separate configured route and explicit sending. No provider account or automatic listening loop was tested.

For a fair next evaluation freeze the renderer and compare automatic Director with model-authored plans on unseen briefs, including ambiguous and multi-event requests. Keep native previews and reversible edits. Measure time to first take, total time including remote latency, event accuracy and blinded preference separately. If expert plans also miss, isolate the weak source. If an expert plan works but the connected plan fails, improve selection and revision first.
