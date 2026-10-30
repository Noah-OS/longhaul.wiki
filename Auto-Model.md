## Auto Model: each subagent's model by how hard its job is

On by default as a guide since 0.2.5; `longhaul models off` turns it off. Claude, which knows the task, picks each subagent's model. Longhaul gives it a short guide, logs every pick, and can cap the model. It reads no task text and makes no extra request. Whether it saves anything at the same quality is not yet measured: a [models trial](#measured-by-a-models-trial) does that.

Why it matters: a subagent on a larger model costs more for every request it makes, and subagents can be most of a conversation's cost. In one user's report, subagents on the largest model were more than half of the whole at API prices, and the same work would have cost less than half as much on a smaller model. `/longhaul:inspect` shows what ran where ([Usage report](Usage-Report)).

## The guide

At each start of the main conversation, at a compaction, a `/clear` and a resume, Longhaul adds this paragraph to the model's context:

```text
Longhaul: when you start a subagent (Agent or Task), set its `model` by how hard its job is: `haiku` for lookups, listing, reading and summarizing, and small mechanical edits; `sonnet` for ordinary implementation, tests, refactors in a few files and routine reviews; `opus` for design and architecture, hard or long debugging, security review, work across many files, or anything where a wrong answer is costly; `fable` only for a decision that is hard to undo, the review before a release, or a problem Opus has failed at twice: at most one Fable run per task, and say why. If a run's work fails its tests twice, start the next run one model higher, not again on the same one. When unsure, `sonnet`. Set it on every call.
```

Up to 0.2.7 the guide named `haiku`, `sonnet` and `opus` only. From 0.2.8 it names `fable` too, for those few jobs, and the step up after two failures. Longhaul itself still never raises a subagent's model, and a cap lowers a Fable call.

Claude then sets each subagent's model itself, on its `Agent` or `Task` call. Subagents are not given the guide. It comes with the startup hook and the checkpoint hook, whatever `LONGHAUL_GUARD` is, and its giving is one log line.

## Every pick logged

Each `Agent` or `Task` call of the main conversation is one line in `~/.longhaul/longhaul.log`, with the agent type, the model and where the model came from. Names and ids only, never the prompt or the description:

```text
models: implementer picked sonnet (guided) in 1a2b3c4d
models: code-reviewer on opus (its own) in 1a2b3c4d
models: general-purpose on opus (inherited) in 1a2b3c4d
```

- `(guided)`: the call named its model, in a conversation that was given the guide.
- `(its call)`: the call named its model where no guide was given, as in a models trial's unguided half. Before 0.2.6 such a call was logged `(guided)`.
- `(its own)`: the call named none, and the agent's definition (`.claude/agents/<type>.md` in the repository, then in `~/.claude`) did.
- `(inherited)`: nothing named one, so the subagent runs on `CLAUDE_CODE_SUBAGENT_MODEL`, else on the main conversation's model. A fork always runs on the main conversation's.

## The cap

`longhaul models cap MODEL` (one of `haiku`, `sonnet`, `opus`, `fable`) keeps every subagent at or below that model: where the guide is given, a call above the cap runs on the cap instead, and the change is one log line (`models: reviewer capped opus -> sonnet`). `longhaul models cap off` removes it; there is none by default. The cap, and the table below, are the only parts that change a call: the hook rewrites the call's `model`, every other field kept, and says why.

## The modes

| Mode | What it does | Set with |
|---|---|---|
| **guide** | The guide at each start, the cap where one is set, every pick logged. The table below is not applied. | the default; `longhaul models guide` |
| **on** | No guide and no cap. The table of agent type to model applies in every session, and only ever lowers a model. | `longhaul models on` |
| **trial** | The table applies only in a models trial's routed half. | `longhaul models trial` |
| **off** | Nothing: no guide, no cap, no table, no log line. | `longhaul models off` |

**The table**, from 0.2.2, for `on` and `trial`: `longhaul models TYPE MODEL` sets one row, MODEL one of `haiku`, `sonnet`, `opus`, `fable` or `keep`. The model a call would run on is its own, else its agent definition's, else `CLAUDE_CODE_SUBAGENT_MODEL`, else the main conversation's; the table's model is used when it is cheaper, and never to raise one.

While a models trial is on, the guide and the cap go to its routed half alone, in any mode but off.

`longhaul models`, with nothing after it, shows the mode, where the guide is given, the cap and the table. The settings are kept in `~/.longhaul/config.json`; `longhaul models` runs in a terminal, and `longhaul doctor` shows the mode and the cap in force.

**It never touches** an [Advisor](Advisor-Experiment) consultation, whose model the Advisor's check sets; a model Claude Code forces (`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`, under which a call's own model is ignored); or a model it cannot tell. A failure leaves the call as it was. It runs in the same `PreToolUse` hook as the Advisor's check ([Hooks](Hooks)), wherever the plugin's hooks run, the VS Code panel included.

**Not in scope:** the main conversation's own model. A hook cannot change it.

## Measured by a models trial

`longhaul trial start --kind models` splits your conversations at random into two halves for two weeks: "routed" gets the guide and the cap (and, in `trial` mode, the table), "usual" gets neither. Both keep the context reminder. Long chats begun before the start count from the start on. `longhaul trial report` gives, per half, the cost and the subagent requests by model, and a redo count: the same agent type started again within 10 minutes of a run that ended in an error or with no final answer, a sign that a smaller model was not enough. The rule for "saving shown" is the one on [Trials](Measurements#trials-on-your-own-work). No result is in yet.

## In Codex

Since 0.3.2 Auto Model logs Codex's sub-agents, and changes nothing ([Codex](Codex)). Before each `spawn_agent` call, a hook of its own, `longhaul models-hook`, writes one line: the agent type (Codex's `default` when none is named), the model the call names, or the spawner's when it names none, the reasoning effort, and whether the call forks the chat. A sub-agent's own spawn is marked `(a sub-agent)`. Names only, never the message or the task's name.

```text
models: reviewer picked <model> (its call) in codex-1a2b3c4d, effort high
models: default on <model> (inherited) in codex-1a2b3c4d, effort inherited, fork
```

Codex gets no guide at its starts, and no cap or table lowers a call: those name Claude's models, and a model ladder for Codex is not chosen yet ([Roadmap](Roadmap)). `longhaul models off` stops the log.
