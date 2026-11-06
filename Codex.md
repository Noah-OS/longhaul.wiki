## Longhaul in Codex

Since 0.3.2 Longhaul runs in OpenAI's Codex too, from the same repository and the same `longhaul.py`. Codex reads its own manifest, `.codex-plugin/plugin.json`, which names its own hooks file, `hooks/codex-hooks.json`, and its own skills, `codex-skills/`; it never loads Claude Code's hooks or skills. What Longhaul keeps of a Codex chat goes to the same `~/.longhaul`, each record keyed `codex-<id>` by the chat's thread id, so no record of a Codex chat can be a Claude Code session's. The README's [Codex step](https://github.com/Noah-OS/longhaul#6-codex) is the short version.

## Install

In a terminal:

```
codex plugin marketplace add Noah-OS/longhaul
codex plugin add longhaul@longhaul
```

Codex takes Longhaul's `.claude-plugin/marketplace.json` as the marketplace. Then start `codex`, open `/hooks` and trust Longhaul's hooks: until you do, none of them runs. Codex trusts a hook by a hash of how it is declared. Newer Codex versions (0.165 and later) also pin the plugin's installed files, so they ask for trust again after each update. `longhaul doctor` counts how many of Longhaul's eight hooks are trusted ([below](#the-doctors-codex-line)).

A plugin runs code with your privileges. Before you install it, read `.codex-plugin/plugin.json`, `hooks/codex-hooks.json`, `hooks/codex_hook.py`, the three `codex-skills/*/SKILL.md`, `bin/longhaul` and `longhaul.py`. [Hooks in Codex](Hooks#hooks-in-codex) lists each hook.

In a Codex chat, `$longhaul:checkpoint`, `$longhaul:inspect` and `$longhaul:doctor` run the plugin's own copy. In a terminal, `longhaul ...` needs the terminal command ([Installation](Installation#install)).

## What runs in Codex

**The checkpoint.** `$longhaul:checkpoint` has Codex write the same twelve-key state as on Claude Code ([What a checkpoint holds](Checkpoints#what-a-checkpoint-holds)) and save it with `bin/longhaul checkpoint save --agent codex`, the JSON on stdin, no file written first. The chat's id comes from `CODEX_THREAD_ID`, which Codex sets in each command it runs. The checkpoint comes back after a compaction, a resume or a clear, with its age and which of its files changed since, up to about 9,000 characters (the hook's `additionalContextLimit` is 4,000 tokens). After a clear, the newest checkpoint saved in the same folder within 6 hours is carried over once, as after `/clear` in Claude Code. A Codex chat's checkpoint never comes back in a Claude Code session, nor the other way: in one folder they are two pieces of work. Only the main chat saves one.

**The save and Codex's sandbox.** The save writes under `~/.longhaul/checkpoints/`, outside the project. Codex's usual sandbox lets the model write only in the project, so each save asks once, and the skill runs the same command again with escalated permissions. To save without asking, add Longhaul's folder to `writable_roots` under `[sandbox_workspace_write]` in Codex's `config.toml`; `longhaul doctor` prints the exact line. Longhaul never writes `config.toml`. With Codex's sandbox off (`sandbox_mode = "danger-full-access"`), nothing asks.

**The context reminder.** When the chat's context passes 200,000 tokens (`LONGHAUL_CHECKPOINT_AT`), and again at each further multiple, you see one line, as a Codex warning, and the model is asked to save a checkpoint at its next natural stopping point and tell you in one line:

```text
Longhaul: this chat's context is about <n>k tokens, and every request carries all of it again. To shrink it without losing the thread: $longhaul:checkpoint, then /compact. The checkpoint comes back.
```

The size is read from the chat's own rollout, the last `token_count` Codex wrote, so no hook runs on each model request. It reaches the model on your prompts and before its shell commands. The count starts again at each compaction. Longhaul starts no compaction in Codex: Codex compacts by itself at 90% of the model's context window (about 245k tokens on today's 272k-token models), or at `model_auto_compact_token_limit` when that is lower. The doctor says where, beside the reminder's point.

**A long sub-agent run.** A sub-agent whose own context passes 150,000 tokens (`LONGHAUL_SUBAGENT_AT`) is told, at its next shell command, to finish its step and report back what it has done and what is left, as on Claude Code ([Long subagent runs](Checkpoints#long-subagent-runs)).

**The guard, on shell reads.** Codex has no Read tool: it reads files through the shell. Before each shell command the guard looks at each step joined by `&&`, `||`, `;` or a new line, after a `cd` among them, and the files that `cat`, `nl`, `head`, `tail` or `sed` print. A step with a pipe, a redirection or a subshell is left alone, and so is a heredoc's body. Two rules apply: a whole `cat` or `nl` of a file over 20,000 bytes, and a file read in full again that has not changed. `head`, `tail` and `sed` print a part, so they are never flagged. Warn is the default, `LONGHAUL_GUARD=block` denies, and `off` stops it. Each read it flags is a log line, and you see it as a Codex warning:

```text
Longhaul: told Codex README.md is 51 KB; reading only the part it needs keeps the context small.
```

In Codex the guard counts no searches and sends no search nudge, and it gives no advice on a sub-agent's long wait, which is about Claude's prompt cache ([Context guard](Context-Guard#in-codex)).

**The output filter, in shadow.** Off by default since 0.3.8. With `LONGHAUL_FILTERS` naming a mode, after a shell command with 1,500 characters of output or more, the filter logs what `lossless` and `on` would cut, and changes nothing. Its log is `~/.longhaul/filters/codex-<id>.jsonl`, and `inspect --agent codex` shows it.

**Auto Model's log.** Before each `spawn_agent` call, one line in `~/.longhaul/longhaul.log` names the agent type (Codex's `default` when none is named), the model, the reasoning effort, and whether the call forks the chat:

```text
models: reviewer picked <model> (its call) in codex-1a2b3c4d, effort high
models: default on <model> (inherited) in codex-1a2b3c4d, effort inherited, fork
```

`(inherited)` is the spawner's model, which a sub-agent spawned with none starts on. A sub-agent's own spawn is marked `(a sub-agent)` after the chat's id. The call is never changed: Codex gets no guide, and no cap or table applies, since those name Claude's models ([Auto Model](Auto-Model#in-codex)). `longhaul models off` stops the log.

**The code index.** At a new chat's start, where the project has a CodeGraph index (`.codegraph/`) and `codegraph` is on PATH (by PATH's absolute entries, never a copy inside the project), Codex is told in one note to run `codegraph explore "<question>"` for a symbol, its callers or how code connects, and to keep `grep` and `rg` for plain text. The MCP tool is not named: Codex has it only when its own config adds the server. Where `codegraph` or `trail` is installed and the repository has no map, the startup hook builds one in the background, as on Claude Code, unless `LONGHAUL_INDEX=off` ([Code index](Code-Index)). A `codex exec` run builds none.

**Each compaction is one log line**, as on Claude Code, with `by=codex` ([Compactions](Checkpoints#compactions-and-compact-instructions)).

## What Codex does not get

- The status line, and the [display](Usage-Report#the-longhaul-display)'s status entry and pop-ups: Codex runs neither. Longhaul's lines to you come as Codex's warnings.
- Longhaul's own compaction ([auto-compact](Checkpoints#auto-compact)): Codex compacts by itself.
- The [Advisor experiment](Advisor-Experiment): Claude Code only for now.
- A sub-agent's model lowered: Auto Model only logs.
- Account switching, kept folders and the account check: none of Longhaul's account features runs in Codex.
- The first-chat setup line and word of a newer Longhaul, which are about Claude Code's plugin.
- `/longhaul:manage`: Codex's skills are the checkpoint, inspect and doctor.

## From the terminal

**`longhaul inspect --agent codex [ID|PATH] [--json]`** is one Codex chat's report, read from its rollout under `CODEX_HOME/sessions` (`~/.codex/sessions` unless `CODEX_HOME` says another folder) and its sub-agents' rollouts. Give the chat's id, the start of one only one rollout has, or the rollout's path; with nothing, it reads the newest. A rollout's path is read as Codex's even without `--agent`. `$longhaul:inspect` runs it for the chat it is typed in. The sections are on [Usage report](Usage-Report#a-codex-chats-report).

**`longhaul usage`** shows Codex's allowance after the Claude Code accounts: the last rate-limits reading in the newest five rollouts, read live each time, nothing kept. A sample (numbers made up):

```text
  codex 5h 12% (resets 15:43)   week 40% (resets Tue 04:50)   [read 3 min ago]
```

### The doctor's Codex line

`longhaul doctor` (and `$longhaul:doctor` in Codex) has a Codex line when a Codex folder is on this machine: `CODEX_HOME`, and also `~/.codex` when `CODEX_HOME` names another folder. For each folder it says:

- how many chats it holds, and how many are compressed;
- Codex's version, from `codex --version` (found through PATH's absolute entries only), else the version the newest chat wrote; it is not marked, as no Codex range is checked yet;
- from its `config.toml`: whether hooks are on (`[features] hooks`, on by Codex's default) and plugins not turned off; whether Longhaul's plugin is installed and enabled; how many of Longhaul's hooks are trusted, changed since you trusted them, not trusted yet, or turned off in `/hooks` (the doctor works out each hook's hash the way Codex does, from Longhaul's own hooks file); the MCP servers for the code index (a `codegraph` or `trail` in the name); and where Codex compacts, beside the reminder's point;
- whether Codex's sandbox lets a checkpoint save write `~/.longhaul`, and if not, the line to paste: `writable_roots = ["<the full path of ~/.longhaul>"]` under `[sandbox_workspace_write]`. Longhaul never writes `config.toml`.

A Codex without Longhaul's plugin is an unmarked line with the two install commands: a choice, not a fault. `config.toml` is read with Python's `tomllib`, so the `python3` on PATH must be 3.11 or later for these checks; on an older one the line says so. Compressed chats this Python cannot read are a ⚠ of their own (below). Some of its lines, from a folder whose hooks are not trusted yet:

```text
⚠ Codex: Longhaul reads Codex's chats for `inspect --agent codex` and `usage`, and runs in Codex through its plugin's hooks
    ✔ ~/.codex: hooks on ([features] hooks = true)
    ✔ ~/.codex: Longhaul's plugin installed and enabled (longhaul@longhaul)
    ⚠ ~/.codex: none of Longhaul's 8 hooks is trusted yet, so none runs
      ~/.codex: no MCP server for the code index; Longhaul tells Codex of a CodeGraph index by its command line (`codegraph explore`), which needs none
    Next: open /hooks in Codex and trust Longhaul's hooks: until then they do not run
```

## What it reads of Codex, and writes

- **It reads** the chats under `sessions/` (the rollouts), and of them only record types, numbers, model and tool names, and file paths: never a message, the reasoning, a command (only its program), an MCP call's arguments or result, a tool's output, or a compaction's summary. From `config.toml` it reads only the keys the doctor names, and shows only booleans, counts, plugin and server names and numbers: the file can hold secrets, such as an MCP server's environment. It runs `codex --version`. It never opens `auth.json`.
- **It writes** only under `~/.longhaul`, keyed `codex-<id>`: the guard's record, the checkpoint, the filter's log, and lines in `longhaul.log` ([Privacy and security](Privacy-and-Security)). It never writes Codex's `config.toml` or `AGENTS.md`.
- **Compressed chats.** Codex compresses a rollout a week after it was written (`.jsonl.zst`). Python 3.14's `compression.zstd` reads them; on an older Python they are counted, not read. The doctor says how many, `inspect` says when it could not look in them, and `usage` says when its only readings are there. Longhaul installs nothing.
- **`codex exec`** is Codex's unattended run: the startup hook builds no code index in it.
