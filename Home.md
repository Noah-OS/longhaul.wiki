**Longhaul** shows where a Claude Code conversation's tokens went, flags the tool calls that put a big file into the context whole or a file the context already holds, and puts the model's own checkpoint back after a compaction or a resume. It is a Claude Code plugin and a terminal command in one Python file (plus a two-file VS Code launcher), standard library only. This wiki holds the detail; the [README](https://github.com/Noah-OS/longhaul#readme) is the short version.

> [!NOTE]
> The wiki describes the code on the default branch and is not versioned with it. For a release, the [changelog](https://github.com/Noah-OS/longhaul/blob/main/CHANGELOG.md) and the [release notes](https://github.com/Noah-OS/longhaul/releases) are the record.

## Vision

> Longhaul helps Claude Code sessions run for a long time, and helps the model use its context well, without losing what the work needs or making the results worse.

The aim is not the lowest token count. It is work that finishes, with less avoidable usage, numbers you can trust, context that survives a compaction, and no loss of quality.

## Where it stands

| Outcome | Where Longhaul stands |
|---|---|
| You can see where a conversation's usage went, measured apart from estimated | **Done.** [`inspect`](Usage-Report) names each number's source and how sure it is. |
| Work picks up from an explicit checkpoint, not only from the conversation's summary | **Done.** [The checkpoint](Checkpoints) comes back after a compaction or a resume. |
| Exploration reads less of what it does not need | **Partly.** [The guard](Context-Guard) flags the costliest reads, warn by default; [no saving is measured yet](Measurements). |
| Each optimisation is judged by the work's result, not by a token count | **Done for the guard.** The index and the Advisor have benchmarks planned or waiting ([Roadmap](Roadmap)). |
| Long work carries on after a usage limit, a crash or a lost link | **Experimental.** [The supervisor](Account-Switching) is opt-in, checked against a fake Claude and in short live checks. |
| Every integration can be off | **Done.** The index build and the Advisor are off by default; model routing is not built. |
| Longhaul depends on no other project | **Done.** One Python file, standard library only; it never installs another program. |

## Principles

- **Measure before claiming.** No saving is claimed without a repeatable measurement, and a run that shows a cost is written up as a cost ([Measurements](Measurements)).
- **A usage limit, a crash and a lost link are different stops.** At a usage limit the supervisor asks, moves or waits for the reset. After a crash it reopens the conversation after a countdown that grows each time, and stops reopening when Claude has crashed more than five times in 30 minutes (`LONGHAUL_MAX_REOPENS`, `LONGHAUL_REOPEN_WINDOW`). A lost Remote Control link is reconnected once Claude is idle and the network answers ([Account switching](Account-Switching)).
- **Integrations are candidates until measured.** CodeGraph and Trail-Code are detected, and their maps are built for you only when you ask; the build stays off by default until a benchmark shows a benefit ([Code index](Code-Index)). Model routing is measured before any is built.
- **The Advisor works inside Claude Code.** Anthropic's [advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool) is an API feature. Longhaul's [Advisor experiment](Advisor-Experiment) instead calls a read-only Claude Code subagent on a stronger model, in the same session and on the same account, with no new credential.
- **Fail open, except where it must not.** A hook that goes wrong lets the call run; the Advisor's check of a consultation denies what it cannot check ([Hooks](Hooks)).
- **Your own subscriptions, on your terms.** Account switching moves one person's conversation between that person's own subscriptions, asks first by default, and is off unless you turn it on. Read your subscriptions' [terms](https://www.anthropic.com/legal/consumer-terms) and decide for yourself.

## Scope

**In scope**

- A Claude Code plugin and a terminal command: the usage report, the guard, the checkpoint, the status line and its ledger.
- Measuring usage and context from what Claude Code writes, each number with its source.
- Structured checkpoints, and putting them back.
- Guiding code exploration: the guard's advice, the code-index note, an opt-in index build.
- Optional, switchable integrations: CodeGraph, Trail-Code, the Advisor experiment.
- Supervising a terminal session across your own subscriptions (advanced, opt-in).
- Benchmarks of usage and of the work's quality; the tests, CI and releases.

**Out of scope**

- A replacement for Claude Code, or a model of its own.
- A promise that every interruption can be resumed.
- Treating Claude Code's undocumented files as a stable interface: the supervisor reads them, is checked on named versions, and says when the running version has not been checked.
- Getting around a provider's terms, subscription limits or usage controls.
- Switching a model or an account without your consent and a visible trace.
- Cutting context to lower a number without checking that the work is still right.
- Depending on another project.

## Pages

| Page | What it covers |
|---|---|
| [Installation](Installation) | Requirements, the plugin, the terminal command and the status line, supported platforms |
| [Usage report](Usage-Report) | `inspect`, the status line, the ledger, and what each number means |
| [Context guard](Context-Guard) | The three rules, warn, block and off, and what blocking costs |
| [Checkpoints](Checkpoints) | Saving the state, putting it back, and what a checkpoint holds |
| [Measurements](Measurements) | The method, the runs so far, and what is measured next |
| [Hooks](Hooks) | The six hooks, what each does, and how to turn them off |
| [Code index](Code-Index) | CodeGraph and Trail-Code: detection, the opt-in build, what was measured |
| [Advisor experiment](Advisor-Experiment) | A stronger model's review at four decision points, off by default |
| [Account switching](Account-Switching) | Carrying a conversation across your own subscriptions (advanced, experimental) |
| [Privacy and security](Privacy-and-Security) | What is written where, and the reliability, compatibility and policy rules |
| [Architecture](Architecture) | How the parts fit together, and the optional integrations |
| [Commands](Commands) | Every `longhaul` command |
| [Limitations](Limitations) | What is not covered or not yet checked, the risks, and the open questions |
| [Roadmap](Roadmap) | Where each part of the plan stands, and the releases |

## References

- Claude Code: [costs](https://code.claude.com/docs/en/costs), [hooks](https://code.claude.com/docs/en/hooks), [plugins](https://code.claude.com/docs/en/plugins), [status line](https://code.claude.com/docs/en/statusline).
- Anthropic: [prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool), [consumer terms](https://www.anthropic.com/legal/consumer-terms), [usage policy](https://www.anthropic.com/legal/aup).
- Code indexes and routing: [CodeGraph](https://github.com/colbymchenry/codegraph), [Trail-Code](https://github.com/trailhq/Trail-Code), [autoswitch](https://github.com/ilyesarf/autoswitch) (a reference for model routing; Longhaul does not use it).
