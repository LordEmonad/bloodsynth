# Build 42 · Whole field performances

A recording can contain several actions. In one bottle recording, a short pop gives way to a pour. A typewriter file contains the carriage return. A dog labeled with panting starts with barks. The selector needs to know which of these events the listener will hear.

## Retrieval

[Archive22](../studio/archive22.blood) searches an edition-filtered bank of parent recordings during planning. The caller controls which clauses enter this search. Keyed sources, multi-event timing and dedicated performances have separate handling. Core has no parent recordings.

- Keep each identifying term, fold inflections and search whole words in both title and tags. Descriptors can strengthen a match. At least one substantive term must be literal and at least one must reach a title or a reviewed label. An unfamiliar subject and action can qualify without a predefined pair. Missing substantive words cause the selector to decline.
- Exclude contradictory actions and distracting performers. Check explicit exclusions against both the original file and any reviewed label. Require an attack in view and retain the crest and most of the active interval for unreviewed discrete events. Favor longer coverage for sustained sounds and isolated takes for a single action.
- For [90 reviewed recordings](../studio/archive22_windows.blood), use event-specific words and minimum durations. Some have a stopping point before another action. The bottle pop stops at 282 ms. The first shuffle from a longer recording stops at 1,840 ms. An additional 14 files are skipped by this selector because the audible excerpt was uncertain or contained a distractor.
- Keep the selected cue editable and pin it against later source substitution. Play at the original pitch to preserve boundaries in milliseconds. A seed can vary the choice between qualifying takes.

## Development evidence and limits

An AI developer listened to 150 distinct parent renders from the installed Build 41 Full app, rendered with `sound model` at seed 41 and converted to 24 kHz mono for review. Names and search terms were visible. These observations concern the source excerpts, not the final mixes or listener preference.

An isolated Core checkout also ran a scratch metadata probe with the 12,587 catalog rows and their existing measured profiles. It exercised the selector directly on 70 developer-written phrases at 2.2 and 3.9 seconds. Of 140 requests, 108 returned a candidate. This is a coverage diagnostic on examples used during development. Director can route the same words elsewhere. For example, a short wolf howl had no reviewed match at 2.2 seconds. The longer window admitted a dog howl also tagged as wolf. Species identity, microphone distance and room character can remain ambiguous.

The [native tests](../studio/archive22_tests.blood) use synthetic catalog rows for timing, source exclusion, contradictory labels and unknown words. Full adds a check on the actual pinned cue. The Core tests passed in native release mode and the three files passed focused check and lint. No Full binary was compiled for these isolated tests. Tag quality, incidental sounds, leading delay, sparse recordings and a lack of later start offsets remain limitations.
