## Limitations

- The guard checks a whole `Read` and a bare `cat`. A `Read` with `offset`, `limit` or `pages` is a part and is never checked, so a `limit` as large as the file gets past block mode; `inspect`'s "Read again" still counts the repeated call. A `cat` with a pipe, a redirect or a chain is left alone, and `head`/`sed` dumps are not covered: counted over 964 transcripts, 14 large-range `sed -n` dumps against 68 big `cat` results and 515 big whole-file Reads, so not worth a rule.
- Block mode has shown no saving in the two measured runs and, on a task that needs whole files, a cost of 3.5 times the baseline's prompt tokens (see [Measured](Measurements)); do not turn it on for a saving today. On that task warn mode's advice had a cost of its own. What either saves in real sessions is being counted.
- `inspect`'s "Read again" and "same search again" do not see files changed through Bash (`sed -i`, a `git checkout`, a build), so a read after such a change can be counted as a repeat.
- A relative path in a `cat` is resolved against the working directory the hook is given; whether that follows a `cd` in the Bash tool is not yet checked.
- `/clear` gives the session a new id (seen live), so the checkpoint does not come back after a clear: the hook runs and finds no file. It comes back after a compaction and a resume.
- The checkpoint is put back whole and however old it is, up to about 2,500 tokens each time (the text is kept under 10,000 characters).
- The hooks add 87–94 ms to every `Read` and `Bash` call, measured warm on one Mac, and one run of the guard at each new session's start (with `LONGHAUL_INDEX=on` it also walks up to the nearest `.git` and looks for `codegraph` and `trail` on the PATH).
- A code map is looked for in the project folder and every folder above it, up to the root, so a folder of the same name in your home folder counts. CodeGraph keeps its own files in `~/.codegraph/`, and Trail-Code's init writes `~/.trail/`: on a machine where either has run, every project under your home folder is taken as mapped. The guard's startup note then names a CodeGraph index that is not there and `inspect` reports a map at or above the folder (both seen on 2026-10-22), and `LONGHAUL_INDEX=on` builds no map under your home folder (read from the code: the folder found is taken for someone else's map).
- The Advisor experiment's two hooks run on every subagent call and every message to a subagent, about 0.1 s each, even with the experiment off.
- A check that overruns its 30 seconds, or cannot start at all (no `python3`, hooks turned off), lets the call run, by Claude Code's design. The advisor then refuses for want of an admission line. That refusal is the agent following its own instructions, not code. It runs on the executor's model and is traced as `unadmitted` when the result hook runs.
- A workflow that builds the advisor's name while it runs, rather than naming it, is not seen by the hook. Only the advisor's own refusal stops it. The Workflow tool's hook input has not been probed.
- An executor that sets out to get around the check could do so. It could write under `~/.longhaul` with its own tools, or forge an admission line while every hook is down. Nothing guards those files against the session's own writes.
- The experiment has been probed on Claude Code 2.1.307 only, with Opus and Fable as advisors, and its value is unmeasured.
- The index built for you has been seen live once, with CodeGraph on one Mac (Claude Code 2.1.306, 2026-10-22: the init started at a new session, exit 0 after 6.2 s, `git status` clean, nothing left running); Trail's init as Longhaul runs it has not been seen live; a repository that ships a `.codegraph/` or `.trail/` folder is taken as mapped, whatever its hooks do; a program is found only on the PATH Claude Code was started with (the desktop app reads your shell profile for PATH, so one installed through nvm is found there when nvm's setup is in the profile); not checked in the desktop app or VS Code, nor on Linux.
- The advanced feature: the question at a real limit has been seen only against a fake Claude; Claude Code 2.1.304 is untested at a limit; `ask` asks nobody in `longhaul pipe` or the VS Code panel, so there the conversation stays where it is; a real crash's exit code has not been observed; a resumed conversation's return to its last account has been seen only against the fake Claude; the lock files in `locks/` stay (empty; the OS releases the lock).

## Risks, and how they are handled

| Risk | How Longhaul handles it |
|---|---|
| Claude Code changes a file the supervisor reads | Checked on named versions (2.1.295 to 2.1.303); on any other, `longhaul` says it has not been checked, and Claude runs as normal. |
| A compaction loses the task's state | The checkpoint, put back with its age and the files changed since. |
| The guard costs more than it saves | Warn by default; block is opt-in, and measured at a cost when whole files are wanted ([Measurements](Measurements)). |
| A hook stops a call it should not | Every hook but one fails open; a part read is never checked; `LONGHAUL_GUARD=off` turns the guard off. |
| The Advisor raises the cost | Off by default; capped per task and per session; refused when the 5-hour window is nearly full; every attempt traced. |
| Two writers at once | One writer at a time per record, by an OS file lock; records written whole or not at all. |
| A number misleads | Each heading names where its numbers came from and how sure they are. |
| A map is stale or wrong | Longhaul builds a missing map once, and rebuilds one that went after a good build; keeping a map current is the indexer's job. A map folder in your home folder counts for every project under it (above). |
| Account switching against a provider's terms | Off by default, asked first, your own subscriptions only; read the terms. |
| A release leaks private data | A test fails any shipped line that names a private path, name or email; the public history starts afresh at 0.1.0. |

## Open questions

1. What does the guard save in real sessions, in warn mode or in block mode? A week of real use, counted by `inspect`, comes next.
2. Does a code index help on a single symbol, a dependency trace across files and a feature across modules?
3. Does the Advisor improve the work enough to pay for its calls?
4. Would choosing a model per task pay, at the same quality?
5. Does recovery hold end to end at a real usage limit, after a real crash and across a real account change?
6. Does the index built for you behave the same in the desktop app, in VS Code and on Linux?
