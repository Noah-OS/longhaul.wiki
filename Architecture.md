## How it fits together

Fourteen hooks, one hooks module, three skills and `longhaul.py`, and a second plugin, `longhaul-advisor`, with the Advisor experiment's skill and agent. Every hook runs the plugin's own `longhaul.py` with `python3`; the module (`hooks/index.ts`: the display and auto-compact) runs inside Claude Code and only reads; what Longhaul keeps goes to `~/.longhaul`; `inspect` reads it back beside the conversation's transcripts.

```mermaid
flowchart LR
    subgraph session["Claude Code session"]
        calls["Read and Bash calls"]
        prompts["your prompts"]
        starts["start, compaction,<br/>clear, resume"]
        skill["the checkpoint skill"]
        agents["Agent, Task, SendMessage<br/>and Workflow calls"]
        turns["each turn's end"]
        refresh["status line refresh"]
        transcripts[("transcripts")]
    end

    subgraph code["longhaul.py"]
        guard["guard<br/>warn, block or off;<br/>the reminders"]
        filter["output filter<br/>shadow, lossless, on or off"]
        reminder["reminder"]
        accountcheck["account check"]
        restore["checkpoint<br/>puts the state back"]
        save["checkpoint save"]
        advisor["advisor check<br/>and Auto Model"]
        statusline["statusline"]
    end

    subgraph module["hooks module"]
        display["display"]
        autocompact["auto-compact"]
    end

    subgraph home["~/.longhaul"]
        records[("guard/")]
        filters[("filters/, outputs/")]
        checkpoints[("checkpoints/")]
        trace[("advisor/trace.jsonl")]
        ledger[("ledger.jsonl")]
        log[("longhaul.log")]
    end

    calls -- PreToolUse --> guard
    calls -- "PostToolUse on Bash" --> filter
    prompts -- UserPromptSubmit --> reminder
    prompts -- UserPromptSubmit --> accountcheck
    starts -- "SessionStart:<br/>startup, compact, clear" --> guard
    starts -- "SessionStart:<br/>compact, clear, resume" --> restore
    skill --> save
    agents -- "PreToolUse, PostToolUse" --> advisor
    refresh --> statusline
    turns --> display
    turns --> autocompact

    guard --> records
    filter --> filters
    guard -- read-backs --> filters
    reminder --> records
    restore -. reads .-> checkpoints
    save --> checkpoints
    advisor --> trace
    statusline --> ledger
    guard --> log
    reminder --> log
    accountcheck --> log
    advisor --> log
    save --> log
    log -. reads .-> display
    log -. reads .-> autocompact

    records --> report
    filters --> report
    trace --> report
    ledger --> report
    transcripts --> report
    report["inspect report"]
```

Every hook fails open but one: whatever goes wrong, the call runs. The one exception is the Advisor's check of a consultation, which denies what it cannot check; and the advisor itself refuses any brief the check did not admit. The account check refuses a prompt only by its answer, never by an error. [What the hooks do](Hooks) has each hook's matcher, duty and switch.

## The parts

| Part | In Longhaul | State |
|---|---|---|
| Command line | `longhaul`: `inspect`, `usage`, `status`, `doctor`, `statusline`, `setup`, `add`, `remove`, `clear`, `models`, `trial`, `vscode`, `update`, `uninstall`, `advisor`, `pipe` ([Commands](Commands)) | Ready |
| Core | `longhaul.py`: settings from `LONGHAUL_*` variables, records under `~/.longhaul` written whole and readable by you alone, one log | Ready |
| Usage report | `inspect`, the status line and its ledger, `usage` ([Usage report](Usage-Report)) | In the plugin |
| Display | The status entry and the pop-ups inside Claude Code, the VS Code panel included ([The Longhaul display](Usage-Report#the-longhaul-display)) | In the plugin |
| Context manager | The checkpoint skill and its `SessionStart` hook, the carry after `/clear`, the context reminder, auto-compact, the subagent reminder ([Checkpoints](Checkpoints)) | In the plugin, on |
| Exploration | The guard: three rules, warn, block or off; each flag logged and shown; the search count and the code-index note; a subagent's long wait; the output filter ([Context guard](Context-Guard)) | On, advice only; the filter in shadow |
| Subagent models | Auto Model: the guide, every pick logged, an optional cap ([Auto Model](Auto-Model)) | On, a guide |
| Setup and updates | `longhaul doctor` and `/longhaul:doctor`, the first-chat line, the daily release check, `longhaul update` ([Installation](Installation#check-the-setup)) | In the plugin and the terminal command |
| Trials | `longhaul trial`: checkpoint and models, on your own work ([Measurements](Measurements#trials-on-your-own-work)) | Built |
| Accounts | Reserved folders and the wrong-account stop, `longhaul vscode` ([Account switching](Account-Switching)) | The stop in the plugin; the rest in the terminal command |
| Session supervisor | `longhaul` with no command, `longhaul pipe`, the VS Code wrapper ([Account switching](Account-Switching)) | Advanced, experimental, off |
| Integrations | Below | On, off, or opt-in |

## Optional integrations

Each can be off, and Longhaul works the same without it.

| Integration | What it is for | State | What decides it |
|---|---|---|---|
| [CodeGraph](https://github.com/colbymchenry/codegraph) | A local symbol and call graph, with one MCP tool | Detected; the code-index note to the model; built for you by default where installed, `LONGHAUL_INDEX=off` turns it off | A benchmark over three task shapes decides whether the build stays on by default; the one question measured so far showed no saving, and a cost ([Code index](Code-Index)) |
| [Trail-Code](https://github.com/trailhq/Trail-Code) | A tree-sitter map, plus learnings saved for a team | Counted in `inspect`; built for you by default where installed, as for CodeGraph | As for CodeGraph; its init as Longhaul runs it has not been seen live |
| [Auto Model](Auto-Model) | Each subagent's model by how hard its job is: a guide to Claude, an optional cap | On as a guide since 0.2.5; `longhaul models off` turns it off | A models trial on real work, guided against unguided; no result yet |
| [Advisor experiment](Advisor-Experiment) | A stronger model's review at four decision points | Built, off: it takes a probe record, `longhaul advisor enable` and `LONGHAUL_ADVISOR=experiment` | Its value is unmeasured; a benchmark against runs without it is built and waits |
| Model routing by a program | A model chosen per task by a classifier ([autoswitch](https://github.com/ilyesarf/autoswitch) is a reference; Longhaul does not use it) | Not built: Auto Model lets Claude, which knows the task, pick instead | Built only if a measurement shows it would pay at the same quality |
