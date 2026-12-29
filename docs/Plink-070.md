# Procedural ports in 0.7.0

These 303 addressable sounds run offline in Blood. The renderer creates 48 kHz stereo output. No runtime source files, sound packs, network service or AI are required. Fixed inputs reproduce the same page. Use the same full span on each page. Force and pan act in the renderer, with gain, motion, fades and room treatment left to the caller. A short cue crops the voice. A long cue can include silence after a one-shot ends.

## Plink effects

The [plinkfx synthesis engine](https://github.com/maximilianfeix/plinkfx/blob/0ddad9d12aefa6a892c9089eeb1c3d7325c3fdf3/src/core/synth.ts) is MIT licensed. Its [sound designs](https://github.com/maximilianfeix/plinkfx/blob/0ddad9d12aefa6a892c9089eeb1c3d7325c3fdf3/LICENSE-SOUNDS) are CC0. We selected 251 of 303 entries after screening out jingles, musical gestures and effects with possible identity concerns. The Blood bank holds the selected layer parameters as literal data. Lookup loads only the requested design. A seeded renderer handles layer timing, synthesis, filters and effects. Pitch transposes, scale stretches and color adjusts the filter. The default seed of 41 requests a variation. Use zero for the underlying design. The 48 kHz implementation omits above-Nyquist modal components, limits overs and softens cut edges. It makes no claim of byte equality with browser renders.

Add `plink.` before each suffix below.

| Category | Key suffixes |
| --- | --- |
| ui | click, clickSoft, clickHard, tap, hover, cancel, error, deny, notify, pop, popDown, swipe, type, tick, menuOpen, menuClose, selectSoft, plink, dragStart, drop, maximize, minimize, messageSend, trash, pageTurn, pause, unpause, inventory |
| pickup | gem, pickupSoft, pickupItem, ammo, kaChing, xpOrb, eat, equip |
| jump | jump, jumpSoft, jumpHigh, jumpDouble, jumpCartoon, hop, land, landHeavy, spring, wallJump, slide, fallWhistle |
| hit | hit, hitLight, hitHeavy, punch, slap, hurt, enemyHit, enemyDie, swordHit, block, squish, bonk, stomp, arrowHit, kick, stab, swordClash, swordDraw, whip, bodyFall |
| explosion | explosion, explosionSmall, explosionBig, explosionRetro, explosionDistant, firework, implosion, debris, shockwave, bombFuse |
| powerup | powerupRetro, shieldOn, shieldOff, speedUp, chargeUp |
| shoot | laser, laserSoft, laserHeavy, blaster, zap, pew, gunshot, shotgun, shootRetro, railgun, ray, plasma, missile, ricochet, dryFire, reload, bowTwang, machineGun, shellCasing, flamethrower, cannon, grenadeLaunch |
| footstep | stepGrass, stepStone, stepWood, stepMetal, stepSnow, stepGravel, stepWater, stepSand, stepRetro, stepHeavy, stepCarpet, stepMud |
| magic | spellCast, fireball, ice, teleport, portal, lightning, curse, dispel, magicMissile |
| alert | alarm, beep, warning, lowHealth, heartbeat, countdown, countdownGo, siren, radarPing, buzzerWrong, dingCorrect, timerDone |
| mechanic | doorOpen, doorClose, doorHeavy, lockOpen, locked, chestOpen, lever, button, ratchet, ladder, machine |
| world | engineIdle, forceField, fireLoop, whoosh, swing, dash, splash, waterDrop, bubble, wind, glassBreak, thud, toss, fireCrackle, crateBreak, potBreak, metalClang, rockCrumble, swim, ignite |
| creature | batFlap, slimeBlob, chirp, growlSmall, ghostMoan, beeBuzz, creatureHurt, creatureDie, voiceBabble, zombieGroan, roar, dogBark, owlHoot, snakeHiss, wolfHowl, catMeow |
| nature | rainLoop, windLoop, cricketLoop, thunderFar, rainDrop, birdChirp, frogCroak, leafRustle, stoneDrop, thunderCrack, oceanWave, rainBurst, diveSplash |
| card | cardFlip, cardDeal, cardPlace, cardShuffle, chipStack, diceRoll, slotSpin, slotStop |
| vehicle | engineStart, engineRev, tireScreech, carCrash, carHorn, boost, gearShift, hornTruck, carDoor, backupBeep, carPass, engineStop, tireSkid, raceLight |
| horror | jumpscare, dreadDrone, whisper, chainsRattle, staticBurst |
| farm | axeChop, treeFall, pickaxeMine, dig, plantSeed, wateringCan, fishingCast, hammerHit, sawCut, drill |
| scifi | computerBeep, scan, accessDenied, doorSlide, robotChatter, shutdown, glitch |
| puzzle | swap, lineClear, pieceLock |
| sports | whistle, bounce, ballKick, netSwish, crowdCheer, racquet |

## Collision models

[STK Shakers](https://github.com/thestk/stk/blob/6aacd357d762/src/Shakers.cpp) supplies 23 physical contact settings under the STK license. This adaptation uses deterministic offline excitation and resonator decay adjusted for 48 kHz. Roughness alters contact density. Pitch moves resonances. A guaranteed first collision avoids silent sparse takes. The water, ratchet and scraping gestures have scheduled motion. These voices use peak calibration before force and pan.

All belong to category `collision`. Add `shakers.` to maraca, cabasa, sekere, tambourine, sleighBells, bamboo, sandpaper, can, sticks, crunch, bigRocks, littleRocks, mug, mugPenny, mugNickel, mugDime, mugQuarter, mugFranc, mugPeso, guiro, wrench, waterDrops and tunedBamboo.

## Vehicle engines

[Engine Sound Synth](https://github.com/RawCommit/engine-sound-synth/tree/b246ec1795f679ecf3c24466ff1227bf12ea100a) by RawCommit, MIT. The Blood adaptation uses the Classic firing and exhaust path with per-preset firing order, cylinder offsets, combustion transients, pipe resonances and simplified muffler, turbo and charger treatment. The full waveguide network, drivetrain, gear changes, vehicle motion and road noise are outside this port. Category `engine` uses generic names.

Pitch sets the target RPM between idle and redline. Evolution at zero revs up and down over the cue, repeating at six seconds on longer cues. Evolution at one holds the target. Force controls load and level, scale changes pipe length, color changes muffling and seed varies the burn. Analytic crank phase and a half-second pipe warmup bound late seek work.

| Key | Layout | Idle RPM | Redline RPM |
| --- | --- | ---: | ---: |
| engine.inline6Turbo | I6 | 950 | 8000 |
| engine.rotaryTwin | R2 | 850 | 8000 |
| engine.boxer4Turbo | B4 | 800 | 6700 |
| engine.roadster4 | I4 | 900 | 9000 |
| engine.compact4 | I4 | 900 | 8400 |
| engine.rotaryQuad | R4 | 1500 | 9000 |
| engine.v8Flat | V8flat | 1000 | 9000 |
| engine.v12 | V12 | 850 | 8000 |
| engine.boxer6 | B6 | 900 | 9000 |
| engine.inline5Turbo | I5 | 1000 | 8000 |
| engine.vTwin | VT45 | 900 | 5500 |
| engine.twoStroke | S1T2 | 1350 | 9000 |
| engine.v8Cross | V8cross | 700 | 7400 |
| engine.v8Supercharged | V8cross | 700 | 6200 |
| engine.dieselV8 | V8cross | 650 | 3800 |
| engine.v10 | V10 | 1000 | 9000 |

## Chip effects

[8bit-sfx](https://github.com/cportka/8bit-sfx/tree/af109165560c170fcdef2d352b0d380c73496580/src/generators) by Chris Portka, MIT. These 13 game categories expose 202 indexed variants apiece. The seed wraps modulo 202. `plink7_chip_style(key,seed)` identifies the subtype before rendering. Each row gives the first seed for each style. The 2,626 choices are variations of 13 generators. They do not add 2,626 independent models.

Blood uses the upstream name CRC, xorshift generator, pulse and triangle voices, noise registers and 22.05 kHz quantization path. It removes DC, controls the peak and softens edges while resampling to 48 kHz. Pitch and scale change playback rate. Color rolls off the high end. These intentionally sound electronic.

The source game registry also lists coin, powerup, drone, jingle, aura, UI and RPG. Those were held back for musical or identity review, including the 28 preexisting game ports. Ambient, voice, zombie, fire, person, gun, smash and crowd are deferred for further implementation and verification. Music categories are excluded.

| Key | Style and example seed |
| --- | --- |
| chip.jump | jump (0) |
| chip.laser | laser (0) |
| chip.explosion | explosion (0) |
| chip.hit | hit (0) |
| chip.blip | blip (0) |
| chip.alarm | alarm (0) |
| chip.zap | needle (0) pew (2) chirp (5) pulse (7) thunk (9) plasma (10) arc (25) scatter (29) |
| chip.footstep | stone (0) gravel (2) mud (3) snow (4) grass (6) puddle (9) wood (14) |
| chip.whoosh | flyby (0) spin (1) swish (3) swing (5) dash (6) jet (13) arrow (14) gate (17) swipe (27) |
| chip.mech | keys (0) lever (1) ratchet (2) latch (3) slam (4) rattle (5) creak (6) switch (7) |
| chip.water | stream (0) blub (1) big_splash (2) drip (3) pour (5) dive (7) small_splash (25) |
| chip.dog | bark_small (0) whimper (1) bark_big (2) growl (3) pant (4) yip (5) howl (6) whine (7) |
| chip.monster | screech (0) stomp (2) chitter (4) roar (5) snarl (6) flap (8) squelch (14) |

## Isolated verification

The native Blood sound test workspace passed 29 tests in debug and release, including cross-page agreement, addressing and variation checks. A separate offline sweep rendered the first 290 keys at seeds 0, 41 and 93812, changing pitch, scale and color on the third pass. The chip sweep rendered all 2,626 choices and found finite audio and 202 distinct energy values within each key. Peak amplitude for chip renders at unit force ranged from 0.509 to 0.94. Different energy proves numerical variation, not perceptual quality.

Listening to selected dry renders revealed limitations. The glass cluster, ratchet and two sandpaper swipes read clearly as short effects. Several creature voices sound synthetic. The V-twin and cross-plane V8 have audibly different firing cadence, though both follow the same simple rev gesture. The chip jet conveys movement well. Its creaking door sounds like a high electronic squeal. These observations are agent listening notes, without a human panel or direct comparison to real recordings.
