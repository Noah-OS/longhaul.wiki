## Limitations

- The guard checks a whole `Read` and a bare `cat`. A `Read` with `offset`, `limit` or `pages` is a part and is never checked, so a `limit` as large as the file gets past block mode; `inspect`'s "Read again" still counts the repeated call. A `cat` with a pipe, a redirect or a chain is left alone, and `head`/`sed` dumps are not covered: counted over 964 transcripts, 14 large-range `sed -n` dumps against 68 big `cat` results and 515 big whole-file Reads, so not worth a rule.
- Block mode has shown no saving in the two measured runs and, on a task that needs whole files, a cost of 3.5 times the baseline's prompt tokens (see [Measured](Measurements)); do not turn it on for a saving today. On that task warn mode's advice had a cost of its own. What either saves in real sessions is being counted.
- `inspect`'s "Read again" and "same search again" do not see files changed through Bash (`sed -i`, a `git checkout`, a build), so a read after such a change can be counted as a repeat.
- A relative path in a `cat` is resolved against the working directory the hook is given; whether that follows a `cd` in the Bash tool is not yet checked.
- `/clear` gives the session a new id (seen live), so the new session has no checkpoint of its own. The carry brings back the newest one saved in the same folder, by the folder the save ran in, and only within 6 hours (`LONGHAUL_CHECKPOINT_CARRY_HOURS`): one saved in another folder, longer ago, or before 0.2.0 recorded the folder, does not come back after a clear. The folder compared is the one the save ran in; if that was not the session's own folder, the checkpoint does not come back after a `/clear`.
- The checkpoint is put back however old it is, up to about 9,000 characters (about 2,250 tokens) each time; entries past that stay in the file, named in one line. From six hours old you are told its age, but it is still put back. A Longhaul before 0.3.0 does not put back a checkpoint saved with 0.3.0's new lists (`schema_version` 2).
- The context reminder reaches the model on your prompts and on its `Read` and `Bash` calls only; a long turn of other tools hears it at the next of those. The model decides when its "natural stopping point" is.
- Auto-compact runs through Claude Code's plugin modules: it was seen compacting in a headless run, and live in the terminal and in the VS Code panel. It compacts only after this chat's reminder and then its save, so a save you ask for yourself, without a reminder, does not compact; nor does a turn you interrupt, until the next answered one.
- The subagent reminder reaches a subagent only on its `Read` and `Bash` calls, and the subagent decides how to wrap up; whether the main conversation then hands the rest to a fresh subagent is the main conversation's choice. Its saving is not measured.
- The output filter runs in shadow by default: it changes nothing, yet costs about 90 ms after each `Bash` call with 1,500 characters of output or more, most of it Python's start. Its `on` level was replayed on two of the author's chats only: Claude's next calls needed what it cut after about a fifth of its cuts, so it is off. It changes an output only on Claude Code 2.1.310 and later, and steps aside wherever RTK's hook is set.
- The hooks add 87–94 ms to every `Read` and `Bash` call, measured warm on one Mac, and one run of the guard at each new session's start (which also walks up to the nearest `.git`, looks for `codegraph` and `trail` on the PATH, and reads a few small records). The three prompt hooks run on every prompt.
- A code map is looked for from the session's folder up to its repository's top only, never in the home folder or above it (fixed in 0.2.0: before, `~/.codegraph/` and `~/.trail/` made every project under the home folder look mapped). A repository whose top is the home folder (a dotfiles repository) gets no map built.
- Auto Model's guide is advice: Claude may set no model, or another, and the log shows what it did. Only the cap and the table change a call, and only downward. The main conversation's own model is not Longhaul's to change. Whether the guide saves anything at the same quality is not measured.
- A chat moved to another account runs on that account's claude.ai sign-in: an artifact the first account owns may be read-only from it, and a claude.ai connector may ask you to sign in again ([Account switching](Account-Switching)).
- The account check stops a chat's prompts, not the chat: a VS Code tab or a terminal chat started on the wrong account stays open, refused, until you close it and open it again. Whatever the hook cannot read lets the prompt through.
- The release check asks GitHub once a day; offline or behind a proxy it fails with one log line, and the notice waits for the next day's ask. Claude Code's own auto-update for Longhaul is off by default, so an install updates only when you update it or turn that on.
- The Advisor experiment's two hooks run on every subagent call and every message to a subagent, about 0.1 s each, even with the experiment off and without the `longhaul-advisor` plugin.
- A check that overruns its 30 seconds, or cannot start at all (no `python3`, hooks turned off), lets the call run, by Claude Code's design. The advisor then refuses for want of an admission line. That refusal is the agent following its own instructions, not code. It runs on the executor's model and is traced as `unadmitted` when the result hook runs.
- A workflow that builds the advisor's name while it runs, rather than naming it, is not seen by the hook. Only the advisor's own refusal stops it. The Workflow tool's hook input has not been probed.
- An executor that sets out to get around the check could do so. It could write under `~/.longhaul` with its own tools, or forge an admission line while every hook is down. Nothing guards those files against the session's own writes.
- The experiment has been probed on Claude Code 2.1.307 only, with Opus and Fable as advisors, and its value is unmeasured.
- The index built for you is on by default and its saving is not measured. It has been seen live once, with CodeGraph on one Mac (Claude Code 2.1.306, 2026-10-22: the init started at a new session, exit 0 after 6.2 s, `git status` clean, nothing left running); Trail's init as Longhaul runs it has not been seen live, and it writes a hook into each repository's `.claude/settings.json`; a repository that ships a `.codegraph/` or `.trail/` folder is taken as mapped, whatever its hooks do; a program is found only on the PATH Claude Code was started with (the desktop app reads your shell profile for PATH, so one installed through nvm is found there when nvm's setup is in the profile); not checked in the desktop app or VS Code, nor on Linux.
- The advanced feature: the question at a real limit, and a yes carrying the chat on on the other account, have been seen live once, on Claude Code 2.1.310 (a weekly limit, 2026-10-26); 2.1.304 to 2.1.309 were not each seen at a limit; `ask` asks nobody in `longhaul pipe` or the VS Code panel, so there the conversation stays where it is; a real crash's exit code has not been observed; a resumed conversation's return to its last account has been seen only against the fake Claude; the lock files in `locks/` stay (empty; the OS releases the lock).

## Risks, and how they are handled

| Risk | How Longhaul handles it |
|---|---|
| Claude Code changes a file the supervisor reads | Checked on named versions (2.1.295 to 2.1.310); on any other, `longhaul` says it has not been checked, and Claude runs as normal. |
| A compaction loses the task's state | The checkpoint, put back with its age and the files changed since. |
| The guard costs more than it saves | Warn by default; block is opt-in, and measured at a cost when whole files are wanted ([Measurements](Measurements)). |
| The output filter hides what Claude needs | Shadow by default; `on` saves the whole output first and says where to read it; a step read back 30% of the time stops cutting; files printed, diffs and formats you chose are never touched. |
| A hook stops a call it should not | Every hook but one fails open; a part read is never checked; `LONGHAUL_GUARD=off` turns the guard off. |
| The Advisor raises the cost | Off by default, and a plugin of its own, so left out it costs no context; capped per task and per session; refused when the 5-hour window is nearly full; every attempt traced. |
| Two writers at once | One writer at a time per record, by an OS file lock; records written whole or not at all. |
| A number misleads | Each heading names where its numbers came from and how sure they are. |
| A map is stale or wrong | Longhaul builds a missing map once, and rebuilds one that went after a good build; keeping a map current is the indexer's job. A map folder in your home folder no longer counts for the projects under it. |
| A map folder is committed by accident | It goes into the repository's local `.git/info/exclude` before the init runs, never into `.gitignore`. |
| A compaction loses the thread | Auto-compact runs only after this chat's checkpoint is saved, and the checkpoint comes back right after; at most once per reminder and once in ten minutes. `LONGHAUL_AUTO_COMPACT=off` turns it off. |
| A smaller model does worse work | Auto Model's guide says `opus` for design, hard debugging, security review and costly mistakes, and `sonnet` when unsure; a cap is yours to set; a models trial counts redos. |
| A chat spends the wrong account's tokens | In a folder reserved for an account, a prompt from a chat on another account is refused before anything is sent. |
| A stale Longhaul runs unseen | The daily release check and the reload line say when a newer version is out or installed; `longhaul doctor` says so too. |
| Account switching against a provider's terms | Off by default, asked first, your own subscriptions only; read the terms. |
| A release check leaks data | One GET a day carrying Longhaul's version alone; `LONGHAUL_UPDATE_CHECK=off` turns it off. |
| A release leaks private data | A test fails any shipped line that names a private path, name or email; the public history starts afresh at 0.1.0. |

## Open questions

1. What does the guard save in real sessions, in warn mode or in block mode? A week of real use, counted by `inspect`, comes next.
2. Does a code index help on a single symbol, a dependency trace across files and a feature across modules?
3. Does the Advisor improve the work enough to pay for its calls?
4. Does Auto Model's guide pay, at the same quality? The models trial is meant to answer it.
5. Do the context reminder and auto-compact save on real work without losing the thread? The checkpoint trial is meant to answer it.
6. Does recovery hold end to end at a real usage limit, after a real crash and across a real account change?
7. Does the index built for you behave the same in the desktop app, in VS Code and on Linux?
8. Does the output filter save context without costing work? A week in shadow counts what each level would cut; `inspect` replays it.
