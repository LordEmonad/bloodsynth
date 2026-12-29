# Native Foley in 0.7.0

The `foley.` bank makes sound from seeded events, filters and resonances in Blood. It contains **209 callable recipes** across 37 sfxwright, 168 FoleyKit and four SFX Forge adaptations. Each rendering at 48 kHz stereo uses the cue and its seed. There is no source recording, account, service, Python package or downloaded model in the rendering path.

For a practical comparison, try `foley.door_knock`, `foley.door_knock_metal` and `foley.door_knocker` with the same seed and enough time for all three knocks. Listen for the contact against the surface, the material ringing and the sound of the space around it. Then compare `foley.rain_on_tent`, `foley.rain_on_tin_roof` and `foley.rain_on_car` over eight seconds. Each roof responds differently to small droplets. A seed changes the drops and timing while retaining the selected surface.

Use a couple of seconds for close contacts, a longer cue for footfalls, and several seconds for a room or an outdoor bed. Many actions keep their natural duration, so a longer cue may include silence. Short cues can cut off a sequence. The bank honors force and pan across recipes. Other controls apply where relevant. Pitch and size tune the resonant body, wetness damps it, colour changes high-frequency energy and evolution changes movement or density. A close prop includes short local reflections. Scene placement, room treatment and gain remain available in the host.

## Source map

The full MIT notices are kept locally for [sfxwright](licenses/library/sfxwright-LICENSE.md), [FoleyKit](licenses/library/foleykit-LICENSE.md) and [SFX Forge](licenses/library/sfxforge-LICENSE.md).

The exact key for each entry below is `foley.` followed by its listed name. Each name refers to the corresponding upstream function or registered variant. Counts exclude seeds, parameter changes and shared helpers. The order in [the registry](../sound/foley7.blood) is stable. These native adaptations use a different sample clock, random stream, filter implementation, mix and cue interface. They cannot recreate the original authors’ output sample for sample.

### [sfxwright](https://github.com/m4bwav/sfxwright/blob/204831be338d/skills/sfxwright/scripts/sfx_synth.py)

MIT, copyright 2026 Mark Rogers. The 37 names below correspond to the generator functions in `sfx_synth.py`. Bloodsynth uses selected actions and control ranges from each. For instance, `drum` is a single kick, `retro` a pickup chirp and `droid` a burst of synthetic chatter. No melodic sequences or music assets are included.

- [One-shots and contact sequences](../sound/foley7_events.blood) — shaker modal footstep click switch beep creak pluck explosion gunshot impact shatter chop drum
- [Beds and motors](../sound/foley7_field.blood) and [moving sounds](../sound/foley7_movement.blood) — wind fire whoosh bubbles rain motor engine jet cricket granular ir sea swing rolling scrape squeal riser downlifter subdrop cloth roomtone droid retro

### [FoleyKit](https://github.com/rudqlsdla/foleykit/tree/93951bea420d/src/foleykit/packs)

MIT, copyright 2026 foleykit contributors. All file names below are relative to `src/foleykit/packs` at revision `93951bea420d`. The props use the shared material designs from `props_kit.py`, implemented in [contacts](../sound/foley7_contacts.blood). The nature recipes draw on `nature_kit.py`. Blood generates short kernels in memory and scatters them with independent event clocks. This keeps the sound of many small interactions without shipping a sample library.

- [props_house.py, 28](../sound/foley7_house.blood) — light_switch push_button padlock_lock padlock_open safe_door door_banging barrel_bolt toilet_lid door_knock door_knock_metal door_knocker door_latch door_slam door_pound screen_door drawer_shut drawer_stop magnetic_catch fridge_close oven_door letterbox_flap window_slam footstep_tile footstep_wood footstep_concrete footstep_metal footstep_stairs_down footstep_echo
- [props_impacts.py, 34](../sound/foley7_props.blood) — wood_knock large_wood_knock wood_set_down large_wood_drop wood_bounce wood_wobble wood_stack small_metal_tap metal_tap large_metal_tap metal_set_down small_metal_drop metal_bounce metal_wobble metal_stack glass_tap glass_set_down small_glass_bounce ceramic_tap ceramic_set_down small_ceramic_drop large_ceramic_drop plastic_knock plastic_set_down plastic_drop small_plastic_bounce plastic_wobble stone_knock small_stone_drop large_stone_drop stone_bounce cardboard_tap cardboard_set_down cardboard_drop
- [props_desk.py, 31](../sound/foley7_desk.blood) — pen_click stapler desk_bell coin_spin keys_jingle billiard_balls keyboard_typing mouse_click book_close hole_punch scissors_snip rubber_stamp clipboard_clip desk_clock kitchen_timer alarm_clock_bell hand_bell metronome coin_drop coins_pile keys_drop marbles bottles_clink glasses_toast cutlery_clatter pot_lid teaspoon_tap ice_glass pencil_tap cork_pop lighter_lid
- [nature_animals.py, 8](../sound/foley7_animals.blood) — cat_purr dolphin_clicks rattlesnake_rattle horse_walk horse_gallop cuckoo_call dove_coo katydid_chorus
- [nature_rain.py, 13](../sound/foley7_weather.blood) — drizzle rain_on_window rain_on_tin_roof rain_on_tent rain_on_umbrella downpour rain_on_leaves rain_on_puddles rain_on_car gutter_drip hail rain_indoors hail_burst
- [nature_wind.py, 9](../sound/foley7_air.blood) — breeze_grass wind_in_pines wind_in_leaves howling_wind blizzard sandstorm gale wind_whistle wind_gust
- [nature_fire.py, 8](../sound/foley7_air.blood) — fireplace bonfire torch embers wildfire fire_ignite fire_douse log_collapse
- [nature_water.py, 21](../sound/foley7_water.blood) — river rapids waterfall trickle fountain dripping_tap bubbling_mud lake_lapping calm_sea rocky_shore stormy_sea boat_lapping underwater splash big_splash pebble_plop puddle_splash wave_crash water_drop bubbles_rising paddle_stroke
- [mecha_engines.py, 16](../sound/foley7_vehicles.blood) — car_idle motorbike_idle lawn_mower car_interior propeller_drone helicopter boat_motor airplane_cabin quadcopter tracked_vehicle car_start car_pass motorbike_rev jet_flyby engine_shutdown air_brake

