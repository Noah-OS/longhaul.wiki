## The context guard

The guard runs before every `Read` and every `Bash` call (the hook is described on [Hooks](Hooks)) and catches three kinds of waste:

1. **Read again unchanged:** a file read in full that is already in the context and has not changed since (same size, modification time and change time).
2. **Whole read of a big file:** a `Read` of a file over 20,000 bytes (`LONGHAUL_GUARD_BIG`) with no `offset`, `limit` or `pages`. Images and PDFs are excepted.
3. **`cat` of a big file:** a bare `cat` of such a file. A `cat` with a pipe, a redirect or a chain is left alone: it is filtered, or it is a write.

| Mode | What happens | Set with |
|---|---|---|
| **warn** | The call runs, and the model gets the advice as context, naming the part to read instead. | the default |
| **block** | The call is denied with the same text and "Make the narrower call instead". | `LONGHAUL_GUARD=block` |
| **off** | Nothing. | `LONGHAUL_GUARD=off` |

What the model was told in the session that rewrote the README, when it read the old README whole (path shortened):

```text
longhaul guard (advice; the call went ahead): README.md is 51,108 bytes, and a whole Read puts all of it into the context. Read it with offset and limit, or grep -n for the part you need.
```

## What you see of it

The guard's advice is for the model alone. So that you can see it act, each read it flags is one line in `~/.longhaul/longhaul.log`, naming the file and, for a whole read, its size, never its content:

```text
guard: advised on a whole read of ~/project/README.md (51,108 bytes) in <session>
guard: advised on a repeat read of ~/project/app.py in <session>
```

In block mode the line says `refused`; a subagent's line ends `(a subagent)` and names the main session, never the agent. The [Longhaul display](Usage-Report#the-longhaul-display) turns this chat's lines into a pop-up, in the terminal and in the VS Code panel ("told Claude README.md is 51 KB; reading only the part it needs keeps the context small"). A subagent's flag shows no pop-up. `inspect` sums them by rule and in bytes.

**Blocking has a price.** A denied read is extra work: the model pages through the file in parts, and each request carries the growing context. On a measured task that needed whole files, block mode cost 3.5 times the baseline's prompt tokens and four times its requests (see [Measured](Measurements)). The model always has a way through, because a part read is never checked, so the guard is advice and accounting, not a fence.

A subagent is its own context, so its first read of a file is never a repeat of the main conversation's; after a compaction or a clear the guard forgets what was read and its search count. `inspect` shows what the guard caught, by rule and in bytes. In a project with a CodeGraph index (`.codegraph/` in the project folder or one above it) the guard also tells the model so, once at a new session's start and once more in any context whose count of Bash searches (`grep`, `rg`, `ag`, `find`, `fd`) reaches twenty; it counts searches and never denies one. It never installs a program; where CodeGraph or Trail-Code is installed and the repository has no map, the startup hook builds the map for you, unless `LONGHAUL_INDEX=off` (see [A code index, built for you](Code-Index)).

