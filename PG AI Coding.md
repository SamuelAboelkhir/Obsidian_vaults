---
tags: 
- Other
MOC: Programming
Course: "https://www.boot.dev/courses/learn-ai-coding"
---

[[_0000 Home|Home]] | [[_0006 Programming MOC|Back to Programming MOC]] | [[PG Other index|Back to index]]
# Chat, Autocomplete, and Agents
Not every AI coding tool does the same job. "Agents" became a wild buzzword over the last year, and non-technical people use the term incorrectly _all the time_. I think of AI-use in three buckets:

- **Chat** explains ideas and answers questions. Whether it happens in a browser, in your editor, or on Boot.dev with Boots, it's still just a conversation with an [LLM](https://en.wikipedia.org/wiki/Large_language_model).
- **Autocomplete** suggests the rest of the line or code block when you're writing code. This one is _very_ editor-specific. It's about ergonomics and UX more than anything. Functionally, it's when you start typing a function name and your editor suggests the rest, allowing you to press `tab` to accept.
- **Agents** are where the **biggest boost in productivity has been**. You interact with them conversationally inside a [harness](https://en.wikipedia.org/wiki/Agent_harness), but on each turn of the conversation they can run commands on your machine, read and write files, run tests, and use tools to gather information. _Agents handle an entire coding workflow._

> [!QUOTE] Frankly, with how powerful agents have become, my chat-only and autocomplete usage has gone down dramatically. Agents are >90% of my AI coding workflow.

# Installing OpenCode

[OpenCode](https://opencode.ai/) is an open-source AI coding agent. It can read your repository, edit files, run commands, and use your local dev tooling to validate its own work.

If that sounds similar to [Claude Code](https://claude.com/product/claude-code), [Cursor](https://cursor.com/), or [Codex](https://openai.com/codex/), that's because it is. They all do the same thing: let an LLM work _inside_ a real software project instead of just chatting about one.

I've used Claude Code, Cursor, and Zed's in-editor agents. They're all in the same category, but I think the OpenCode team's _taste_, especially around UX, is the best.

OpenCode is:

- **Terminal-first:** Everyone on the team can use it no matter which editor they prefer.
- **Open-source:** It has a big community contributing to it, and you can see for yourself how it works under the hood.
- **Provider-agnostic:** It isn't tied to one AI provider (like Anthropic or OpenAI), so you can choose your favorite.
- **Optimized for UX:** The team isn't trying to sell models, so all their energy goes into improving the agent itself.

## Sloperator

In this course, we'll be working on "Sloperator," an _interpreter_ for the **SlopLang** programming language. You'll use OpenCode to help you build Sloperator and learn about effective agentic AI usage. Sloperator is written in Python, but _runs_ `.slop` files, which are text files containing SlopLang code.

# OpenCode Console

[OpenCode Console](https://opencode.ai/console/) is a suite of hosted services offered by the same team that develops the OpenCode agent. The console gives you access to a large catalog of AI coding models, some of which are **free**, which means you can complete this course _without paying anything_.

You don't _have_ to authenticate to Console to use its free models – but we recommend it, as there are certain features that do require auth.

Of course, **the OpenCode agent can also connect directly to other providers**. In this course, if you don't already have a preferred provider, we recommend using OpenCode Console with a free model. If you already have a ChatGPT, Google Gemini, or other provider account, we recommend _just using that_.

## The Connect Command

Using the [`/connect`](https://opencode.ai/v2/docs/providers) command inside an OpenCode session connects to a provider like OpenCode Console or ChatGPT:

```text
/connect
```

## The Models Command

The [`/models`](https://opencode.ai/v2/docs/models) command opens the model selector, so you can search for a model and switch to it.

## DeepSeek V4.1 Flash

If you don't already have a preferred provider – for example, a Claude account with an API key, or a ChatGPT account with a paid subscription – we recommend [DeepSeek V4.1 Flash Free](https://opencode.ai/v2/docs/console/models#free-models), provided through OpenCode Console.

> [!WARNING] The `DeepSeek V4.1 Flash Free` endpoint is available for a limited time. OpenCode states that the provider retains no request data and doesn't use it for model training. Still, **don't send private information or credentials** through this.

# The Unix Philosophy

Coding agents work best in projects aligned with the [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy): small tools that do one thing well, accept text input, and produce text output.

Fifty years later, text-in, text-out is still the cutting-edge interface for software engineering.

> [!QUOTE] Sci-fi led us to believe AI would be binary-in, binary-out. After all, `1`s and `0`s are "the native language of computers". Maybe... but they're not the native language of [large language models (LLMs)](https://en.wikipedia.org/wiki/Large_language_model) that are trained on cringe Reddit posts and bad GitHub code. LLMs "think" (kinda) the same way humans do.

**Agent-friendly projects have:**

- Robust test suites
- Strictly enforced styles, formatting, and (ideally) static typing
- Well-organized file structures
- Clear and consistent naming conventions
- Well-written code and a sane architecture

## Vibe-Coding Makes Agent-Hostile Projects

Ironically, the fastest way to make a project "agent-hostile" is to give a non-technical vibe-coder `push` access for a few hours. Slop begets slop. The better the project architecture is, the easier it is for an agent to work well. Once slop gets into the repo, agents will happily _proliferate_ those bad patterns until the codebase becomes nearly unmaintainable.

# OpenCode Config

[`opencode.jsonc`](https://opencode.ai/v2/docs/config) is OpenCode's main runtime config file. It controls things like:

- Providers and models
- Permissions
- Agents
- MCP servers
- Context management

For example, this config selects the `opencode/deepseek-v4.1-flash-free` model and forces the agent to ask for permission before ever running `git push`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "opencode/deepseek-v4.1-flash-free",
  "permissions": [
    {
      "action": "shell",
      "resource": "git push *",
      "effect": "ask",
    },
  ],
}
```

> [!TIP] The `$schema` field gives compatible editors validation and autocomplete features.

And if you didn't know, [`JSONC`](https://jsonc.org/) is "**JSON** with **C**omments" (and trailing commas). Alternatively, you can use `opencode.json` if ~~convenience~~ change is scary.

## Global vs. Project Config

OpenCode merges configuration from _multiple_ locations. Your _personal, global_ config is stored in your home directory:

```text
~/.config/opencode/opencode.jsonc
```

Then you can optionally also have a project-level `opencode.jsonc` in a repo's root for shared project-specific settings. Project values override matching global values, while unrelated settings from both files remain active.

## Should You Gitignore the Config?

> [!QUOTE] Project-level configuration is _designed_ to be checked in. We made it so that you can avoid putting credentials in there. It's for things that you want to apply for your whole _team_. Any _personal_ settings should go in your **global** config.

## Substitution

Use `{env:VARIABLE}` or `{file:path}` to substitute credentials without committing them. For example:

```json
{
  "providers": {
    "anthropic": {
      "settings": {
        "apiKey": "{env:ANTHROPIC_API_KEY}",
      },
    },
    "openai": {
      "settings": {
        "apiKey": "{file:~/.secrets/openai-key}",
      },
    },
  },
}
```

> [!TIP] Config changes _should_ apply without restarting OpenCode. OpenCode watches its config files and hot reloads them after a file save. This includes agents, commands, skills, MCP servers, and plugins. However, if you need to be sure, use [`/reload`](https://opencode.ai/v2/docs/cli/commands#reload) to reload the configuration without restarting OpenCode.

# CLI Config

The `opencode.jsonc` file configures the OpenCode agent, but CLI- and TUI-specific preferences are stored in `cli.json`:

```text
~/.config/opencode/cli.json
```

It controls things like:

- Theme choices
- Keybindings
- Diff display
- Scroll behavior

A basic `cli.json` might look like this:

```json
{
  "theme": {
    "name": "tokyonight",
    "mode": "system"
  },
  "scroll": {
    "speed": 2,
    "acceleration": true
  },
  "diffs": {
    "view": "auto",
    "wrap": "word"
  }
}
```

You often won't interact with this file directly, but OpenCode automatically modifies it when you use commands like [`/settings`](https://opencode.ai/v2/docs/cli/config).

> [!INFO] Don't worry about committing this file. `cli.json` lives in your global config directory, outside any specific project.

# OpenCode Run

The `opencode` command opens the full-screen TUI, which is how _I_ use OpenCode `90%` of the time. However, sometimes you don't want to chat, you just need a single response. For example, scripts and one-off prompts don't need the interactive UI.

[`opencode run`](https://opencode.ai/v2/docs/cli#automation) sends a prompt to the agent and returns its response directly:

```sh
opencode run "Explain how our auth middleware works"
```

In this mode, the agent can still read files, run tools, and use the project's configuration, but it won't open the TUI.

> [!WARNING] Any permission requests that need an interactive approval will be rejected in this mode.

## Standard Output

Assistant messages go to [`stdout`](https://en.wikipedia.org/wiki/Standard_streams#Standard_output_\(stdout\)), while progress and tool activity go to [`stderr`](https://en.wikipedia.org/wiki/Standard_streams#Standard_error_\(stderr\)), making shell redirection useful:

```sh
opencode run "Summarize this project" > project-summary.md
```

You can also use `--format json` if another program needs structured events instead of plain text.

> [!QUOTE] Sometimes I like to have one model do an "adversarial review" of another model's work _before_ I look at it. I just instruct my agent to use `opencode run --model <model>` to run a different model when it's done for a second opinion.

# GUI Clients

OpenCode isn't _just_ a TUI. The agent itself is a server running in the background on your machine, and the TUI is just a client that connects to it. And OpenCode ships _three types of clients_:

- The TUI, which is the `opencode` command you already know.
- The Web UI, which runs in your browser.
- The Desktop App, which is a native app for macOS, Windows, and Linux.

## The Web UI

To use OpenCode in the browser, just generate a pairing link with the `pair` command:

```sh
opencode pair
```

This starts the [shared background service](https://opencode.ai/v2/docs/troubleshooting#check-the-background-service) if it wasn't already running, and gives you a link to open:

![[Pasted image 20261126110022.png]]

> [!INFO] You can stop the background server with `opencode service stop`, but I recommend just leaving it on even when you're not actively using OpenCode – it's lightweight and means your next session will start instantly.

## The Desktop App

[OpenCode Desktop](https://opencode.ai/v2/docs/#desktop) is a native app for Linux, macOS, and Windows. We won't be using it in this course, but it's good to know it exists.

It renders the _same_ interface as the web UI, and it connects to the _same_ background service. It allows for the things a browser tab isn't allowed to do:

- Native file and folder pickers
- Pasting screenshots straight from the clipboard
- Dragging in a file so the agent gets its real path
- "Reveal in Finder" (or the equivalent on Windows or Linux) and one-click open in VS Code, Cursor, Zed, or Ghostty
- Auto-updates, instead of re-running the install script

## Picking a Client

|Client|Good at|Tradeoff|
|---|---|---|
|**TUI** (`opencode`)|Scripting, [automation](https://opencode.ai/v2/docs/cli), SSH, speed|Weakest for large diffs or anything overly visual|
|**Web UI** (`opencode pair`)|Reachable from your phone, comfortable review UI|The browser can't touch your filesystem natively|
|**Desktop**|Native file handling and editor handoff, auto-updates|Doesn't run on a phone or in a terminal|

> [!QUOTE] I use all 3: TUI for code-heavy work. Web for mobile. Desktop (very occasionally) for tasks that require native file handling or lots of images.

# Mobile Usage

One of the best parts of AI coding is that it makes remote coding _way_ more accessible, even on your phone.

> [!QUOTE] Before agents, if I wasn't at my _personal_ computer, I just didn't code – it was too painful. Now, if my agent finishes a task while I'm AFK, I check the output on my phone and send the next prompt _immediately_. I'm not as productive as I am at my computer, but it's nice to _be able_ to keep up momentum.

> [!QUOTE] Some of us find this vaguely dystopian, but we may as well embrace the future.

The architecture for mobile use is simple:

1. Your agent runs on your local computer
2. The GUI (chat interface) runs on your phone
3. They connect through an (optionally self-hosted) [OpenTunnel](https://opentunnel.xyz/) connection

Connections through OpenTunnel are end-to-end encrypted. If you _really_ want control of the connection, you can even self-host OpenTunnel on your own server, though that takes more setup, of course.

# Remote Server

You can _also_ use a remote computer to run your OpenCode sessions. It doesn't _need_ to be your local machine, it can be a cloud VM, a Raspberry Pi, or any other computer you have access to!

To set up OpenCode on another server, [ssh into it](https://en.wikipedia.org/wiki/Secure_Shell) and run the following command to start the OpenCode server:

```text
OPENCODE_PASSWORD="<password>" opencode serve --hostname 0.0.0.0 --port 4096
```

OpenCode prints its listening address, and you can stop the server anytime with Ctrl+C.

## Connect to the Remote Server

Then, to connect to the remote server from your local machine, run:

```text
OPENCODE_PASSWORD="<password>" opencode --server http://<hostname>:4096
```

_Replacing the `<password>` and the `<hostname>` with your own, of course._

Then, file access and shell commands run on the host machine with the server user's permissions. Be sure to use an encrypted connection like Tailscale or an SSH tunnel; a password alone still does _not_ encrypt regular HTTP traffic.

> [!TIP] You may have heard of [OpenClaw](https://openclaw.ai/), a harness that integrates with messaging apps like Slack and Discord, and which can _use_ OpenCode under the hood via the [Agent Client Protocol (ACP)](https://agentclientprotocol.com/get-started/introduction). While it's out of scope for this course, I just want to point out how we're using it internally. Here at Boot.dev, we have a read-only OpenClaw agent running 24/7 on a private cloud VM.
> 
   This allows me to `@BootsAgent` in Discord and ask, "How many users signed up yesterday?" or "What's the failure rate for lesson 5.4 of the Python course?" and get a quick answer in a shared team channel!

# Providers and Models

OpenCode is an _agent_. The "brain" behind it (scare-quotes intended) comes from the **provider** and the **model** you connect it to. If you don't understand the distinction, discussions about AI-tools can get dumb _fast_.

You'll hear people say stuff like, "Claude is sooo much better than Gemini," and then, when asked which model, they'll say, "I don't know, I just use the Claude app."

Claude Fable 5.1 (slow, expensive, powerful) and GPT-6 Luna (cheap, fast, less powerful) are _very different_ and _have different purposes_. It's _very_ important to know the strengths and weaknesses of the models you're using.

## Provider vs. Model

- A **provider** is the service OpenCode _uses a model through_, like [OpenAI](https://platform.openai.com/), [Anthropic](https://www.anthropic.com/), [Google](https://ai.google.dev/), or [OpenCode Go](https://opencode.ai/go).
- A **model** is the specific LLM you use through that provider, like `gpt-5`, `claude-sonnet-4-5`, `gemini-3.1-pro`, or `deepseek-v4.1-flash-free`.

In [OpenCode's config](https://opencode.ai/v2/docs/models), the full model ID uses the format `provider_id/model_id`:

- `opencode/deepseek-v4.1-flash-free`
- `openai/gpt-5`
- `anthropic/claude-sonnet-4-5`

So when you choose a model in OpenCode, you're really choosing a **provider/model pair**.

> [!INFO] The same model can be available through several different providers. The company that trained it isn't necessarily the provider you access it through. For example, `anthropic/claude-sonnet-4-5` and `opencode/claude-sonnet-4-5` are both valid provider/model pairs.

## Why It Matters

Model determines raw capability. Provider determines the experience _around_ that capability, things like authentication, pricing, rate limits, latency, uptime, and privacy promises.

# Model Costs

Although you might be using `DeepSeek V4.1 Flash Free` in this course (or another model of your choice), it's _not_ my daily driver for most coding work.

Every couple of weeks, it feels like a new [SOTA (state-of-the-art)](https://en.wikipedia.org/wiki/State_of_the_art) model drops. At the time of writing, some representative top-end models are:

|Developer|Model|Input Cost (1M Tokens)|Output Cost (1M Tokens)|
|---|---|---|---|
|OpenAI|`gpt-6-astra`|$10.00|$50.00|
|OpenAI|`gpt-6.1-sol`|$2.00|$10.00|
|Anthropic|`claude-fable-5-2`|$8.00|$40.00|
|Anthropic|`claude-opus-5-5`|$4.00|$20.00|
|Google|`gemini-4-argon`|$2.00|$10.00|

Prices are in USD per 1 million tokens at standard API rates with uncached input and the base context tier, verified November 9, 2026 against [OpenAI](https://developers.openai.com/api/docs/pricing), [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), and [Google](https://ai.google.dev/gemini-api/docs/pricing); other providers may charge different rates for the same model.

SOTA models, in addition to being powerful, tend to be _expensive_ and _slow(ish)_.

> [!QUOTE] Input tokens are generally _much_ less expensive than output tokens, and are cached aggressively, further reducing costs. That said, the _volume_ of input tokens when coding tends to be massive, so they can still dominate the overall bill compared to output tokens.

## Cheaper Models

Move down the price curve a bit and you usually also move up the _speed_ curve. A few cheaper models worth knowing about:

|Developer|Model ID|Input Cost (1M Tokens)|Output Cost (1M Tokens)|
|---|---|---|---|
|OpenAI|`gpt-6-luna`|$0.10|$0.50|
|Anthropic|`claude-haiku-5-5`|$0.10|$0.50|
|Google|`gemini-3.8-flash`|$0.75|$3.75|
|MiniMax|`MiniMax-M3`|$0.30|$1.20|

[Claude Haiku 5.5's base pricing](https://platform.claude.com/docs/en/about-claude/pricing#long-context-pricing) applies to prompts up to 100,000 tokens; above that, input costs $0.50 and output costs $2.50 per million tokens.

[Google's introductory pricing](https://ai.google.dev/gemini-api/docs/pricing) for `gemini-4-argon` lasts through November 30, 2026, then rises to $4 input and $20 output per million tokens. Gemini 3.8 Flash's introductory pricing lasts through December 31, 2026, then rises to $1.50/$7.50.

[MiniMax's standard pricing](https://platform.minimax.io/docs/pricing/overview#models/text), verified November 2, 2026, applies to inputs up to 512K tokens; above that, input costs $0.60 and output costs $2.40 per million tokens.

# Open-Weight Models

Have another look at this "cheaper models" table using the developers' standard API prices:

|Developer|Model ID|Input Cost (1M Tokens)|Output Cost (1M Tokens)|
|---|---|---|---|
|OpenAI|`gpt-6-luna`|$0.10|$0.50|
|Anthropic|`claude-haiku-5-5`|$0.10|$0.50|
|Google|`gemini-3.8-flash`|$0.75|$3.75|
|MiniMax|`MiniMax-M3`|$0.30|$1.20|

[Claude Haiku 5.5's base pricing](https://platform.claude.com/docs/en/about-claude/pricing#long-context-pricing) applies to prompts up to 100,000 tokens; above that, input costs $0.50 and output costs $2.50 per million tokens.

[Google's introductory pricing](https://ai.google.dev/gemini-api/docs/pricing#gemini-3.8-flash) lasts through December 31, 2026, then rises to $1.50 input and $7.50 output per million tokens.

[MiniMax's standard pricing](https://platform.minimax.io/docs/pricing/overview#models/text) applies to inputs up to 512K tokens; above that, input costs $0.60 and output costs $2.40 per million tokens.

The [`MiniMax-M3`](https://huggingface.co/MiniMaxAI/MiniMax-M3) model is [open-weight](https://opensource.org/ai/open-weights), as is [`qwen3-coder`](https://huggingface.co/Qwen/Qwen3-Coder-480B-A35B-Instruct). That means the numerical parameters, the "weights," are **available to download and run**.

It's _kind of_ like open-source software... but not quite. The training data and training process can still be private. So, while you can run and fine-tune the model, reproducing it from scratch isn't _really_ possible without the code and data used to train it.

## What Are Weights?

This isn't a course on LLM architecture, but at a high level the process looks like this:

1. Gather a massive dataset – Reddit posts, GitHub repos, tweets, Wikipedia articles, etc.
2. Run that text through a training process that adjusts the model's internal parameters, its "weights," to reduce prediction error.
3. The end result is a giant file full of numbers that encode the patterns the model learned during training.

Then, to _use_ the model, you feed it input text and it generates output based on those learned patterns.

When people talk about "AI costs," they usually mean one of two things:

- **Training costs:** the cost of turning the training data into model weights. This is a _massive_ upfront expense for labs like Anthropic and xAI – sometimes [hundreds of millions of dollars](https://epoch.ai/data-insights/grok-4-training-resources) for a frontier model.
- **Inference costs:** the cost of _using_ the trained model to generate predictions. This is what you're paying for when you use [OpenCode Go](https://opencode.ai/go) or any other provider to code with AI.

> [!QUOTE] For an AI lab to turn a profit, they'd need to charge users enough to cover the costs of running their models (inference) _and_ to recoup development/training costs. So far this has [proven quite difficult](https://arstechnica.com/ai/2026/06/leaked-financial-docs-show-openai-is-losing-billions-of-dollars-a-year/)!

# Self-Hosting Models

You don't _have_ to use a provider like [OpenCode Console](https://opencode.ai/console/). You can be _your own provider_ by self-hosting an LLM. But running an LLM on your machine is a bit harder than self-hosting most "normal" software. The upside is privacy, control, and no per-token billing. The downside is more setup, weaker models (usually), and hardware constraints.

The biggest practical bottleneck is usually [VRAM](https://en.wikipedia.org/wiki/Video_random-access_memory), your GPU's _memory_. Model weights have to fit somewhere, and bigger models with large context windows increase memory pressure fast.

You'll hear models described as "X billion parameters." That's a (very) rough indicator of model capacity, but it's not a true quality score. For example, here are two open-weight models:

|Model family|Public parameter info|
|---|---|
|MiniMax M3|~428B total / 23B active ([source](https://huggingface.co/MiniMaxAI/MiniMax-M3))|
|Qwen3 Coder|480B total / 35B active ([source](https://huggingface.co/Qwen/Qwen3-Coder-480B-A35B-Instruct))|

At 16 bits per parameter, 1 billion total parameters requires about 2 GB of memory... so MiniMax M3's 428 billion parameters would require about **856 GB just to store the weights**, _before_ any additional inference overhead.

So you can see why most self-hosters run smaller models, often [quantized](https://huggingface.co/docs/optimum/en/concept_guides/quantization) to use less memory.

> [!WARNING] Don't treat "VRAM required" as one fixed number. It depends heavily on quantization, context length, batching, and inference engine settings.

## Self-Hosting With OpenCode

In OpenCode, local/self-hosted usage is often done via:

- [LM Studio](https://lmstudio.ai/)
- [Ollama](https://ollama.com/)
- [llama.cpp / llama-server](https://github.com/ggml-org/llama.cpp)

The most practical route is usually a dedicated inference server on your local network, likely on a different machine from your dev box. That machine runs the model and exposes an API endpoint through something like [LM Studio](https://lmstudio.ai/). Then you point OpenCode at that endpoint:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "lmstudio": {
      "settings": {
        "baseURL": "http://<gpu-host>:1234/v1",
      },
    },
  },
}
```

Replacing `<gpu-host>` with your inference server's hostname or IP address.

# Reasoning Models

A bit before GPT-4 dropped, researchers figured out that if you tell a model to "explain your reasoning," it gets _waaay_ better at hard problems. This showed up in early [chain-of-thought](https://en.wikipedia.org/wiki/Chain-of-thought_prompting) prompting experiments and turned out to be weirdly effective for math, logic, and complex coding problems.

> [!QUOTE] It's funny that this "breakthrough" was basically: "Hey, what if we let the model, you know, ~~burn more tokens~~ think longer out loud?" No new architecture, no fancy math – just let it ramble a bit before answering. While it's slower (and more expensive), it can also genuinely solve problems that it would fail on before.

## It's Built Into APIs

At its core, chain-of-thought started as a prompting trick. The big providers have since turned that idea into a first-class API feature. You can set a "reasoning effort" level that tells the model how much thinking budget to spend before answering.

OpenCode exposes that tuning through [variants](https://opencode.ai/v2/docs/models#variants). A variant is a named configuration for a given model that changes settings like reasoning effort, thinking budget, and "verbosity" (how detailed the responses are).

Variant names are **model-specific**, so `low`, `high`, or `max` may or may not exist for each model. OpenCode makes it easy by showing only the variants available for the model you've selected.

You can also define or override variants explicitly in your OpenCode config:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "openai": {
      "models": {
        "gpt-5": {
          "variants": [
            {
              "id": "poindexter",
              "settings": {
                "reasoningEffort": "high",
                "textVerbosity": "high",
              },
            },
            {
              "id": "grug",
              "settings": {
                "reasoningEffort": "low",
              },
            },
          ],
        },
      },
    },
  },
}
```

**Stick with the default variant most of the time.** If you need to, you can use Ctrl+T to cycle through the available variants, or `/thinking` to select one from a list.

![[Pasted image 20261127112725.png]]

## Fast Mode

OpenAI also offers a "[fast mode](https://openai.com/api-fast-mode/)," and [Claude now has it too](https://code.claude.com/docs/en/fast-mode), which tells the provider to process tokens more quickly, but at a higher price per token.

> [!QUOTE] If you're on some kind of subscription plan, and you're not using up your quota... use fast mode. Simple as.

# Payment Strategies

If you're not self-hosting, then you're using someone else's electricity and hardware to run an LLM. If you want serious LLM access for daily coding work, you've gotta pay for it. There are really only two ways to pay:

- **Pay-per-token API access** via provider keys and [`/connect`](https://opencode.ai/v2/docs/cli/providers)
- **Subscription-based provider access**, for example [ChatGPT Plus/Pro](https://chatgpt.com/pricing/), [Gemini AI Ultra](https://gemini.google/subscriptions/), or [Claude Max](https://support.claude.com/en/articles/11049741-what-is-the-max-plan)

## Pay Per Token

With pay-per-token pricing, every request has a direct unit cost. Base-tier, uncached prices from [OpenCode Console](https://opencode.ai/v2/docs/console/models#pricing) are, at the time of writing:

| Model                    | Model ID                   | Input (per 1M) | Output (per 1M) |
| ------------------------ | -------------------------- | -------------- | --------------- |
| DeepSeek V4.1 Flash Free | `deepseek-v4.1-flash-free` | Free           | Free            |
| GPT 5.6 Sol              | `gpt-5.6-sol`              | $4.00          | $20.00          |
| Claude Opus 5            | `claude-opus-5`            | $5.00          | $25.00          |
| Claude Fable 5.1         | `claude-fable-5-1`         | $10.00         | $50.00          |

Usage-based pricing may be the most cost-effective option _if you're not using many tokens_ and you're _using cheaper models_. Pay-per-token is also typically the **only** option when you build AI _into_ a live product, such as your favorite baked-salmon-loving bear.

## Subscription Access

Many providers also offer subscriptions for coding, but the tools they support vary by plan. Subscriptions simplify billing and reduce the chance that you accidentally light a ton of money on fire, but there are tradeoffs:

1. Some high-tier subscriptions cost around $100-$500/month, which is a lot if you aren't using _at least_ that much API-equivalent value.
2. Subscriptions are _not_ actually unlimited. They are still throttled and rate-limited. That said, if you're coding regularly, they can save you a _lot_ of money. I get well over $1,000 of usage out of my $200/month subscription, so for me it's a no-brainer.

# Cost Effectiveness

With each new prompt, you can quickly switch [models](https://opencode.ai/v2/docs/models) with `/models` and variants with `ctrl+t`. Those are your two main levers for controlling cost.

- **More complex task?** Smarter model, higher reasoning.
- **Less complex task?** Cheaper model, lower reasoning.

> [!QUOTE] You can waste a lot of time micromanaging this on every prompt. I just use a sane default for most work.

## Monitoring Costs

As you're watching OpenCode do its thing, keep an eye on the right sidebar's "Context" section. You'll see something like this:

```text
Context
147,529 tokens
37% used
$5.56 spent
```

This tells me that my current _session_, OpenCode's term for a conversation, has an estimated _token (API) cost_ of $5.56 so far, which is _not_ necessarily what you pay under a subscription due to the subsidy.

## I/O and Compute Aren't Expensive

Many developers new to AI assume `time = money` in coding sessions. _Not really._ OpenCode can spend a lot of _time_ on a task without creating a huge inference bill. **You pay for tokens, not time.**

For example, these things can take a while without adding much inference cost:

- Running computationally heavy test suites
- Executing SQL queries that take a long time to return
- Making many long-running network calls

# Tools

Tools are how an agent _does_ stuff, rather than just _talking_ about stuff.

Without tools, an LLM can only respond with text in a chat window. Sure, it can _suggest_ that you run a command, describe a refactor, or explain how to debug something, but it can't actually _do_ it for you.

With tools, **it can**.

## What Is a Tool?

A tool is essentially a function the model is allowed to call. For example, OpenCode comes with a `read` tool that lets the model read files.

The agent harness tells the model which tools are available, what each one does, and what arguments each accepts.

Say the model wants to read a file. It can do so by generating a [tool call](https://developers.openai.com/api/docs/guides/function-calling) – a _structured request_ naming the tool and supplying its arguments, kinda like this:

```json
{
  "tool": "read",
  "args": {
    "path": "internal/api/handlers.go"
  }
}
```

OpenCode parses that request, calls the tool, and adds the contents of the file that it read back into the model's context. The model can then use that information to respond to you or choose another tool call.

# Built-in Tools

OpenCode has some built-in tools that you don't need to install yourself. The most important ones for day-to-day coding are:

- `read`, `glob`, and `grep` for gathering context
- `edit`, `write`, and `patch` for changing files
- `shell` for running commands
- `webfetch` and `websearch` for fetching pages and searching online
- `question` for asking you clarifying questions (which displays a custom selector UI)
- `skill` for loading reusable `SKILL.md` files (we'll cover these later)

> [!QUOTE] A good agent harness makes it seem like the LLM is interacting directly with files and tools on the system, but it's still ultimately just text-in, text-out!

# Specialized Tools

It's tempting to think:

> Bash can do almost anything, so what's with all these specialized tools like `webfetch` and `read`?! Why not just `curl` and `cat`?

In practice, specialized tools are nice because:

- They give the model a **cleaner interface**.
- You can **control their availability and versioning** in the agent.
- They return **more structured output**.
- They let you **control permissions more tightly**.

In other words, the agent's developers can shape a tool specifically for coding work. For example, `webfetch`:

- Can convert HTML responses into Markdown, which is MUCH more token-efficient
- Is permission-aware
- Has built-in timeouts and size guards

As another example, OpenCode's `grep` tool is _not_ just the Unix [`grep` command](https://man7.org/linux/man-pages/man1/grep.1.html) or even the modern [`ripgrep`](https://github.com/BurntSushi/ripgrep).

It _does_ use `ripgrep` under the hood, but it's also permission-aware, workspace-aware, and returns results in a shape that's better for the model.

## Bash Is the Fallback

All that said, specialized tools are _not_ a replacement for the `shell` tool. Your shell is still the critical escape hatch. It's how your agent can do _seemingly_ anything on your command line, even when no dedicated tool exists.

# Custom Tools

Plugins can [register custom tools](https://opencode.ai/v2/docs/build/plugins#tools) when OpenCode's built-in tools can't handle a specific job.

Once a custom tool is set up, it participates in the same tool system as the built-ins.

## When Should You Make a Tool?

Custom tools are useful for specialized actions the agent performs repeatedly:

- Querying an internal database safely
- Calling a project-specific API
- Wrapping a complicated script behind a simpler interface
- Looking up metadata from a system the repo depends on

The main benefit is a **clean, task-specific interface** instead of forcing the agent to reinvent the same script every time it needs that action.

Every OpenCode custom tool **comes from a plugin**. Defining a new tool for a project/repo just means adding a small plugin file under `.opencode/plugins/`.

# Create a Custom Tool

Like other OpenCode config, tools (and the plugins that define them) can be _project-specific_ or apply to _all_ your _personal_ projects:

- **Project-specific tools** go in `.opencode/plugins/` in the repo. Assuming you allow that folder to be tracked, the tools will also be _shared among collaborators_.
- **Personal tools** go in `~/.config/opencode/plugins/` for use across many projects.

## Plugins Are TypeScript

OpenCode loads TypeScript and JavaScript plugins directly, but we recommend using TypeScript so that [`Plugin.define()`](https://opencode.ai/v2/docs/build/plugins) has nice type information.

Now, local plugin dependencies are **not** installed automatically. `Plugin.define()` needs to have `@opencode/plugin` listed in a `package.json`, for example:

```sh
cd .opencode
bun add @opencode/plugin@2.0.3
```

With that dependency available, you create a plugin file and register the tool with `ctx.tool.transform()`. For example:

```ts
import { Plugin } from "@opencode/plugin";

export default Plugin.define({
  id: "applymaxxing.database-tool",
  setup: async (ctx) => {
    await ctx.tool.transform((tools) => {
      tools.add({
        name: "database",
        description: "Query the project database",
        input: {
          type: "object",
          properties: {
            query: { type: "string" },
          },
          required: ["query"],
          additionalProperties: false,
        },
        options: { codemode: false },
        execute: async (input) => {
          const { query } = input as { query: string };
          return { content: `Executed query: ${query}` };
        },
      });
    });
  },
});
```

If that file lives at `.opencode/plugins/database.ts`, OpenCode discovers the plugin automatically and registers the `database` tool. The `id` names the _plugin_, and the `name` of the _tool_ is what OpenCode exposes to the model.

## Tool Definitions

Each tool needs a `name`, `description`, JSON-compatible `input` schema, and `execute` function. It can also declare an `output` schema. If you omit that schema, you'll need to return model-visible `content` (plain text) as the example does.

The optional second argument to `execute` contains session metadata like `sessionID`, `agent`, and `messageID`, plus a `progress` function for reporting status.

By default, custom tools use [Code Mode](https://opencode.ai/v2/docs/tools/#execute), meaning the model writes JavaScript that calls tools, and OpenCode runs it through the `execute` tool. This lets the model _combine_ tool calls and process their results in code.

That said, this example sets `options: { codemode: false }` so the model will call `database` directly, just to show that you can.

 > [!WARNING] Tool names are normalized, so duplicate names _can_ collide. Give your tool a specific name instead of trying to replace a built-in... unless you _really_ want to override one.