The 16 vehicle actions include the two idle variants registered in that source. Their pulse widths, cycle rates, jitter and exhaust filters vary. The bank also draws on `mecha_kit.py` for engine pulses, harmonic buzz, gears and [moving sources](../sound/foley7_travel.blood). During a pass, the oscillator follows sound travel time, while the noise component runs at the listener’s clock. The aircraft uses a moving ground reflection. This approximates Doppler shift for tones and leaves broadband noise unshifted.

### [SFX Forge](https://github.com/JesseRWeigel/sfxforge/tree/978dcf04c9455e70316feb31ec6f5a8038a04f26/sfxforge)

MIT, copyright 2026 SFX Forge contributors. [The Blood implementation](../sound/foley7_forge.blood) adapts all four entries in `presets.py` and the signal generators from `engine.py` at revision `978dcf04c9455e70316feb31ec6f5a8038a04f26`. The four names below add `forge_` to distinguish the upstream keys.

| Key | Source | Natural duration | Synthesis |
| --- | --- | --- | --- |
| `foley.forge_impact` | `_impact` | 620 ms | Four damped modes excited by a shared 12 ms impulse, filtered noise and debris grains |
| `foley.forge_pickup` | `_pickup` | 480 ms | Exponential sweep, shimmer, scattered grains and a struck resonance |
| `foley.forge_ui_click` | `_ui_click` | 110 ms | Oscillator and filtered snap with separate decays |
| `foley.forge_footstep` | `_footstep` | 340 ms | Surface noise, 16 ms contact impulse, body resonance and grains |

Each voice keeps its preset duration, 8 ms edge fades and peak-based soft saturation. Colour, size, wetness and roughness influence the preset’s brightness, resonance and variation. Force, pitch and pan use Bloodsynth controls. The footstep maps surface IDs 1 and 15 to wood, 4 and 13 to metal, 2, 3, 6, 7, 10 and 14 to stone, 5, 8 and 11 to grass, and others including Auto to dirt. These are approximations for surfaces with no direct equivalent. All five surface profiles belong to one recipe.

## Verification and limits

[Native tests](../sound/foley7_tests.blood) check unique keys, reject malformed names, render every voice, verify finite nonzero stereo output and compare an independently requested page bit for bit against a full render. A separate seek test crosses the eight-second boundary in cloth. Continuous textures run in deterministic eight-second segments with an 80 ms overlap. A late page may first simulate part of that segment. This is an offline renderer. Seamless looping of arbitrary cuts is unverified.

An isolated native release run passed 23 sound tests and produced a two-second WAV for every key with seed 11. A pairwise sample comparison found 213 distinct two-second buffers across the 209 keys plus four other Forge footstep surfaces. This checks for exact duplicates only.

A separate disposable Blood probe ran two additional renders per key with opposite extremes of pitch, size, colour, wetness and pan, maximum force and evolution, and seeds `u64.MAX` and `u64.MAX - 1`. All 418 renders were finite. Each independently generated 7,521-frame page matched its full render bit for bit. The longer case crossed the eight-second transition.

Listening checks sampled doors, footsteps, cloth, glass, typing, metal, horses, engines, pass-bys, rain, wind, water, fire and all four SFX Forge effects. Hard materials can sound too pitched. Typing and hoofbeats can have conspicuously regular transients, some rain beds lean toward steady hiss and small water events can sound like electronic chirps. Recorded references and blinded listening tests are still needed to rate realism.
