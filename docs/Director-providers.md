# Connect ChatGPT, Claude or Fortytwo

The same picker appears on **⌘5** for layer edits and **⌘0** for [project directions](Director-project.md). Project requests include selected controls and numerical summaries across tools. Recent project directions are optional. **Share history** starts off. A named account receives text only. The separately configured audio endpoint can receive a six-second excerpt.

Director starts in Local mode. You can ask a model for a sound design, a revision or a critique. Bloodsynth renders and measures each take on your Mac. A model can suggest changes to editable layers. You decide whether to keep the result.

In the cue editor, a new model design can last up to 12 seconds, with up to 16 layers of six seconds each. The combined length including overlaps must fit 48 seconds. For an otherwise valid new design over budget, Director shortens long layers locally, keeping the last ending and contact times. The review explains when this happens. Existing edits and locks keep their normal protections. Project Director uses a separate set of [project operations](Director-operations.md).

For local scenes with a specified contact, duration, protected layers or a span over 12 seconds, Director can instead send the numbered draft for control edits. This keeps the original clock, including the strike 12 seconds into an 18-second cathedral storm. Additional refinement passes use local rendering and measurements.

## Use your Fortytwo credits

1. Open Bloodsynth and press **⌘5**. Click **AI models** near the lower right and choose **Fortytwo**.
2. If you already use Fortytwo through OpenCode, try **Refresh** first. Otherwise click **Connect**. Enter your [Fortytwo API key](https://docs.fortytwo.network/agents/opencode) in the OpenCode prompt in Terminal. Keep the key out of the sound brief.
3. Return to the picker and click **Refresh**. Check the model ID. Director puts **Laser Blue** first when listed. Use the arrows to choose another [Fortytwo model](https://docs.fortytwo.network/docs/models).
4. Click **Use Fortytwo**. Try “A heavy airlock closing in 4s. Hit at 1.25 seconds.” Click **Send to Fortytwo**. Usage can consume credits.
5. Audition the result, select the impact and press **L** to lock it. Try “Keep the impact and make the decay shorter and colder.” Send it, compare takes and choose **Use take** to transfer the winning sheet to Cues.

For a new sound outside the local vocabulary, start with “Design” or “Generate” and clear any locks. For revisions, name the layer or select it and describe the change.

The button at the lower right now says **Fortytwo**. Reopen it to switch models or choose **Local → Use Local**. The provider stays selected in the current window until changed. Each provider request needs a click. Return cannot send one. **Listen** and **Refine** always run locally.

## Other accounts

| Pick | What Connect does |
| --- | --- |
| ChatGPT | Starts [OpenCode’s ChatGPT sign-in](https://opencode.ai/docs/providers/#chatgpt). Finish the browser flow. Director requires an OAuth connection. A simultaneous OpenAI API key in OpenCode blocks this route. |
| Claude | Checks the Claude Code subscription session, starts Claude sign-in if needed, then connects [Claude Agent](https://opencode.ai/docs/claude-agent/). A Claude Code installation and a Claude account are required. |

After connecting, return to **AI models**, click **Refresh**, choose a model and click **Use ChatGPT** or **Use Claude**. The keyboard shortcuts in the picker are **↑ ↓** for provider, **← →** for model, **C** to connect, **R** to refresh, **Return** to select and **Escape** to close.

## What leaves your Mac

- Connect and Refresh use external account tools. They do not send your sound project. Refresh checks account metadata and model names. A listed model does not guarantee access, credit balance or service availability.
- For a named account, Send passes your written brief, measurements of the render and instructions. When working with existing layers it includes numbered controls, lock state and selection. Bloodsynth sends no WAV, project path or reference file through these routes. Anything you type in the brief is shared.
- These models reason from measurements. To let a model listen to an actual excerpt, configure the separate [Audio model](Director-model.md) option. That route can share up to six seconds of the mix, including linked recordings.
- OpenCode handles credentials. Its local session history can include the prompt and reply, even for archived runs. The provider can retain requests under its own terms. Cancel discards pending results. A submitted request can still incur a charge.
- Director checks the selected model again before sending. It rejects a mismatch, a missing connection or an invalid proposal. It never retries the request on a different provider. Existing layers can be protected with locks. Model responses cannot directly apply a take to Cues.

## On another Mac

Install [OpenCode v2](https://github.com/anomalyco/opencode/releases/tag/v2.6.7) to use named accounts. For Claude, install Claude Code as well. These are external tools. The Bloodsynth archive contains neither tool nor any account data. Bloodsynth looks for `opencode` and `claude` in the following directories, in order.

- `~/Library/Application Support/Bloodsynth/bin`
- `~/.opencode/bin`
- `~/.local/bin`
- `/opt/homebrew/bin`
- `/usr/local/bin`

If an account is already connected through another app using the same OpenCode profile, refresh before signing in again. Manage saved connections through [OpenCode’s provider commands](https://opencode.ai/docs/cli/providers/). Signing out there can affect other apps sharing that profile.

## Terminal

From the repository root with a built CLI, run only the commands you need. The last two commands submit requests. Use a fresh output folder.

```sh
target/bloodsynth director connect fortytwo
target/bloodsynth director providers
target/bloodsynth director new "A heavy airlock closing in 4s" target/Steel --provider fortytwo --model-id fortytwo/fortytwo/laser-blue
target/bloodsynth director listen target/Steel/Take.wav --provider fortytwo
```

Use `chatgpt`, `claude` or `fortytwo` with `--provider`. If you omit `--model-id`, the first listed model for the account is used. The cue commands `new`, `edit`, `refine` and `listen` support one model take per request. Even for `listen` with a WAV, a named account gets only text and measurements.

For [project edits](Director-project.md), use `director project run PROJECT OUT --brief TEXT --provider NAME`. Add `--variants` to request up to three independent proposals. Add `--history` only if you want to share up to four recent briefs, notes, outputs and loudness values. By default the command submits one request. With ChatGPT, [Local ears](Director-project.md#local-ears) uses up to two text requests to design and revise a new effect. The brief, synthetic controls and local measurements can leave this Mac. Generated audio stays local. A saved JSON plan runs locally with `--plan FILE`. Omit both `--provider` and `--model` for local cue work.

## Verification scope

The 0.1.0 test suite uses a disposable Blood executable to simulate OpenCode account discovery, model selection, successful requests and failures. The audio tests used a separate loopback server. No live account was used. Live subscription access, billing, provider latency and the quality of each model’s suggestions still need evaluation.
