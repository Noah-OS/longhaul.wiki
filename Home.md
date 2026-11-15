**Longhaul** is a Claude Code plugin for long sessions and for more than one account. At 200,000 tokens of context it has Claude save a checkpoint, then compacts the chat; with more than one of your own Claude subscriptions, at a usage limit it asks, then moves the chat to another one or carries it on when the limit resets. It also shows where a conversation's tokens went, and flags the tool calls that put a big file into the context whole or a file the context already holds. Every measurement of its features is published on [Measurements](Measurements): the checkpoint helps Claude recall a little more after a compaction, and was not shown to make the work after it better. It is a Claude Code plugin and a terminal command in one Python file (plus a two-file VS Code launcher and a hooks module for Claude Code's own status entry and pop-ups, auto-compact and the accounts screen), standard library only. Since 0.3.2 it runs in OpenAI's Codex too ([Codex](Codex)). This wiki holds the detail; the [README](https://github.com/Noah-OS/longhaul#readme) is the step-by-step guide.

> [!NOTE]
> The wiki describes the code on the default branch and is not versioned with it. For a release, the [changelog](https://github.com/Noah-OS/longhaul/blob/main/CHANGELOG.md) and the [release notes](https://github.com/Noah-OS/longhaul/releases) are the record. This text matches 0.3.8.

## Vision

> Longhaul helps Claude Code sessions run for a long time, and helps the model use its context well, without losing what the work needs or making the results worse.

The aim is not the lowest token count. It is work that finishes, with less avoidable usage, numbers you can trust, context that survives a compaction, and no loss of quality.

## Where it stands

| Outcome | Where Longhaul stands |
|---|---|
| You can see where a conversation's usage went, measured apart from estimated | **Done.** [`inspect`](Usage-Report) names each number's source and how sure it is, shows the subagents by agent type and model, and, since 0.3.0, where the context cost more than its size. |
| Work picks up from an explicit checkpoint, not only from the conversation's summary | **Done.** [The checkpoint](Checkpoints) comes back after a compaction or a resume, and once after `/clear`; since 0.3.0 it keeps your words, the facts found and what failed. |
| A long conversation stays small without losing the thread | **Built; the saving is not measured yet.** The context reminder asks Claude to save a checkpoint, then Longhaul compacts once; a long subagent run is told to finish its step and report back ([Checkpoints](Checkpoints)). |
| Each subagent runs on a model that fits its job | **Built; the saving is not measured yet.** [Auto Model](Auto-Model) gives Claude a short guide and logs every pick; a models trial measures it. |
| Exploration reads less of what it does not need | **Partly.** [The guard](Context-Guard) flags the costliest reads, warn by default, and shows each flag; [the output filter](Context-Guard#the-output-filter) runs in shadow, counting what it would cut; [no saving is measured yet](Measurements). |
| You can see what is set up, and what to do next | **Done.** [`longhaul doctor`](Installation#check-the-setup) is a read-only checklist; the first chat after an install or an update points to it. Since 0.3.2 it also counts the hooks each event runs and times Longhaul's own against their 100 ms budget ([Hooks](Hooks#the-hook-budget)). |
| You can set Longhaul up without a terminal | **Done** in 0.3.2. `/longhaul:manage` runs the setup commands from a chat, each one after your yes in the chat ([Commands](Commands#from-a-chat)). Since 0.3.3 `/accounts` manages the accounts with buttons ([The accounts screen](Account-Switching#the-accounts-screen-accounts)). |
| Each optimisation is judged by the work's result, not by a token count | **Done for the guard.** The index, Auto Model and the Advisor have trials or benchmarks planned, under way or waiting ([Roadmap](Roadmap)). |
| Long work carries on after a usage limit, a crash or a lost link | **Experimental.** [The supervisor](Account-Switching) is opt-in, checked against a fake Claude and in short live checks. In `ask`, the default, the terminal asks before it moves a chat, and before it runs one on an account its folder is not kept for; with every account at its limit it offers the first one to reset. Since 0.3.3 the VS Code panel asks too, in `/accounts`, and carries a chat on at a reset: Longhaul stays in each panel chat for that, unless `"switch_mid_session": false` in `~/.longhaul/vscode.json` turns it off ([At a limit in the VS Code panel](Account-Switching#at-a-limit-in-the-vs-code-panel)). Since 0.3.4 a chat reopened on an account at its limit asks at once, in the terminal and in the panel. |
| The same help in Codex | **Built** in 0.3.2: the checkpoint, the context reminder, the guard, the output filter in shadow and Auto Model's log, with `inspect --agent codex` and the doctor's Codex line. Not the display, Longhaul's own compaction, the Advisor, a model lowered or account switching ([Codex](Codex)). |
| Every integration can be off | **Done.** The index build is on by default and `LONGHAUL_INDEX=off` turns it off; Auto Model is a guide and `longhaul models off` turns it off; the Advisor is off by default. |
| Longhaul depends on no other project | **Done.** One Python file, standard library only; it never installs another program. |

## Principles

- **Measure before claiming.** No saving is claimed without a repeatable measurement, and a run that shows a cost is written up as a cost ([Measurements](Measurements)).
- **A usage limit, a crash and a lost link are different stops.** At a usage limit the supervisor asks, moves or waits for the reset. A crash is a non-zero exit that Claude Code's SessionEnd hook did not record as you closing the chat or signing out; after one it reopens the conversation after a countdown that grows each time, and stops reopening when Claude has crashed more than five times in 30 minutes (`LONGHAUL_MAX_REOPENS`, `LONGHAUL_REOPEN_WINDOW`). A lost Remote Control link is reconnected once Claude is idle and the network answers ([Account switching](Account-Switching)).
- **Integrations are candidates until measured.** Since 0.2.2 Longhaul builds a CodeGraph map by default where CodeGraph is installed, and since 0.3.6 a Trail-Code map only with `LONGHAUL_INDEX=all`; `off` turns it off. Two measures found no token saving from a map ([Code index](Code-Index)). Auto Model guides rather than routes: Claude picks each subagent's model, and a trial measures whether that pays ([Auto Model](Auto-Model)).
- **The Advisor works inside Claude Code.** Anthropic's [advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool) is an API feature. Longhaul's [Advisor experiment](Advisor-Experiment) instead calls a read-only Claude Code subagent on a stronger model, in the same session and on the same account, with no new credential.
- **Fail open, except where it must not.** A hook that goes wrong lets the call run; the Advisor's check of a consultation denies what it cannot check ([Hooks](Hooks)).
- **Show what it does.** The guard's flags, the reminder, a compaction, a checkpoint brought back and a refused prompt are each one log line and a pop-up in the [Longhaul display](Usage-Report#the-longhaul-display), the VS Code panel included.
- **Your own subscriptions, on your terms.** Account switching moves one person's conversation between that person's own subscriptions, asks first by default, and is off unless you turn it on. Read your subscriptions' [terms](https://www.anthropic.com/legal/consumer-terms) and decide for yourself.

## Scope

**In scope**

- A Claude Code plugin and a terminal command: the usage report, the guard, the checkpoint, the status line and its ledger, the display.
- Measuring usage and context from what Claude Code writes, each number with its source.
- Structured checkpoints, putting them back, and keeping a long conversation small: the context reminder, auto-compact, the subagent reminder.
- Guiding code exploration: the guard's advice, the code-index note, the index build; the output filter, measured before it cuts anything.
- Guiding each subagent's model: Auto Model's guide, its optional cap, its log.
- Setup and updates: `longhaul doctor`, the release notice and the status line's update word, `longhaul update`, the hook budget; the setup commands from a chat (`/longhaul:manage`), each after your yes, and the accounts screen (`/accounts`).
- An adapter for OpenAI's Codex: the checkpoint, the context reminder, the guard, the output filter in shadow and Auto Model's log, `inspect --agent codex`, Codex's allowance in `usage`, and the doctor's Codex line.
- Optional, switchable integrations: CodeGraph, Trail-Code, the Advisor experiment.
- Supervising a terminal session, or a VS Code panel chat, across your own subscriptions (advanced, opt-in), asking at a limit and carrying on at a reset, and keeping a folder to the account it belongs to.
- Benchmarks and trials of usage and of the work's quality; the tests, CI and releases.

**Out of scope**

- A replacement for Claude Code, or a model of its own.
- A promise that every interruption can be resumed.
- Treating Claude Code's undocumented files as a stable interface: the supervisor reads them, is checked on named versions, and says when the running version has not been checked.
- Getting around a provider's terms, subscription limits or usage controls.
- Switching a model or an account without your consent and a visible trace.
- Changing the main conversation's own model: a hook cannot.
- Writing Codex's `config.toml` or `AGENTS.md`: where a setting would help, the doctor gives the line to paste.
- Cutting context to lower a number without checking that the work is still right.
- Depending on another project.

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Requirements, the plugin and the Advisor's plugin, the terminal command and the status line, the doctor, updates, uninstalling, supported platforms |
| [Usage report](Usage-Report) | `inspect`, the status line, the ledger, the Longhaul display, and what each number means |
| [Context guard](Context-Guard) | The three rules, warn, block and off, what you see of it, and what blocking costs; a subagent's long wait; the output filter |
| [Checkpoints](Checkpoints) | Saving the state, putting it back, the carry after `/clear`, the context reminder, auto-compact and the subagent reminder |
| [Measurements](Measurements) | The method, the runs so far, the trials, and what is measured next |
| [Hooks](Hooks) | The fourteen hooks and the hooks module, Codex's eight, the hook budget, what each does, and how to turn them off |
| [Code index](Code-Index) | CodeGraph and Trail-Code: detection, the build, the local exclude, what was measured |
| [Auto Model](Auto-Model) | Each subagent's model by how hard its job is: the guide, the log, the cap, the modes, the trial |
| [Advisor experiment](Advisor-Experiment) | A stronger model's review at four decision points, off by default |
| [Account switching](Account-Switching) | Carrying a conversation across your own subscriptions (advanced, experimental), the switching modes, the accounts screen (`/accounts`), reserved folders and `longhaul allow`, the VS Code panel and its question at a limit |
| [Codex](Codex) | Longhaul in OpenAI's Codex: the install, what runs there and what does not, `inspect --agent codex`, the doctor's Codex line, what it reads |
| [Privacy and security](Privacy-and-Security) | What is written where, what is sent, and the reliability, compatibility and policy rules |
| [Architecture](Architecture) | How the parts fit together, and the optional integrations |
| [Commands](Commands) | Every `longhaul` command, and what runs from a chat |
| [Limitations](Limitations) | What is not covered or not yet checked, the risks, and the open questions |
| [Roadmap](Roadmap) | Where each part of the plan stands, and the releases |

## References

- Claude Code: [costs](https://code.claude.com/docs/en/costs), [hooks](https://code.claude.com/docs/en/hooks), [plugins](https://code.claude.com/docs/en/plugins), [status line](https://code.claude.com/docs/en/statusline).
- Anthropic: [prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool), [consumer terms](https://www.anthropic.com/legal/consumer-terms), [usage policy](https://www.anthropic.com/legal/aup).
- Code indexes and routing: [CodeGraph](https://github.com/colbymchenry/codegraph), [Trail-Code](https://github.com/trailhq/Trail-Code), [autoswitch](https://github.com/ilyesarf/autoswitch) (a reference for model routing; Longhaul does not use it).
