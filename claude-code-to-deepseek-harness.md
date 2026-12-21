---
tags: [ai-agent]
---

# Why I Moved from Claude Code to DeepSeek Harness

For most of this year, Claude Code did the work in my agent, and the model was Claude.

At the end of November and into early December, I changed both layers: Claude became DeepSeek, and Claude Code became DSH.

## Why I switched

**Open weights and open source.** A model doesn't quietly get dumber, and it doesn't disappear one day. I also increasingly think this is where things are heading. I've used Linux for years and ran Arch as my main desktop, so open source isn't new to me. I run my own agent, I can read the code, I have a pile of skills and rules I wrote myself, and I don't want to stake that whole workflow on one company's closed program.

**DeepSeek has crossed the "good enough" line, so what's left to compare is speed and cost.** Once a model's intelligence clears the bar, the rest is fast and cheap. I have my own benchmark module, and the tasks in it come from my day-to-day work. claude-opus-5.5 averages 7.8 (5 runs), and deepseek-v4.1-flash-1017 averages 7.0 (13 runs). Since these tasks are my own daily cases, DeepSeek and Opus are close in my experience. DeepSeek's fast service often runs at 1000+ tok/s, and that's what I actually wanted.

![My benchmark comparison: claude-opus-5.5 averages 7.8 (5 runs), deepseek-v4.1-flash-1017 averages 7.0 (13 runs)](https://cdn.luohy15.com/images/claude-code-to-deepseek-harness/benchmark-model.jpg)

## How I switched

The model went first. Most chats switched to DeepSeek, still wrapped in Claude Code. Both speak the Anthropic Messages protocol, so that pairing works. After the switch my work still moved forward as usual, and that was a pleasant surprise.

Then the harness. Claude Code's loop is closed source, so I can configure it but can't freely change what it sends out. DSH is DeepSeek Harness, and the command is `dsh`. It's in developer preview now, MIT licensed, with its own agent loop. Most behavior is left to plugins: tools, sessions, storage, the model loop. I can read `dsh`'s loop and change it.

I've been calling different agents from y-agent ([my personal agent](https://luohy15.com/2026/09/27/my-personal-agent-setup)), and changing the model is just editing a bot config: an endpoint, a key, a model name. My todos, notes, and chat records aren't inside the model, so changing the model didn't move my work. Changing the harness meant adding a backend. When I wired in Codex, Pi, and agy earlier, I had already unified the contract for startup, output streaming, session resume, and steering a run in progress, so `dsh` fitting that contract meant one more adapter.

The first switch to `dsh` had problems. Same model, same task, clearly worse output. I looked at the request bodies in the gateway: model, route, key all the same. The difference was the thinking option. Claude Code sends adaptive thinking on every call, and `dsh` at the time sent none, because it was set to disabled on that route.

The fix was a small plugin: wrap the outgoing request, set `thinking` to `adaptive`, and take effort from the chat's setting.

My DeepSeek route goes through OpenRouter, and this same plugin covered three other things on that path. When OpenRouter sends null cache counters, it zeroes two fields so `dsh` doesn't throw `MALFORMED_RESPONSE` at the start of a turn. It also tags every request with `x-session-id` to group usage, and pulls the `cost` reported in the stream into my cost records.

Image input works now too. y-agent puts the image on the node first, and `dsh` hands it to a vision model through its own `read_image` tool.

I can also cut in on a chat that's running. Headless `dsh` reads stdin until EOF, so it had no interactive channel; a small plugin watches the message directory y-agent leaves behind and hands new messages to `agent.steer()` at the next step boundary.

### Rules outside the request

Once thinking was back, the quality difference was gone. On the same deepseek-v4.1-flash-1214, Claude Code averages 8.0 (12 runs) and `dsh` averages 7.8 (13 runs). Moving the harness from Claude Code to DSH didn't change much either.

![My benchmark comparison: deepseek-v4.1-flash-1214 on claude_code averages 8.0 (12 runs), on dsh averages 7.8 (13 runs)](https://cdn.luohy15.com/images/claude-code-to-deepseek-harness/benchmark-harness.jpg)

Before the formal switch I went through a readiness check. Most of what was left had nothing to do with model quality.

- `dsh` reads user-level rules from `~/.agents/AGENTS.md`. Mine used to load through a `~/.claude/CLAUDE.md` symlink, which broke on `dsh`. Sessions got none of the todo, dispatch, or publishing rules.
- Five SKILL.md files failed to parse because their descriptions weren't quoted, and `dsh` dropped `convert`, `dev`, `email`, `hr` and others from the catalog. Quoting them fixed it.
- `dsh` called a model to generate a title every time a chat opened. A roughly 55 KB request to produce a title y-agent never reads. I turned that off.

I fixed all of these later.

### Now

I changed my two DeepSeek bots to use `dsh` as the preferred backend, with Claude Code second (for older sessions). URL, model, and key didn't change.

Chats that were already open keep the backend they started with, so nothing in flight had to be moved. To roll back, it's the same setting, and no release needed.

## What I think

Open weights and open source change what I can do next: I can read the harness, change it, pin to a version I trust, and later move inference somewhere I control.

Model traffic doesn't need a prediction anymore. On the December 6 [OpenRouter model rankings](https://openrouter.ai/rankings#top-models), by weekly token volume, the top two are both DeepSeek models: DeepSeek V4.1 Flash 1017 at 97.4T, DeepSeek V4.1 Flash at 13.4T. Claude's highest, Opus 5.5, is fifth at 8.66T.

My view: Anthropic will keep taking the most expensive slice of the work, meaning frontier models, enterprise contracts, and people who don't want to run their own models. That won't change in the short term.

Open weights mean the same model can show up on many providers and run on other people's machines. None of those requests land on Anthropic's books. By the end of 2027, measured in tokens, I think open-weight models together will exceed any single closed provider, and DeepSeek is the largest share of that.

"One company dominating" and "the most traffic" aren't the same thing. Anthropic may stay the most profitable one, and DeepSeek the one that runs the most.

For me, this step is one-way. Model on DeepSeek, Claude Code on `dsh`, and the dependency on Anthropic is gone. There's no reason to go back, unless it builds another lock-in that's hard to leave.
