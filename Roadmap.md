Where each part of the plan stands. Dates and version numbers are not promised.

| Phase | What it covers | State |
|---|---|---|
| Discovery | The repository mapped, the tests run, and the names and paths that do not belong in a public tool taken out | **Done** |
| Independence and reliability | A product of its own; the supervisor's states, reopening with a growing countdown, a lock per conversation | **Done** in 0.1.0; checks end to end on real sessions are next |
| Usage observability | `inspect`, the status line and its ledger, `usage`, each number with its source; the display inside Claude Code | **Done** in 0.1.0; search counts and tokens by model in 0.2.0, the display in 0.2.3, subagents by type and model in 0.2.5, where the context cost more than its size in 0.3.0, the hook times in 0.3.2 |
| Checkpoints | The checkpoint skill and its hook; the carry after `/clear`; the context reminder; auto-compact; the subagent reminder | **Done:** the checkpoint in 0.1.0, the carry and the reminder in 0.2.0, auto-compact in 0.2.4, the subagent reminder in 0.2.7, Checkpoint 2 (your words, facts, what failed, the working set) in 0.3.0; a checkpoint trial waits |
| Exploration | The guard's three rules, warn by default, each flag logged and shown; advice for a subagent's long wait; the output filter | **Done** in 0.1.0, shown since 0.2.4; the wait advice and the output filter, in shadow, in 0.3.0. The guard's default and the filter's level wait on a week of real use |
| Code index | CodeGraph and Trail-Code detection, the code-index note, the build, the local exclude | **On by default** since 0.2.2; a benchmark over three task shapes is planned |
| Subagent models | Auto Model: a guide to Claude, every pick logged, an optional cap | **On as a guide** since 0.2.5; a models trial measures it |
| Setup and updates | `longhaul doctor`, the first-chat line, the release notice, `longhaul update`; setup from a chat; the hook budget | **Done** in 0.2.4; `/longhaul:manage` and the doctor's Hooks line in 0.3.2 |
| Accounts | Reserved folders, the wrong-account stop, `longhaul vscode`, one window per conversation; asking first | **Done** in 0.2.1 to 0.2.6; `longhaul allow`, `longhaul switch` and the terminal's question in a kept folder in 0.3.2. A card in the VS Code panel that asks is planned |
| Codex | The checkpoint, the reminders, the guard, the filter in shadow, Auto Model's log, `inspect --agent codex`, `usage`, the doctor's Codex line ([Codex](Codex)) | **Built** in 0.3.2 (the Codex plan's Phases 1 to 4); accounts in Codex, the Advisor there and a Codex model ladder come later |
| Advisor | A stronger model's review at four decision points | **Built** in 0.2.0, off; its benchmark waits |
| Release | The plugin and its marketplace, CI on macOS and Linux, a clean public history | **0.3.2 released** |
| Later | Splitting the code into a package; a full security audit | **Planned** |

## Releases

**The latest is 0.3.2.** [All releases](https://github.com/Noah-OS/longhaul/releases) &nbsp;·&nbsp; [Changelog](https://github.com/Noah-OS/longhaul/blob/main/CHANGELOG.md)

| Version | What it holds |
|---|---|
| [**0.3.2**](https://github.com/Noah-OS/longhaul/releases/tag/v0.3.2)<br><sub>2026-10-30</sub> | Longhaul in Codex: the checkpoint, the reminder, the guard, the filter in shadow, Auto Model's log and `inspect --agent codex`. Setup from a chat (`/longhaul:manage`), `longhaul switch` and `longhaul allow`; the hook budget; a chat open twice no longer misleads the VS Code panel. |
| [**0.3.1**](https://github.com/Noah-OS/longhaul/releases/tag/v0.3.1)<br><sub>2026-10-27</sub> | Two small fixes: `longhaul setup` names `longhaul statusline install`, and the README gives the VS Code panel's install. |
| [**0.3.0**](https://github.com/Noah-OS/longhaul/releases/tag/v0.3.0)<br><sub>2026-10-27</sub> | The token layer. The output filter, in shadow: it logs what it would cut from `Bash` output, and with `LONGHAUL_FILTERS` it can cut it. Checkpoint 2: your words, the facts found, what failed and the working set, up to 16,000 bytes (`schema_version` 2). `inspect` shows where the context cost more than its size. Advice for a subagent whose call could outlast its 5-minute cache. A new chapter, so 0.3: a 0.2 Longhaul does not put a version 2 checkpoint back. |
| [**0.2.9**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.9)<br><sub>2026-10-27</sub> | The terminal command without a git clone (`longhaul setup` writes a launcher that runs the newest installed Longhaul). `longhaul statusline install` and `uninstall`; `longhaul uninstall --dry-run`. A log line for each compaction and a Compact instructions block from the doctor. The Advisor in its own plugin, `longhaul-advisor`. The context reminder fires again after every compaction. |
| [**0.2.8**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.8)<br><sub>2026-10-27</sub> | Claude Code's own word when a turn stops (StopFailure, the usage-limit notification) or a chat ends (SessionEnd's reason). The model guide names Fable for a few jobs, and a step up after two failures. `--account` at its limit says so. |
| [**0.2.7**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.7)<br><sub>2026-10-26</sub> | A subagent whose own context passes `LONGHAUL_SUBAGENT_AT` (150,000 tokens) is told to finish its step and report back; its count starts again after its own compaction. |
| [**0.2.6**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.6)<br><sub>2026-10-25</sub> | The VS Code panel refuses a chat a terminal runs. The reminder asks for the save before the turn ends too. A pick is logged `(guided)` only where the guide was given. The doctor names a terminal chat's own conversation (`longhaul -r ID`). |
| [**0.2.5**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.5)<br><sub>2026-10-25</sub> | Auto Model picks by the task: a guide to Claude, every pick logged, an optional cap, `guide` the default mode. `inspect` shows subagents by agent type and model. The reload line at a compaction, a clear and a resume; an old checkpoint said to you; auto-compact after a reload. |
| [**0.2.4**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.4)<br><sub>2026-10-25</sub> | `longhaul doctor` and `/longhaul:doctor`; word of a newer Longhaul and `longhaul update`; auto-compact after a reminder's save; the wrong-account stop; the guard's log lines and pop-ups; the map folder in the local exclude; trials count long chats; the reminder's count starts again after a compaction. |
| [**0.2.3**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.3)<br><sub>2026-10-24</sub> | The Longhaul display: a status entry and pop-ups inside Claude Code, the VS Code panel included. |
| [**0.2.2**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.2)<br><sub>2026-10-23</sub> | The code index on by default; Auto Model's table of agent type to model, and a models trial. |
| [**0.2.1**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.1)<br><sub>2026-10-23</sub> | A guided `longhaul add`; `longhaul vscode`; folders reserved for the accounts that name them; `longhaul status` says where each account may be used. |
| [**0.2.0**](https://github.com/Noah-OS/longhaul/releases/tag/v0.2.0)<br><sub>2026-10-23</sub> | Tokens by model; the context reminder; the checkpoint carried after `/clear`; the checkpoint trial; search counts and the code-index note, the opt-in build; accounts restricted to repositories; the Advisor experiment, off. |
| [**0.1.0**](https://github.com/Noah-OS/longhaul/releases/tag/v0.1.0)<br><sub>2026-10-21</sub> | The first release: `inspect` and `/longhaul:inspect`; the status line and the ledger; the guard, warn by default; the checkpoint; the plugin with its own marketplace; and the supervisor across your own subscriptions, opt-in. |

**What comes next:** a week of real use counted by `inspect`, which decides the guard's default and the output filter's level; the models and checkpoint trials on real work; a code-index benchmark over three task shapes; the Advisor's benchmark. See [Measurements](Measurements).

**Planned, not built:**

- **The VS Code panel asks first.** A card in the panel's chat, like a tool's approval card, before a move at a limit, before an early move, and before a prompt in a kept folder goes out on another account: Allow does it, Deny keeps the chat where it is, and no answer does nothing. Today the panel cannot ask: in `ask` it keeps the chat where it is.
- **Codex, later parts:** switching Codex's accounts at a limit, one Codex folder per account (a plan of its own); the Advisor in Codex; and a model ladder for Codex, so that Auto Model can guide and cap there once its logs give numbers.
