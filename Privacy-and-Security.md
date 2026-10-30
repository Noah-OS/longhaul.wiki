## Privacy and what is written where

- **On your machine.** Everything Longhaul keeps is under `~/.longhaul` (or the folder `LONGHAUL_HOME` names), in files readable by you alone, with the few exceptions the table below names.
- **Numbers, not text.** The report, the guard's record, the ledger and the log hold numbers, ids, account, agent type, model and tool names, file paths and sizes, and Longhaul's own lines; never message text, a prompt, tool output or a credential. (The log names the email an account is signed in as when it is the wrong one.) Nothing but the checkpoint file, and the skill's state file until the save takes it, holds the model's text, on purpose. The index logs hold the programs' own output, never the conversation. With `LONGHAUL_FILTERS=on` alone, the [output filter](Context-Guard#the-output-filter) saves the whole output of each `Bash` call it left lines out of under `outputs/`, so that nothing it leaves out is lost; in its default, shadow, it saves none.
- **Nothing about you sent.** Longhaul has no telemetry. It opens two network connections itself. Once a day, in the background, it asks GitHub's API for Longhaul's latest release: one GET carrying Longhaul's version in its `User-Agent` and nothing else, no id, no path, no account; `LONGHAUL_UPDATE_CHECK=off`, or Claude Code's `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, turns it off ([Updates](Installation#updates)). And the supervisor checks that `api.anthropic.com` answers on port 443 before it reopens a conversation whose Remote Control link was lost: opened and closed, nothing sent. The programs it starts (`claude`, and CodeGraph or Trail-Code where installed) have their own network behaviour.
- **The display and the doctor only read.** The display reads `~/.longhaul` and sends nothing. The doctor writes nothing; of other processes it reads, with `ps` and `lsof`, only what a chat is, its folder and its `CLAUDE_CONFIG_DIR`, never another variable, and it names accounts, never their emails. Of hooks it shows how many and from where, never a command.
- **Of Codex**, since 0.3.2, Longhaul reads only the chats under `CODEX_HOME/sessions` and the few settings the doctor names in `config.toml`, and runs `codex --version`. Of a chat it reads record types, numbers, model and tool names and file paths, never what was said, a command (only its program) or a tool's output. Of `config.toml` it shows only booleans, counts, plugin and server names and numbers, since the file can hold secrets. It never opens `auth.json`, and never writes `config.toml` or `AGENTS.md` ([Codex](Codex#what-it-reads-of-codex-and-writes)).
- **Not a security boundary.** The hooks are advice and accounting. The guard checks a whole `Read` and a bare `cat`; a part read, a pipe, `head` or `sed` pass it, and a hook that fails, overruns or cannot start lets the call run. Read the plugin's files before you install it (see [Install](Installation)).

<details>
<summary><b>Every file Longhaul writes</b>, what it holds and what writes it</summary>

<br>

Everything Longhaul keeps is under `~/.longhaul` (or the folder `LONGHAUL_HOME` names). The files it writes are readable by you alone (mode 0600), except the empty lock files and the skill's `<session>.state.json`, which the Write tool makes with your default mode and the save removes once it has read it.

| File | Holds | Written by |
|---|---|---|
| `guard/<session>.json`, `guard/<session>+<agent>.json` (a Codex chat's `guard/codex-<id>.json`) | the files read in full (path, size, change times, when), per rule how often the guard fired and how many bytes were involved, the context's search count and whether it was told of a code index, and the highest multiple the context reminder (or, for a subagent, the subagent reminder) has said, how many long waits it advised on, and why the session ended (`session_end`: the reason and the time); never a command line, a search pattern or a file's text | the guard hook, the reminder hook and the SessionEnd hook |
| `checkpoints/<session>.json` (a Codex chat's `checkpoints/codex-<id>.json`) | the model's own summary of the conversation, on purpose: goal, next action, your words as it noted them, facts, decisions, what failed, the working set, done, in progress, blocked, changed files, verification; 0600, read by the checkpoint hook, and by the next save, which counts what it left out | `/longhaul:checkpoint`, through `longhaul checkpoint save` |
| `checkpoints/<session>.carry.json`, `<session>.carried.json`, `<session>.from.json` | where and when a checkpoint was saved (the folder and the time, never its text), for the carry after `/clear`; the same, marked carried, with the session it went to; a new session's link to the one it was carried from, for a trial's chains | the save; the checkpoint hook |
| `checkpoints/<session>.state.json` | the same state as the model wrote it, before the save checks it; made by the Write tool with your default file mode; removed as soon as the save has read it, whether it saved or refused | the model, through `/longhaul:checkpoint` |
| `ledger.jsonl` (and `.1` once it is moved aside at 10 MB) | one row each time a status-line reading moves: time, session id, account, API-price cost, the 5-hour and 7-day allowance used, the 5-hour reset time, context size, model id, cache hit ratio, misses and re-cached tokens, the API time of the reading and, from the panel, the claude process id | the status line (and the panel wrapper and `longhaul pipe`, which record a chat's usage the same way) |
| `usage/<account>.json` | the latest allowance reading per account | the status line (and the panel wrapper and `longhaul pipe`, which record a chat's usage the same way) |
| `usage/sessions/<session>.json` | a conversation's last row, the path of its transcript, and the account it last ran on, which a resume reads in ask and never | the status line, the panel wrapper and `longhaul pipe`; the supervisor notes the account at the end of each launch (and the panel wrapper for a chat reopened by id) |
| `index/<key>.json`, `index/<key>.<program>.log` | per repository (`<key>` is its folder name and a hash of its path): which init was started, when, its process id and exit; and that program's own output | the startup hook and the init it starts |
| `advisor/probe.json`, `advisor/enabled.json`, `advisor/state.json`, `advisor/trace.jsonl`, `advisor/version-cache.json` | the Advisor experiment's gate (the Claude Code version a capability probe passed on, and the advisor models whose switch it saw), your key that turns it on for that version, its per-session and per-task counts, brief hashes and admitted calls, one line per consultation attempt (never a brief's or a reply's text), and the version read from the binary when a transcript gives none | `longhaul advisor record-probe`; `longhaul advisor enable` and `disable`; the advisor hooks |
| `longhaul.log` (and `.1` at 5 MB) | what Longhaul did and why, one line each: sessions, sizes, reasons; the guard's flags (a path and a size), the reminders and each prompt's reminder check, each subagent's model pick (agent type and model), a refused prompt (the folder and the accounts), the compactions, the release check; never message text | every command and hook; the display and auto-compact read it |
| `config.json` | Auto Model's mode, cap and table; the switching mode the guided `longhaul add` or `longhaul switch` saved | `longhaul models`; `longhaul add`; `longhaul switch` |
| `allowed.json` | per chat allowed in a folder other accounts keep: the chat's id, the account, the folder and the time; 30 days each, the newest 200 kept | `longhaul allow`; the terminal `longhaul` after a yes to its question in a kept folder; read by the account check |
| `stops.json` | per session, the newest 20 turn stops and usage-limit waits Claude Code's hooks named: the hook, the type and the time; never the error's text or the notification's message | `longhaul stop-failure` and `longhaul quota-note` |
| `autocompact.json` | per session, when auto-compact last compacted it | `longhaul autocompact-note`, which the hooks module runs |
| `autocompact-asked.json` | per session, when auto-compact was about to compact it, a day's marks kept; the next compaction's PreCompact line uses the mark up | `longhaul autocompact-note --before`, which the hooks module runs; the PreCompact hook |
| `filters/<session>.jsonl` (and `.1` once it is moved aside at 2 MB; a Codex chat's `filters/codex-<id>.jsonl`), `filters/stats.json` | per output a filter level would change: the time, the call's id, whether a subagent ran it, the mode, the kind of command, the characters before and after each level and as shown, the steps, whether the store was full, and the hook's own time; a line for each saved output read back; per lossy step, its cuts and read-backs; never the command or the output | the output filter's hook; the guard's hook counts the read-backs |
| `outputs/<session>/<call>.txt`, `<call>.stderr.txt` | with `LONGHAUL_FILTERS=on` alone, the whole output of a `Bash` call the filter left lines out of, as it came; its folders readable by you alone (0700); a file older than 7 days is removed at the next save, and the files stay after you leave `on` until you remove the folder; at most 200 MB in all, past which nothing more is cut | the output filter's hook |
| `release.json` | when GitHub was last asked, the latest release it named or the kind of error, and the version last said | the release check's runner and the startup hook |
| `seen.json` | the plugin version whose first chat was told the setup line | the startup hook |
| `trial.json`, `trial-ratings.json` | a trial's name, kind, window and random seed; your ratings of finished chains; ids, times and numbers, never a message's text | `longhaul trial` |
| `labels.json` | the name you gave a session with `--name` | the supervisor and `longhaul pipe --name` |
| `accounts.json`, `state.json`, `auth-cache.json`, `locks/<session>.lock` | the advanced feature's accounts (name, folder, email, and the repositories it may be used in, if restricted); the recorded limits and the limit stops already acted on; per account folder, the email `claude auth status` last reported and when (kept 120 s, `LONGHAUL_AUTH_TTL`); the supervisor's empty per-conversation lock files | `longhaul add` and `remove`; the supervisor, `longhaul pipe`, the panel wrapper and `longhaul clear`; the panel wrapper and `longhaul pipe` (an entry goes at `setup`, `remove` or a sign-in made in a panel chat); the supervisor |
| `.guard.lock`, `.index.lock`, `.advisor.lock`, `.release.lock`, `.seen.lock`, `.trial.lock`, `.autocompact.lock`, `.filter.lock`, `.filter-store.lock`, `.state.lock`, `.folders.lock`, `.auth.lock`, `.accounts.lock`, `.allowed.lock`, `.stops.lock`, `.<file>-move.lock` | nothing: empty files the OS locks so that one writer at a time updates a record | the hooks and the commands that write those records; the log and the ledger when they move aside; the advanced feature |

`vscode.json` is yours: Longhaul reads it and never writes it.

</details>

**The checkpoint's cost:** it is put back into the context at every compaction and resume, and once after a `/clear`, up to about 9,000 characters (about 2,250 tokens) each time, however stale it is; entries past that stay in the file, named in one line. From six hours old you are told its age. Save a new one when the state has moved on.

Longhaul never edits `~/.claude.json`, and edits Claude Code's `settings.json` only when you run `longhaul statusline install` or `uninstall`, in a terminal or from a chat after your yes there (below). Two other things touch them, and both are yours: installing the plugin, Claude Code's own step, which records the plugin as enabled in your settings; and a status line you point at `longhaul statusline` by hand. The advanced feature writes elsewhere, and [its page](Account-Switching) says where. Its one exception is the promotion that page describes: a `settings.json`, `keybindings.json` or `CLAUDE.md` you changed in a chat on another account becomes the shared file, and the one before is kept beside it.

Outside `~/.longhaul` Longhaul also writes, each time only as said:

- **`~/.local/bin/longhaul`**, with `longhaul setup`: the launcher, which reads Claude Code's `installed_plugins.json` and writes nothing, or, from a checkout, a link to it ([Installation](Installation#install)).
- **Claude Code's `settings.json`**, with `longhaul statusline install` or `uninstall`, in a terminal or, through `/longhaul:manage`, from a chat after your yes there: the `statusLine` key alone, after a yes before it replaces a line of yours, with a copy of the file kept beside it (`settings.json.before-longhaul-statusline-<stamp>`, or `settings.json.before-longhaul-uninstall-<stamp>`).
- **`.git/info/exclude`** in a repository it builds a code map in, when the repository's own rules do not ignore the map folder: two lines, never committed ([Code index](Code-Index)). The map itself is the program's, and Trail's init writes the repository's `.claude/settings.json`.
- **Claude Code's `plugins/known_marketplaces.json`**, for each account, with `longhaul update on` or `off`, after a yes in a terminal (or `--yes`, which a chat passes after your yes there): `autoUpdate` on Longhaul's entry, a copy of the old file kept.
- **VS Code's user `settings.json`**, with `longhaul vscode on` or `off`, after a yes (from a chat, `vscode on --yes` after your yes there): one line, a copy kept.

## Reliability, compatibility and policy

**Reliability**

- Records are written whole or not at all, through a temporary file and a rename, and readable by you alone.
- One writer at a time: the OS locks a file per record, and the supervisor holds a lock per conversation.
- Bounded: a hook has a timeout (5 seconds; the Advisor's check of a consultation, 30; SessionEnd's, 2; in Codex, Auto Model's log, 10); a crashed conversation is reopened after a countdown that grows each time, and Longhaul stops reopening it after more than five crashes in 30 minutes, and says why.
- Every hook but the Advisor's check of a consultation fails open: whatever goes wrong, the call runs.
- Every numeric `LONGHAUL_*` setting survives a typo: the default is used, and `longhaul status` names the setting ignored.

**Compatibility**

- Documented interfaces first: hooks, skills, the status line's JSON, `claude --resume`. Where the supervisor reads files Claude Code writes but does not document (`sessions/<pid>.json`, the transcript), it has been checked on named versions, and on any other it says so.
- Longhaul's own failure leaves Claude Code running: the hooks fail open, the status line prints a plain line on any error, the display and auto-compact show nothing on any failure, and the VS Code wrapper runs Claude unchanged when Longhaul cannot start.
- The suite runs in CI on macOS and Linux, on the oldest Python Longhaul supports and on the latest.

**Policy**

- Your own subscriptions only, asked first by default; a move without asking needs `auto`, set by you. In a folder you keep for one account, a chat on another account has its prompt refused before anything is sent, unless you allowed that chat there: `longhaul allow`, or a yes to the terminal's question, for that one chat and 30 days.
- From a chat, only the setup forms [From a chat](Commands#from-a-chat) lists run, and `/longhaul:manage` has Claude show each command and run it only after your yes in the chat. The plugin's `bin/longhaul` cannot see that yes: it lets those forms through, and the ask is the skill's rule. No sign-in passes through the chat: `add` and `setup` open the browser.
- A subagent's model changes only by your setting: Auto Model's guide is advice to Claude, and its cap or table only ever lowers a model; every pick is logged.
- Longhaul creates, stores and sends no credential: each account signs in through Claude Code's own browser sign-in, and the Keychain entry is Claude Code's.
- A checkpoint, or an Advisor brief, that holds anything shaped like a credential is refused.
