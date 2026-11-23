## See where your tokens go

- **Inside a session:** `/longhaul:inspect` shows the report for this conversation. `/longhaul:inspect <id>` shows another one.
- **In a terminal:** `longhaul inspect [ID|PATH] [--json]`. Give a conversation's id, a short id that only one conversation starts with, or the path of its transcript; with nothing, it reads the latest conversation the status line recorded (without the status line, give the id). `--json` prints one record per number, with its metric, value, unit, source and confidence, so runs can be compared.
- **The status line:** `longhaul statusline`, which `longhaul statusline install` sets in Claude Code's `settings.json` (see [Install](Installation)), shows the account and how much of its 5-hour and 7-day allowance is used, with the reset times, and since 0.3.3 ` · update 0.3.4` at its end while a newer Longhaul is out ([Updates](Installation#updates)). It also records each reading's context size, cache figures and API-price cost in a ledger that `inspect` reads.
- **The ledger:** `longhaul usage [--days N]` shows it per session and per account, each session named by its `--name` label, or by its project folder and short id, with each account's latest allowance reading first. Since 0.3.2 Codex's allowance comes after the accounts, read live from its newest chats ([Codex](Codex#from-the-terminal)).
- **In a Codex chat:** `$longhaul:inspect`, or `longhaul inspect --agent codex [ID|PATH]` in a terminal ([below](#a-codex-chats-report)).
- **Inside Claude Code, the VS Code panel included:** the [Longhaul display](#the-longhaul-display) shows the account, its allowance and the context size, and a pop-up for each thing Longhaul does.

The report is read from the conversation's transcript, its subagents' transcripts, the ledger, the guard's record, the output filter's log, the Advisor experiment's trace, and the memory and instruction files on disk. It holds: requests, main conversation and subagents, per model; tokens by kind, input, cache write, cache read and output, the API's own counts, in all and by model; the subagents by agent type and model, with their runs, requests, cache reads and API-price equivalent at Longhaul's price table, so you can see what ran where; the context's first, peak and last size, and every compaction; where the context cost more than its size ([below](#where-the-context-cost-more-than-its-size)); the cache hit ratio from the status line; the five largest tool outputs; calls and output characters per tool; the searches: how many and what share of calls, the longest run of them, the results over 5,000 characters, and whether a CodeGraph or Trail map was seen or called; files read again, and searches repeated, with no edit or compaction in between; what the guard warned about or blocked, and the subagent calls it advised on a long wait; how many subagents were told to finish and report back, and at what size (see [Long subagent runs](Checkpoints#long-subagent-runs)); the output filter's replay and log; each hook's times, since 0.3.2 ([below](#hook-times)); the Advisor's consultations, when there were any; tool and API errors. Numbers, model names, tool names and file paths only, never message text or tool output. Each heading names where its numbers came from and how sure they are: measured, counted, inferred, estimated, or replayed.

### In short

Since 0.3.22 the report starts, right under its Conversation line, with three lines of at most 100 columns, in tokens, from the numbers the sections below hold; nothing new is read for them:

1. What the conversation was: its requests (counted), and the main context's peak and its compactions (measured).
2. Where most of its tokens went: the largest kind's share (measured), and the tool with the most output (≈ characters / 4, estimated).
3. **Worth a look**: the one finding with the most tokens, and the section that holds it: a file read again, a read after a compaction, big search results, what the guard caught, the cache written again, or subagents that used more tokens than the main conversation. With none, it says nothing stands out. It names no saving and no cause the sections do not state.

```text
In short [transcript, from the sections below; ≈ marks tokens estimated as characters / 4]
  30 requests [counted]; context peak 129,002 tokens, compacted once: 412,000 -> 21,000 [measured]
  Cache reads: 97% of the tokens [measured]; the most tool output: Read, ≈41,375 tokens [estimated]
  Worth a look, Read again: /code/app/f1.py, 2 more times, ≈16,250 tokens [inferred]
```

A line too long drops its least telling parts first, then cuts a long tool name, never where it ran. `/longhaul:inspect` has Claude tell these lines in its own words, each number as given and with its source, then offer the section Worth a look names; a section, or the whole report, comes when you ask. `--json` ends with the picks, one record each: `summary_largest_kind_share`, `summary_top_tool_tokens` and `summary_finding_tokens`.

An excerpt of a real report, from the session that rewrote the README, early on (some lines left out, paths shortened). The guard's line is the old README, read whole:

```text
Tokens [transcript, measured: the API's own counts]
  Of the requests whose response is in the transcript. Claude Code also makes requests it
  does not write there, so its own totals can be higher.
                   input   cache write    cache read      output
  main                36       109,707     1,684,249      26,014
  subagents            0             0             0           0
  total               36       109,707     1,684,249      26,014
Context, main conversation [transcript, measured: input, cache write and cache read per request]
  first 43,280, peak 133,890, last 133,890 tokens
Largest tool outputs [transcript: characters counted; ≈ tokens estimated as characters / 4]
      51,896 chars   ≈12,974 tokens  Read README.md
      13,310 chars    ≈3,327 tokens  Read test_longhaul.py
Search [transcript, counted: Grep, Glob, and Bash grep, rg, ag, find, fd]
  3 searches, 10% of calls, 7,710 chars
Guard [longhaul guard, counted: calls it warned about or blocked]
  whole read of a big file: 1 (51,108 bytes)
```

And the status line, as `longhaul statusline` prints it for a sample reading. Since 0.3.16 it is the same line as the VS Code panel's status entry: the account first, at most one event, the 5-hour and week use (a reset time only from 70%, or at a limit), the context size, and `update` last. Words carry the state, never colour alone:

```text
work · 5h 91% (14:00) · wk 17% · ctx 88k
```

A time today shows the hour, one within six days its weekday too, and one further away its date, such as `24 Nov 06:29`. Before 0.3.2 such a time showed a weekday that could be any week's. A time that cannot be shown is `?`.

### Where the context cost more than its size

A context's size is not its cost: the prompt cache makes a token read again cheap and a token written again dear. Since 0.3.0 the report has these sections. The two output-filter sections appear only when there is something to show; the others say `none`:

| Section | What it shows |
|---|---|
| Input cost after caching | The input's cost against its uncached price, at the API's price ratios: a cache read 0.1, a cache write 1.25 for 5 minutes or 2 for an hour, uncached input 1. Measured counts. |
| Cache written again | A request that read less from the cache than the request before it left there, and wrote it again, with no compaction between, by cause: a tool call that outlasted the cache's lifetime, idle time past it with no message, a message after it, or a changed prefix. A prefix of 4,096 tokens or less is not counted. Inferred. |
| Large cache writes | Requests after the first in their context that wrote more than 10,000 tokens and a quarter of the context; the rebuilds above are among them. Inferred. |
| Read again after a compaction | Files the same context had read before the compaction, read again after it, by `Read` or by `cat`, `head`, `tail`, `nl` or `sed` in Bash. Inferred; other reads through Bash are not seen. |
| Added by hooks | The text hooks put into the context, by event, in characters and estimated tokens; whose hook it was is not recorded. Counted. |
| Memory and instructions | The MEMORY.md and CLAUDE.md files Claude Code loads at a session's start, their size as they are on disk now, and the paths they name that are gone. Counted. |
| Output filter | This chat's Bash output replayed through the [output filter](Context-Guard#the-output-filter)'s two levels as they stand now: what `lossless` and `on` would cut, and, for `on`, after how many of the outputs it cut Claude's next three calls used a word only the cut lines held. Replayed, at no cost, whatever `LONGHAUL_FILTERS` is. |
| Output filter log | What the filter's hook did, or in shadow would have done, by mode: the outputs, the characters cut, the outputs read back, the outputs left whole because the store was full, and the hook's own time. Counted. |

### Hook times

Since 0.3.2 the report has a Hook times section ([The hook budget](Hooks#the-hook-budget)): every hook's runs in this chat and its subagents, by event and by where the hook is configured now (your settings, the project's, a plugin by its name, Longhaul's own by its tag such as `longhaul guard`, or `not configured now` for a run no hook here matches). Each row gives the runs, the median and the longest time, and the runs that timed out or were cancelled. One of Longhaul's own whose median is over 100 ms, once three runs are timed, is marked. The times are what Claude Code recorded: a hook's run when it printed something or was stopped, and each Stop hook's. Measured. With no run timed there is no section.

### A Codex chat's report

`longhaul inspect --agent codex [ID|PATH] [--json]` reads a Codex chat's rollout, under `CODEX_HOME/sessions`, and its sub-agents' rollouts (the ones that name it as their parent). Give the chat's id, the start of one, or the rollout's path; with nothing, the newest. `$longhaul:inspect` runs it in Codex for the chat it is typed in. Its first line names the chat, Codex's version, where it was started (`cli`, `vscode`, `exec`) and how many sub-agent rollouts it read. Each heading names its source and how sure it is, as for Claude Code, and `--json` gives one record per number:

| Section | What it shows |
|---|---|
| Requests | One per model response, main chat and sub-agents, by model; the turns; the items Codex finished. Counted. |
| Tokens, and Tokens by model | Codex's own counts per response: new input (input less what was read from the cache), cache read, cache write, output, and the reasoning inside the output; main, sub-agents and total, then by model. Measured. |
| Context, main chat | The first, peak and last size, of the model's window, and each compaction's size before and after. Measured. |
| Largest tool outputs, and Tool calls | The five largest outputs, and the calls and output characters per tool. Counted; tokens estimated as characters / 4. |
| Search and reads | The searches, reads and file listings in shell commands, from Codex's own parse of each command. Reads inside a code cell are not recorded in the rollout, and the report says so. Counted. |
| Read again | Files read again with no edit or compaction in between. Inferred; files changed through the shell are not seen. |
| Allowance | The last rate-limits reading: each window's use and reset, the plan, and a limit reached. Measured. |
| Guard | What Longhaul's [guard](Context-Guard#in-codex) warned about or blocked in this chat: a file read again unchanged, a `cat` or `nl` of a big file, each with its bytes. With no record, why: the hook was off, or saw no read by `cat`, `nl`, `head`, `tail` or `sed`. Counted. |
| Output filter log | What the [filter](Context-Guard#the-output-filter), in shadow, would have cut: the outputs, and the characters `lossless` and `on` would cut; the hook's own time. Shown when it logged something. Counted. |
| Failures | Tool errors, record types not known here, and lines that could not be read. Counted. |

Numbers, model names, tool names and file paths only: never a message, the reasoning, a command (only its program), a tool's output or a compaction's summary. A rollout Codex compressed, a week after it was written, is read on Python 3.14 and later, and counted elsewhere ([Codex](Codex#what-it-reads-of-codex-and-writes)).

## The Longhaul display

VS Code's Claude panel shows no status line and no hook message, so until 0.2.3 nothing Longhaul did was visible there. The display is a small module the plugin loads beside its hooks (`hooks/display.ts`). It works in the terminal and in the panel.

**A status entry**, refreshed after each turn: the account the chat runs on (its name in `accounts.json`, by the chat's `CLAUDE_CONFIG_DIR`, else `default sign-in`), its 5-hour and weekly allowance when a fresh reading exists, and the context size, the live window as Claude Code's own status line has it:

```text
work · 5h 62% · wk 71% · ctx 180k
```

The allowance comes from the readings the status line keeps (the VS Code wrapper and `longhaul pipe` keep them too); without one, the entry shows the account and the context alone. One event at most follows the account (since 0.3.16, in the terminal's status line too): `personal at limit · move to work? /accounts` while this chat's question at a usage limit waits, `personal at limit · carries on 14:01 on work` while a carry-on waits ([At a limit in the VS Code panel](Account-Switching#at-a-limit-in-the-vs-code-panel)), `personal at limit until 14:00 · stopped · /accounts` after a No, `work (moved from personal 11:52)` for an hour after a move, `personal · → work after this turn` while a choice waits, and `personal · message stopped: ~/clients is work's · /accounts` after a folder rule stopped a message. `update 0.3.4` comes last while a newer Longhaul is out.

**A pop-up for each event** of this chat:

- a checkpoint saved, and a checkpoint brought back after `/clear`;
- a checkpoint put back that is six hours old or more, with its age;
- the context reminder, and auto-compact's compaction;
- each read the guard flagged in this chat, advised on or refused (a subagent's flags show nothing: the main chat did not make that read);
- a prompt refused because the folder is kept for another account;
- a move to another account at a usage limit, in the VS Code panel, and a question at a limit waiting in `/accounts`;
- a turn stopped at a rate or usage limit, on a failed sign-in, on a billing error or with the account on hold, and a wait at a usage limit that needs you (press Enter, or send a message once it resets);
- a code map starting to build;
- a newer Longhaul out, or installed but not loaded in this chat;
- the first chat's setup line after an install or an update.

**It only reads.** The display reads `~/.longhaul` (`accounts.json`, `usage/`, `release.json`, and the new lines of `longhaul.log`, at most 64 KB a turn), the plugin's own manifest, and this chat's question and carry-on as the accounts screen last found them, and sends nothing anywhere. Any failure shows nothing.

## What each number means

Several numbers look alike and are not the same. Longhaul keeps them apart and says where each comes from.

| Term | What it is | Where Longhaul shows it | How sure |
|---|---|---|---|
| Context | What the model has in front of it at one request: input, cache write and cache read | `inspect`: the first, peak and last size; the ledger keeps the status line's reading; the display shows the live window | Measured, per request, from the transcript |
| Token usage | Input, cache write, cache read and output tokens, as the API counts them | `inspect`, by kind and by model, main conversation and subagents apart; the subagents also by agent type | Measured; Claude Code also makes requests it does not write down, so its own totals can be higher |
| Cache | How much of the prompt was read from the cache | `inspect`'s cache hit ratio | As the status line reports it, once the status line is set |
| Subscription allowance | How much of the 5-hour and 7-day allowance is used, and when each resets | The status line, `longhaul usage` | As Claude Code reports it; it is not API billing |
| API-price cost | What the work would cost at API prices | The ledger, `longhaul usage`; `inspect`'s subagent table and `longhaul trial report`, at Longhaul's price table | A measure of size, not money spent; the price table is fitted to Claude Code's own estimates |
| Tool output size | The characters a tool returned | `inspect`: the five largest outputs, and the total per tool | Counted; tokens estimated as characters / 4 |
| Task efficiency | The work it took to reach a correct result: requests, repeated reads and searches, errors | `inspect`; [Measurements](Measurements) adds a quality score by hand | Counted; the quality judged per run |
