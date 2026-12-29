# Listening critically in Director

Start with a single question. **Can I hear the latch after the door lands?** Switch between the alternatives at matched loudness. Listen first to the whole mix, then to the latch in isolation. If the latch is clear alone, try shortening a competing decay before raising the latch level. Lock the event that has to stay in sync.

Director can test a related question. How much does the mix rise at the scheduled latch compared with the preceding 45 ms? The answer can guide your next edit. A second sound at the same instant can produce the same rise. The [isolated comparison](Masking-040.md) is a better test when you know which two layers compete.

## Read the evidence

| Sound family | Listen for | What the critic measures |
| --- | --- | --- |
| Impact and destruction | A convincing hit, then material-specific fragments | Contrast near the main contact, low body, return clearance, narrow resonances and separation of later impacts. |
| Footsteps and movement | Differences in load, pace and texture | Short rises in the body of the sound, their spacing and strength, waveform copies and tones that can turn footfalls into drum hits. |
| Machinery | Whether a drive, closure and catch read as separate actions | The lead-in, the clarity of the contact and the least distinct eligible later strike. Regular spacing can suit machinery. |
| Weather | A bed that changes without unexplained holes | Active time, changes over 100 ms, range over half-second windows, narrow whistles and sustained upper-mid energy. |
| Creature | A change of pressure or vowel shape within the call | Evolving color, envelope pulses at several speeds and sustained pitch. A regular pulse can be deliberate. |

A **sync** reading uses a marker from an aligned, whole cue sheet. Without a suitable marker the critic reports the **peak**. On a layered sound the peak can belong to a different event. Excerpts require particular care. Silence carries the maximum loss and no inferred physical event.

**Loss** is a local ranking penalty from 0 to 10. Lower values mean fewer or smaller objections under the chosen priorities. Zero indicates that the implemented checks found no penalty. It cannot certify realism, beauty or a correct interpretation. Only compare scores within the same task and intent. The overall design ranking also considers the requested targets, reference and technical checks.

A realistic direction gives more weight to artificial repetition. Cinematic direction emphasizes body and contrast. Horror allows more edge and values space before a reveal. Science fiction favors evolving resonances and movement. Game direction gives extra weight to small-speaker translation and repeated-trigger clearance. Minimal direction favors room between events. These are adjustable design assumptions in the code. They cannot infer what an audience will feel.

## How the readings work

- **Focus** measures the strength, timing and contrast of the clearest 20 ms region in the first 100 ms after the marker. The lead-in spans up to 220 ms. Release clearance compares the hit with the following 130–430 ms. A displayed rise of 36 dB can indicate a near-silent lead. Comparisons saturate at ±36 dB.
- **Body** combines low-frequency power, sustain and the shape of the attack. It gives a cue to size without estimating an object's actual dimensions.
- **Sustained edge** tracks energy in a filtered 2.15–6.15 kHz region. It builds over roughly 300 ms and recovers faster. Brief clicks count less than continuous energy. This is a relative texture check. It provides no measurement of playback SPL, hearing damage or listener fatigue.
- **Occupied time** counts 5 ms blocks within 25 dB of the most energetic block. **Motion** tracks level, balance, low body and presence over adjacent 100 ms regions. Changes in panning can contribute.
- **Body rises** compare 25 ms of signal in a broad 85–1,350 Hz band and in the full mix with nearby audio. Stronger rises contribute more to the reported mean contrast. Other sources can trigger the detector. The number of rises is never an exact count of footsteps.
- **Repetition** combines envelope timing with correlation between short stereo details around neighboring attacks. The gait check uses four or more clear pulses. The vocal check looks for rising-envelope cycles 7–67 ms apart in active 240 ms regions.
- **Weather range** compares the loudest and quietest half-second regions across the active span. A planned fade or pause can be responsible for a large range.

## What we heard in development

On the saved Crossing comparison from build 19, the body-rise estimate increased from **3.84 to 5.18 dB**. The steps were easier to follow by ear. The thinner rain also exposed more hiss, and the sustained-edge reading rose from **52% to 66%**. Breakwater showed much less improvement in the same mix-only check, from 2.86 to 3.05 dB. The paired taps remained hard to distinguish. The earlier [unmask figures](Masking-040.md) compare isolated layers and use a different scale.

On the earlier [footstep pair](Sound-030.md), the second version had a narrow mode near 164 Hz and a higher repetition reading. In listening it resembled paired pitched taps. The first version also sounded percussive. A better score on this pair does not establish that either is convincing.

The checks run offline on finite stereo at 48 kHz. A private release profile on this Mac used a synthetic 370 Hz signal and an existing [listening print](Listening-040.md). Median additional analysis for four seconds was 0.87 ms for impact, 1.52 ms for steps and 1.08 ms for creature. The 125-second steps test took 47.35 ms median. Five timed runs followed one warmup. These times exclude rendering, reading files, computing the original print and displaying the review. No human preference votes were used.
