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

The guard's hook on `Read` and `Bash` also carries two things that are not the guard's: the [context reminder](Checkpoints#the-context-reminder) and the [subagent reminder](Checkpoints#long-subagent-runs). And its startup hook gives [Auto Model's guide](Auto-Model). `LONGHAUL_GUARD=off` stops the three rules, the search count and the index note, not those.
