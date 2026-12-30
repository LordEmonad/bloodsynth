# Director with an audio model

Director works offline by default. Its local engine renders, measures and compares candidate sounds in Blood. You can also ask an audio model to listen to a draft, write a listening note and propose editable changes. Bloodsynth renders those changes and measures the result locally. Run another listening turn on the revised print for a second opinion.

For [ChatGPT, Claude or Fortytwo](Director-providers.md), use **AI models** in Director or `--provider` on the command line. Those connections share measurements and text only.

## Enable an audio provider

Select a provider you trust with the recording and brief. Each model turn can incur a charge. No weights or provider credentials ship with the app.

For OpenAI, have your secret manager inject `BLOODSYNTH_DIRECTOR_KEY` into the launch environment. Leave `BLOODSYNTH_DIRECTOR_ENDPOINT` unset. The built-in URL is `https://api.openai.com/v1/chat/completions`. Choose an audio-input model such as [gpt-audio-1.5](https://developers.openai.com/api/docs/models/gpt-audio-1.5).

```sh
export BLOODSYNTH_DIRECTOR_MODEL=gpt-audio-1.5
target/bloodsynth director new "heavy mechanical airlock" target/Airlock --model
target/bloodsynth director listen target/Airlock/Take.wav --model
target/bloodsynth director edit target/Airlock/Cues.json "darker" target/Darker --model
target/bloodsynth director refine target/Darker/Cues.json target/Refined --model
```

Use a fresh output folder for each take. Include `--lock ID` when editing or refining to protect an existing layer by its cue ID. A cue editor request supports a single take. Additional optimization passes run locally. The take folder includes the editable `Cues.json`, first print `Original.wav`, final `Take.wav` and `Review.json` with listening notes. The listen command only reports. To pass the same environment to the studio, launch `target/Bloodsynth.app/Contents/MacOS/Bloodsynth` directly from that shell.

For another compatible HTTPS provider, set the full `BLOODSYNTH_DIRECTOR_ENDPOINT` ending in `/chat/completions`, provide its own `BLOODSYNTH_DIRECTOR_ENDPOINT_KEY` and choose its model ID. The built-in service key stays separate. URLs with embedded credentials, fragments, queries or relative path components are rejected.

A local audio server can instead use an explicit port on IPv4 loopback. Start your own server first and replace the example model ID with one it serves. Plain HTTP requires this address and no provider key.

```sh
export BLOODSYNTH_DIRECTOR_ENDPOINT=http://127.0.0.1:8123/v1/chat/completions
export BLOODSYNTH_DIRECTOR_MODEL=local-audio
unset BLOODSYNTH_DIRECTOR_ENDPOINT_KEY
target/bloodsynth director listen target/Airlock/Take.wav --model
```

Omit both `--model` and `--provider` for local CLI operation. Unset `BLOODSYNTH_DIRECTOR_MODEL` and restart to disable the audio API. This leaves OpenCode accounts available.

## Project AI and the cue editor

The same configured endpoint supports two request formats. Choose the editor for the work you want to review.

| | Project AI · ⌘0 | Cue editor · ⌘5 |
| --- | --- | --- |
| CLI | `director project run PROJECT OUT --brief TEXT --provider audio` | `director new`, `edit`, `refine` or `listen` with `--model` |
| Input | Selected project signal, controls, locks and measurements. Sharing up to four recent directions is optional. | Draft mix or input WAV, measurements and relevant cue controls |
| Reply | Ticket, note, output signal and ordered [project steps](Director-operations.md). Variations can add two alternatives. | One take or critique using the cue contract below |
| Completion ceiling and timeout | 6,000 tokens and 60 seconds | 2,400 tokens and 35 seconds |

[Project Director](Director-project.md) keeps the audio focus under your control. A pending proposal may route a recording into a new signal. The app asks for confirmation before sending audio from that proposal. The project plan uses zero-based cue indexes. Cue editor replies use one-based layer numbers.

## Generated audio only

Project Director also supports [New effect](Director-project.md#audition-a-new-effect) with `--provider audio --audition`. The endpoint must accept text-only design requests and stereo PCM16 WAV input for listening, and return text in a single complete chat completion. Each call has a separate ticket, a 60 second network timeout and a 6,000 token completion ceiling. Calls are sequential. The service can charge for each one.

The design request includes the brief and public synthesis instructions. A second request can include the generated draft, controls, flags and measurements. A third can include the brief and one anonymous comparison of the generated takes. Each audio attachment is at most six seconds. The current focus is only measured locally. History, source audio, file links, recordings, library and profile targets do not enter these requests. Keep private details out of the brief. Provider storage rules still apply.

A loopback fixture exercises these requests with synthetic test data. It cannot establish how well an actual provider listens or how quickly it responds.

## What leaves the app for ordinary edits

- The brief as written, up to 3,000 bytes. Leave names, secrets and paths out of your brief.
- A stereo 48 kHz PCM16 WAV excerpt encoded as base64. Short prints are sent in full. Longer prints use six seconds starting two seconds before the largest sample peak, shifted to fit. Peaks above unity are attenuated for the excerpt and the scale factor travels with it.
- Measurements of the full render and the excerpt position. The model may miss events outside the excerpt.
- In the cue editor, an existing sheet supplies up to 64 numbered layers with sound type, timing, numeric controls and lock state. Cue IDs and recording filenames are excluded. Free creation uses a seed render with no layer list. A timed, protected or long local scene can instead supply its numbered draft for refinement. Plain WAV criticism sends an empty list.

The audio may contain recognizable voices, linked recordings or other private material. Only send material you can share. The client requests `store: false`. Review your provider's own retention terms. The model's note may appear in the local review file.

## Cue editor provider contract

The following reply example and limits apply to the cue editor. The client makes one POST per model turn using [audio input in Chat Completions](https://developers.openai.com/api/docs/guides/audio-chat-completions). It requests text output with a 2,400 token ceiling through the [Chat Completions endpoint](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create). A Foundation delegate refuses redirects, disables cookie handling and response caching, and stops at 35 seconds or 64 KiB of response data. HTTP failure, truncation, malformed proposals or a mismatched ticket abort the turn.

Return one assistant choice with `finish_reason` set to `stop`. Its `message.content` must be a string containing one JSON object without Markdown. Echo the integer ticket from the request. The example below shows the decoded content for editing.

```json
{
  "ticket": 123456,
  "analysis": "The first metal hit masks the latch. Pull it down 3 dB.",
  "edits": [{"layer": 1, "gain_db": -15}]
}
```

- **Listen** returns only `ticket` and `analysis`. Keep the listening note short, at most 1,200 bytes. No edit is applied.
- **Edit or refine** accepts up to eight distinct unlocked one-based layers. An empty edit list is allowed. Absolute controls are `pitch`, `color` and `force` in 0–1, `pan` in −1–1, and `gain_db` in −96–0 with a maximum 6 dB boost. Every change must be valid for the entire batch to apply. Edits preserve source links, timing and identity.
- **Create** replaces `edits` with `frames` (12,000–576,000) and `layers` (1–16). Each layer requires an exact synthesizer `sound` from the supplied list, `offset` within the sheet and `length` of 128–288,000 frames. Optional controls use the ranges above with gain limited to −60–0 dB. Total layer length is capped at 2,304,000 frames. The Riser ends at its offset. Only the 66 synthetic sources are allowed.
- Both creation and editing support optional `distance_m` from 1 to 200, plus `room` and `obstruction` from 0 to 1. An existing linked hybrid also accepts `blend` from 0 to 1.

The model cannot supply file links, call tools or run code. Listening notes are suggestions. Audition the resulting take and compare it with the original before accepting a change.

## Verify locally

```sh
blood test --engine native --release -k 'Director model'
```

These tests start an ephemeral loopback peer in Blood. They verify the WAV bytes, control privacy, response limits, redirect handling, lock enforcement, a measured 6 dB difference after a scripted gain change and a second listening turn on the revised audio. They require no key and exercise no external provider. Provider availability and the musical or perceptual quality of its judgments need separate listening trials.
