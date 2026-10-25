## See where your tokens go

- **Inside a session:** `/longhaul:inspect` shows the report for this conversation. `/longhaul:inspect <id>` shows another one.
- **In a terminal:** `longhaul inspect [ID|PATH] [--json]`. Give a conversation's id, a short id that only one conversation starts with, or the path of its transcript; with nothing, it reads the latest conversation the status line recorded (without the status line, give the id). `--json` prints one record per number, with its metric, value, unit, source and confidence, so runs can be compared.
- **The status line:** `longhaul statusline`, which you set in your own `~/.claude/settings.json` (see [Install](Installation)), shows the account and how much of its 5-hour and 7-day allowance is used, with the reset times. It also records each reading's context size, cache figures and API-price cost in a ledger that `inspect` reads.
- **The ledger:** `longhaul usage [--days N]` shows it per session and per account, each session named by its `--name` label, or by its project folder and short id, with each account's latest allowance reading first.
- **Inside Claude Code, the VS Code panel included:** the [Longhaul display](#the-longhaul-display) shows the account, its allowance and the context size, and a pop-up for each thing Longhaul does.

The report is read from the conversation's transcript, its subagents' transcripts, the ledger, the guard's record and the Advisor experiment's trace. It holds: requests, main conversation and subagents, per model; tokens by kind, input, cache write, cache read and output, the API's own counts, in all and by model; the subagents by agent type and model, with their runs, requests, cache reads and API-price equivalent at Longhaul's price table, so you can see what ran where; the context's first, peak and last size, and every compaction; the cache hit ratio from the status line; the five largest tool outputs; calls and output characters per tool; the searches: how many and what share of calls, the longest run of them, the results over 5,000 characters, and whether a CodeGraph or Trail map was seen or called; files read again, and searches repeated, with no edit or compaction in between; what the guard warned about or blocked; how many subagents were told to finish and report back, and at what size (see [Long subagent runs](Checkpoints#long-subagent-runs)); the Advisor's consultations, when there were any; tool and API errors. Numbers, model names, tool names and file paths only, never message text or tool output. Each heading names where its numbers came from and how sure they are: measured, counted, inferred or estimated.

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

And the status line, as `longhaul statusline` prints it for a sample reading (the account in bold, each figure green under 70%, yellow from 70% and red from 90%):

```text
main · 5h 42% (resets 15:43) · week 17% (resets Tue 04:50)
```

## The Longhaul display

VS Code's Claude panel shows no status line and no hook message, so until 0.2.3 nothing Longhaul did was visible there. The display is a small module the plugin loads beside its hooks (`hooks/display.ts`). It works in the terminal and in the panel.

**A status entry**, refreshed after each turn: the account the chat runs on (its name in `accounts.json`, by the chat's `CLAUDE_CONFIG_DIR`, else `main`), its 5-hour and weekly allowance when a fresh reading exists, and the context size, the live window as Claude Code's own status line has it:

```text
work · 5h 62% · week 71% · context 180k
```

The allowance comes from the readings the status line keeps (the VS Code wrapper and `longhaul pipe` keep them too); without one, the entry shows the account and the context alone.

**A pop-up for each event** of this chat:

- a checkpoint saved, and a checkpoint brought back after `/clear`;
- a checkpoint put back that is six hours old or more, with its age;
- the context reminder, and auto-compact's compaction;
- each read the guard flagged in this chat, advised on or refused (a subagent's flags show nothing: the main chat did not make that read);
- a prompt refused because the folder is kept for another account;
- a move to another account at a usage limit, in the VS Code panel;
- a turn stopped at a rate or usage limit, on a failed sign-in, on a billing error or with the account on hold, and a wait at a usage limit that needs you (press Enter, or send a message once it resets);
- a code map starting to build;
- a newer Longhaul out, or installed but not loaded in this chat;
- the first chat's setup line after an install or an update.

**It only reads.** The display reads `~/.longhaul` (`accounts.json`, `usage/`, and the new lines of `longhaul.log`, at most 64 KB a turn) and sends nothing anywhere. Any failure shows nothing.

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