The guard's hook on `Read` and `Bash` also carries three things that are not the guard's: the [context reminder](Checkpoints#the-context-reminder), the [subagent reminder](Checkpoints#long-subagent-runs), and the count of the [output filter](#the-output-filter)'s saved outputs read back. And its startup hook gives [Auto Model's guide](Auto-Model). `LONGHAUL_GUARD=off` stops the three rules, the search count, the index note and the [wait advice](#a-subagents-long-wait), not those.

## A subagent's long wait

A subagent's prompt cache lasts 5 minutes. A request after a longer pause writes its whole context to the cache again, at a higher price than reading it. So when a subagent's `Bash` call could hold it longer than 270 seconds, the guard tells it to run the command with `run_in_background` and check back in steps under 4 minutes:

- a `timeout` over 270 seconds;
- or, with no timeout given and Claude Code's default timeout over 270 seconds (`BASH_DEFAULT_TIMEOUT_MS`), a `sleep` of 270 seconds or more, or a loop that sleeps.

It is advice, in block mode too: the call goes ahead. A call already in the background is not flagged, and neither is the main conversation's: on a subscription its cache lasts an hour. Each time is one log line naming the session, never the command (`guard: advised on a long wait in <session> (a subagent)`), and `inspect` counts them in its Guard section.

## The output filter

After each `Bash` call, a [`PostToolUse` hook](Hooks) can hand Claude a shorter output in the same shape. The command itself is never changed. `LONGHAUL_FILTERS` sets how far it goes:

| Level | What happens |
|---|---|
| **shadow** | Nothing changes; the hook logs, by size alone, what `lossless` and `on` would have cut. The default from 0.3.0 to 0.3.7. |
| **lossless** | Colour codes go; a progress line redrawn in place keeps its last state; three or more identical lines in a row become one, marked `[×n]`; grep's matches are grouped under each file's name; in a search's or a listing's output, a long folder every path starts with is said once. Nothing is lost. |
| **on** | The lossless steps, then: passed tests (pytest, jest, vitest, mocha, `npm test`, `go test`, `cargo test`), and install, build and download progress (pip, npm, pnpm, yarn and bun, cargo, go, docker, brew); and, past 12,000 characters, the middle of the output, keeping the first 7,000 and the last 2,000. |
| **off** | The default since 0.3.8. Nothing: the hook stops after a Python start, before loading Longhaul. |

Claude Code hands a hook's shorter output on since 2.1.310; on an older version the output stays whole.

**What `on` never loses.** Together, the lossy steps leave out 4,096 characters or more of an output, or nothing. Before they leave anything out, the whole output is saved to `~/.longhaul/outputs/<session>/<call>.txt`, readable by you alone. The store holds at most 200 MB: when it is full, nothing more is cut, and nothing is removed early to make room. A saved output older than 7 days is removed at the next save; after you leave `on`, the files stay until you remove `~/.longhaul/outputs`. One line in the output says how many lines are not shown, how many of them mention an error, a failure or a warning, and, when they are one run, the `sed -n` command that reads them, or else the saved file's path. When Claude reads a saved output back, the guard's hook counts it for each step that cut it. A step whose cuts were read back 30% of the time or more, after 10 cuts, stops cutting.

**What it leaves alone.** A file Claude asked to print (`cat`, `sed`, `head`, `tail`, `less`, `bat`, `xxd` and the like, through `sudo`, `xargs` or `bash -c` too); a diff (`git diff`, `git show`, `diff`, `delta`); an output in a format chosen on the command line (`--json`, `--format`, `--porcelain`, `jq`); a command in the background; an output under 1,500 characters; a command that reads a saved output. And every call while the hook of another output filter Longhaul knows is in Claude Code's settings, the user's or the project's: then that filter runs, and Longhaul steps aside.

**What it costs, and what it would save.** After a `Bash` call with 1,500 characters of output or more, the hook adds about 90 ms on a quiet Mac, in shadow too; most of it is Python's start and Longhaul's import, and the filtering itself took 7–34 ms. Shorter output costs a Python start alone. `/longhaul:inspect` replays a chat's Bash output through both levels at no cost, and shows what the hook logged ([Usage report](Usage-Report)). On the author's two largest chats, `lossless` would cut 0.6% of the Bash output and `on` about 1%. After about a fifth of the outputs `on` would have cut, Claude's next three calls used a word only the cut lines held. So `on` stays off by default, and shadow counted a week of real use first.

**The shadow week, and off by default** (since 0.3.8). The week ran from 2026-10-27 to 11-06, over 37,112 Bash outputs (93M characters) in every project. `lossless` would have cut 0.35% and `on` 1.24%; the 4 KB threshold was met 93 times, each by the head-and-tail cap. After 12.8% of `on`'s cuts, Claude's next calls used a word only the cut lines held, over the 10% the plan allowed. That saving is not worth a hook that loads Longhaul after 4 in 10 Bash calls, so the filter is off by default: the hook's prelude exits before loading Longhaul unless `LONGHAUL_FILTERS` names `shadow`, `lossless` or `on`.

## In Codex

Since 0.3.2 the guard and the output filter run in OpenAI's Codex too, through Codex's own hooks ([Codex](Codex)).

**The guard.** Codex has no `Read` tool, so the guard looks at the shell. Before each shell command it takes each step joined by `&&`, `||`, `;` or a new line, after a `cd` among them, and the files that `cat`, `nl`, `head`, `tail` or `sed` (not `sed -i`) print. A step with a pipe, a redirection or a subshell is left alone, and so is a heredoc's body. Of the three rules, two apply:

1. **Read again unchanged:** a file printed whole that the chat read in full before and that has not changed since.
2. **`cat` or `nl` of a big file:** a whole `cat` or `nl` of a file over 20,000 bytes (`LONGHAUL_GUARD_BIG`). The note names a part to read instead: `head`, `sed -n` with a range, or `grep -n`.

`head`, `tail` and `sed` print a part, so they are never flagged. Warn, block and off work as on Claude Code. Each read it flags is a log line, and, since Codex runs no display, the main chat's flags come to you as Codex warnings ("Longhaul: told Codex README.md is 51 KB; reading only the part it needs keeps the context small."). In Codex the guard counts no searches and sends no search nudge, and gives no advice on a sub-agent's long wait: that is about Claude's prompt cache, and a Codex shell call has no timeout or background flag. A relative path needs the hook's folder: Codex can run a command in another folder, and its hook input does not say which.

**The output filter** runs in shadow in Codex whenever `LONGHAUL_FILTERS` names a mode (off by default since 0.3.8): after a shell command with 1,500 characters of output or more, it logs what `lossless` and `on` would cut and changes nothing. `inspect --agent codex` shows its log.
