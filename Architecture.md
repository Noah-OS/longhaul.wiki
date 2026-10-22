## How it fits together

Six hooks, three skills, one agent and `longhaul.py`. Every hook runs the plugin's own `longhaul.py` with `python3`; what Longhaul keeps goes to `~/.longhaul`; `inspect` reads it back beside the conversation's transcripts.

```mermaid
flowchart LR
    subgraph session["Claude Code session"]
        calls["Read and Bash calls"]
        starts["start, compaction,<br/>clear, resume"]
        skill["the checkpoint skill"]
        agents["Agent, Task, SendMessage<br/>and Workflow calls"]
        refresh["status line refresh"]
        transcripts[("transcripts")]
    end

    subgraph code["longhaul.py"]
        guard["guard<br/>warn, block or off"]
        restore["checkpoint<br/>puts the state back"]
        save["checkpoint save"]
        advisor["advisor hooks<br/>off unless enabled"]
        statusline["statusline"]
    end

    subgraph home["~/.longhaul"]
        records[("guard/")]
        checkpoints[("checkpoints/")]
        trace[("advisor/trace.jsonl")]
        ledger[("ledger.jsonl")]
    end

    calls -- PreToolUse --> guard
    starts -- "SessionStart:<br/>startup, compact, clear" --> guard
    starts -- "SessionStart:<br/>compact, clear, resume" --> restore
    skill --> save
    agents -- "PreToolUse, PostToolUse" --> advisor
    refresh --> statusline

    guard --> records
    restore -. reads .-> checkpoints
    save --> checkpoints
    advisor --> trace
    statusline --> ledger

    records --> report
    trace --> report
    ledger --> report
    transcripts --> report
    report["inspect report"]
```

Every hook fails open but one: whatever goes wrong, the call runs. The one exception is the Advisor's check of a consultation, which denies what it cannot check; and the advisor itself refuses any brief the check did not admit. [What the hooks do](Hooks) has each hook's matcher, duty and switch.

## The parts

| Part | In Longhaul | State |
|---|---|---|
| Command line | `longhaul`: `inspect`, `usage`, `status`, `statusline`, `setup`, `add`, `remove`, `clear`, `advisor`, `pipe` ([Commands](Commands)) | Ready |
| Core | `longhaul.py`: settings from `LONGHAUL_*` variables, records under `~/.longhaul` written whole and readable by you alone, one log | Ready |
| Usage report | `inspect`, the status line and its ledger, `usage` ([Usage report](Usage-Report)) | In the plugin |
| Context manager | The checkpoint skill and its `SessionStart` hook ([Checkpoints](Checkpoints)) | In the plugin |
| Exploration | The guard: three rules, warn, block or off; the search count and the code-index note ([Context guard](Context-Guard)) | On, advice only |
| Session supervisor | `longhaul` with no command, `longhaul pipe`, the VS Code wrapper ([Account switching](Account-Switching)) | Advanced, experimental, off |
| Integrations | Below | Opt-in, off, or not built |

## Optional integrations

Each can be off, and Longhaul works the same without it.

| Integration | What it is for | State | What decides it |
|---|---|---|---|
| [CodeGraph](https://github.com/colbymchenry/codegraph) | A local symbol and call graph, with one MCP tool | Detected; the code-index note to the model; built for you with `LONGHAUL_INDEX=on` | Off by default until a benchmark over three task shapes shows a benefit; the one question measured so far showed no saving, and a cost ([Code index](Code-Index)) |
| [Trail-Code](https://github.com/trailhq/Trail-Code) | A tree-sitter map, plus learnings saved for a team | Counted in `inspect`; built for you with `LONGHAUL_INDEX=on` | As for CodeGraph; its init as Longhaul runs it has not been seen live |
| [Advisor experiment](Advisor-Experiment) | A stronger model's review at four decision points | Built, off: it takes a probe record, `longhaul advisor enable` and `LONGHAUL_ADVISOR=experiment` | Its value is unmeasured; a benchmark against runs without it is built and waits |
| Model routing | A model chosen per task ([autoswitch](https://github.com/ilyesarf/autoswitch) is a reference; Longhaul does not use it) | Not built | Measured first, and built only if it would pay at the same quality |
