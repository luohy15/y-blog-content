---
tags: [ai-agent]
---
# My Personal Agent Setup: One Entry Point, Everything Connected

![Architecture: desktop, tablet, and phone use Web or Gateway to reach one y-agent system; an agent CLI (Claude Code, Codex, Pi, or Antigravity) runs the task on the selected execution node, with files on that node and task records on RDS; model access is configured per bot, with DeepSeek the model most chats use, alongside Claude, GPT, and Grok subscriptions and other per-bot models, with provider-specific routes and terms.](https://cdn.luohy15.com/blog/images/my-ai-dev-setup.svg)

I recently read ["My Agent Setup"](https://knowledge.you-find.me/articles/9c37a536-d589-4508-8f14-870f19b24735), which breaks the author's tools down into Client, Memory, Runtime, Gateway, and model sources. I liked that angle, so here's a look at my own setup through the same lens.

First, the problem I want to solve: **when I have a task in mind, I don't want to open my laptop, find the project, and launch a terminal before I can start talking to an agent.** If I can explain what I need from my phone, it should be able to get started. Call me back when there's a decision to make or work to check.

So I keep the default workspace on EC2 and use y-agent as one entry point, whether I'm on desktop or mobile. Telegram and WeChat plug in through a Gateway as better chat input interfaces. Code, notes, and task records stay in my own system, rather than belonging to a particular chat window.

I call it a personal agent rather than a dev setup because the tasks aren't only code. The same system holds my todos, notes, calendar, and finance records, and the same entry point handles things like preparing for a trip or thinking through a decision. Development is still where I use it most, so most of the examples below are about code. The structure is the same either way.

> **Update, December 2026:** The model I run most is now DeepSeek, the backend list has one more CLI, and the messaging side now goes through a Gateway for Telegram and WeChat. The sections below reflect these changes; the history stays as I wrote it.

## Trying It in Boston: Could I Work with Just a Tablet?

On my [trip to Boston](https://luohy15.com/2026/09/08/boston-2026), I left the laptop behind and took only an iPad and iPhone. As I wrote in the travelogue:

> Partly as an experiment, to see whether a tablet alone is enough to get work done.

The answer was yes. This setup actually supported my work during the trip, not just sending a message from my phone and checking progress.

The trip prep went through the same system too. The packing list was a note there, checked against the itinerary before I left.

Of course, it wasn't as efficient as working on a laptop or a large screen. But the difference was mainly in the display and interaction on my end. Nothing changed about how the agent did its work. It still read code, edited files, and ran commands in the same cloud environment. Switching to an iPad didn't take any tools away from it.

My friend L jokingly called the system **waywork**, combining work and on the way. With just Telegram and Safari, I can get work done on the road.

The name fits. It's not that a tablet can replace a computer for everything. It's that when I need to do some work away from my desk, I don't first have to get back to the laptop with the dev environment installed.

## The Setup at a Glance

| What the layer handles | What I use |
| --- | --- |
| Sending requests and reading results | The web UI, or a Gateway for Telegram and WeChat |
| Storing context, personal records, and task state | Files on the execution node + a database on RDS |
| Reading code, editing files, running commands | Claude Code, Codex, Pi, or Antigravity, one backend per chat |
| Choosing the machine | An execution node: the default EC2 box, or another machine I register |
| Connecting to models | Each bot's ordered connection entries, pairing an endpoint with a model |
| Model sources | DeepSeek as the main model now, plus Claude / GPT / Grok subscriptions and other per-bot models |

These aren't six services in a linear pipeline. Files and the database hold material that's read and written as needed during work; they aren't a stop every model request has to pass through. And the model source isn't the execution method: which CLI runs the task, which machine it runs on, and which model answers are three separate questions.

Here's how a task moves through the setup.

## Entry Point: y-agent Is the Universal Entry Point, the Gateway Is the Input Interface

[y-agent](https://github.com/luohy15/y-agent) is my universal entry point. Whether I'm on desktop or mobile, conversations with agents, task management, context, and results all live around the same system.

The web UI is the native client. I also want to reach the same system from the chat apps I already use, so I put a Gateway between them and y-agent. Telegram and WeChat already make conversation easy. The Gateway turns a message from either one into a turn in y-agent and sends the reply back to the app it came from, so I don't have to polish my own input UI. For notices, it picks an available channel: WeChat is the current preference, with Telegram as the fallback.

This isn't y-agent on the web and a separate agent per chat app. Both channels lead into the same tasks and context, and switching apps doesn't mean introducing the project all over again.

Say I want to change a feature. I start by explaining what I want. Work that needs ongoing tracking becomes a todo, and the discussion, plan, and changes stay attached to that task. I don't have to dig them out of chat history afterward.

Remote chat alone isn't the point. If I just move a terminal onto my phone, I'm still watching it work. What I want is: **I send out a task, and what comes back is something that needs my attention.**

## Memory: Files on the Node, Structured Data on RDS

When a new session takes over, the hard part isn't getting it to write code. It's getting it to understand what's already been decided.

My approach is fairly plain. Code, project conventions, plans, review conclusions, and personal notes go in files. Task state, chat records, and the links between them go in the database. The files live on the execution node, which is the central EC2 machine by default. The database runs on RDS, in one place.

Files are good for keeping the full story. Why a design was chosen, which alternatives were rejected, where to pick up next: a note is easier to find than fragments scattered across dozens of chat turns.

The database is good for specific questions: which sessions worked on this task? Whose turn is it? Which task was that earlier plan linked to? The agent queries this data through the `y` CLI, without me copying it over manually.

If a different session takes over halfway through a task, it reads the todo first, then follows the links to the plan and progress. It doesn't need every conversation from the previous session, but it does need to find the facts required to continue.

So by memory, I don't mean "put every chat back into the prompt." **Saving something and finding it when you need it are two different things.** I use task IDs to connect records from the same piece of work, then tags to find related topics. I covered this in [an earlier post](https://luohy15.com/trace-and-tag).

The same goes for personal data. Something starts as a record: a note, a todo, a calendar event. It gets linked to the task it belongs to, and found again when a later task needs it. When a way of handling something keeps repeating, I first describe it in prose, and once it settles I codify it into a skill or a CLI command. The development steps in this post are skills like that, and so is the checklist I use for thinking through a decision.

## Execution: One Agent CLI per Chat, Orchestration Outside

The agent CLI is what actually reads code, edits files, and runs commands. Claude Code is still the backend I use most, and for a few months it was the only one. Codex and Pi are running again, and agy, the Antigravity CLI, joined at the end of November. All of them are external CLIs; I haven't written a coding agent loop myself.

An execution backend is the coding CLI that owns the tool loop and its own session. The model is what answers inside it. y-agent picks a backend for a chat, and the model comes from that chat's bot configuration. Most of my chats now run a DeepSeek model inside Claude Code, so the backend name and the model name no longer line up. I used to let "Claude Code" stand for both, which made this kind of change harder to describe.

The same task structure works across all of them. Dispatch, skills, todos, and the sub-chat records don't belong to a particular CLI. The backend is only the process doing the work.

Each chat pins its backend when it starts. I can move the chat to another bot, but only one with a connection on the same backend. Going from a Codex chat to a bot that only has Claude Code is refused instead of quietly opening a new session. Each CLI resumes a session in its own format, and the transcript I read is y-agent's, not the CLI's. A new chat is how I change harnesses.

I've run several backends before and cut them. At the end of July I removed Codex, Pi, and the rest and kept only Claude Code, because every backend was a separate integration to maintain. In November Codex came back, then Pi, then agy, on one shared contract for launch, output streaming, session resume, and mid-run steering. That contract is what changed. Adding another CLI no longer means rebuilding the session lifecycle each time.

But deciding how to split a task, which session to assign it to, and how to hand results over lives in y-agent.

For something simple, one session can finish the job. A more involved development task usually goes through planning, implementation, and review. Each step can use a fresh session that reads the material attached to the same task, rather than squeezing every stage into an ever-longer conversation.

These sessions aren't a fixed set of "employees" sitting around, either. Each loads the skill it needs for the work at hand, and splits off more work if the task calls for it. A skill holds the instructions for how that step should be done: how to plan a code change, say, or how to walk through a personal decision with a checklist.

One practical reason I keep orchestration outside is that **I want to manage the sub-task chat records too.** I can see their inputs and outputs, and step in to correct course when needed, instead of only getting the main session's account of what happened.

Splitting things up doesn't automatically make them better. If the requirements are unclear, several sessions can get them wrong together. A review doesn't replace my own acceptance check, either. Orchestration organizes the work; it doesn't decide what I actually want to build.

## Where It Runs: EC2 by Default, My Mac on Request

The other choice is the machine. By default a chat runs on the central EC2 box, which also dispatches work and holds the task records. I can register another machine as an execution node and start a chat on it with `y chat --on <name>`. My MacBook is one of those nodes. It runs the same chat interface, with the process and working directory local to that machine.

A chat keeps the node it started on. The node holds that chat's process and files. Task state, chat records, and dispatch stay in the central system. If the machine is asleep or unreachable, the chat fails instead of moving to EC2.

The point isn't speed. Some work needs to happen on a particular machine, with its local tools, files, or network. The cost is that every node needs the CLI, the login, and the workspace ready, and I have to keep it that way.

The default node launches with the bot's model credentials. A node can be configured to use its own Claude login instead. That choice belongs to the node, not to the chat.

## Model Access: Chosen per Bot, Separate from the Workspace

The model I run most is DeepSeek. My subscriptions are Claude, GPT, and Grok, and a few other models are configured for individual bots. Which endpoint a request goes through is part of the bot configuration.

I deliberately keep a few things separate:

- y-agent handles how I hand over tasks and find context again.
- Claude Code, Codex, Pi, or Antigravity handles how a session uses tools to carry out the work.
- The execution node handles which machine the process and workspace sit on.
- The bot configuration handles which endpoint and model a session uses.
- Subscriptions and provider accounts provide model capabilities; they aren't where project state lives.

A bot configuration now carries an ordered list of connection entries. Each entry pairs a backend with a protocol endpoint and a model name, and the first entry is the default. The bot I use most has one entry: Claude Code, one endpoint, and a DeepSeek model. A bot configured with two entries, for example, lists Claude Code first and Pi second, both pointing at the same model through the same endpoint. Codex uses a different protocol endpoint than Claude Code and Pi, so the endpoint travels with the backend instead of being guessed.

I don't want switching models to mean switching my work interface and task records too. At the very least, where the code lives, where the plan is, and what's still unfinished shouldn't depend on which model provider I chose this time.

But separating the layers doesn't make every combination compatible. Interfaces, tool calling, and each provider's subscription restrictions still need to be checked individually. This is a description of my own setup, not a tutorial claiming that buying a subscription lets you use it as a general-purpose API.

Working this way has limits too. My records stay on my machine, but inference does not: context sent to a model still leaves it. A model or endpoint change is still mine to handle.

## Putting It Together: I Handle the Ends, Let It Run in Between

For an ordinary feature request, this is how I want things to go:

1. I explain what I need through the web or a Gateway and leave a trackable task.
2. The agent reads the project and existing material, making a plan first if needed.
3. An execution session on the chosen backend and node edits code and runs checks in the working directory, then a review session examines the changes.
4. The plan, review conclusions, and progress are attached to the task, not left only in separate chats.
5. When a decision, publication approval, or acceptance check needs me, the task comes back.

Publication is a separate boundary. Passing review doesn't mean something can go straight to production. Which version is being shipped and which changes it includes need to be clear, and I approve it first.

When a task needs me, it goes into `awaiting`, my inbox. If it's still running or just waiting for another sub-task, it shouldn't call me back to click "continue."

I've [written about this separately](https://luohy15.com/async-collaboration-awaiting). For daily use, it matters more to me than adding another model: I no longer have to keep switching chats to guess whether it's my turn.

## The Costs Are Straightforward Too

This isn't something I install and forget. EC2, the database, the client, and keeping state consistent between them all become my maintenance work. When something breaks, I can't just blame the model.

Each backend is another CLI to install, authenticate, and upgrade. Each node is another machine that has to be online with the right workspace. The shared contract made adding a backend cheaper; it did nothing for the machines.

Keeping my own task records also means being responsible for backups, permissions, and data boundaries. Being able to switch models doesn't make the whole system free of migration costs.

If I only wanted AI to help change a few lines of code now and then, an off-the-shelf tool would be much simpler. I'm willing to maintain this setup because I don't just want a better chat box. I want it to fit into how I handle things every day.

Looking back at the table, the models, the CLIs, and the machines are the parts most likely to change. Project context, personal records, task records, and the way work gets handed over are the parts worth keeping.

**That's the working habit I want to preserve: hand over a task whenever I need to, have somewhere to check what happened, and come back when it's my turn.**
