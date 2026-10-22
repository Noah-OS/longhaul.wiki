## Privacy and what is written where

- **On your machine.** Everything Longhaul keeps is under `~/.longhaul` (or the folder `LONGHAUL_HOME` names), in files readable by you alone, with the few exceptions the table below names.
- **Numbers, not text.** The report, the guard's record, the ledger and the log hold numbers, ids, account, model and tool names, file paths and Longhaul's own lines; never message text, tool output or a credential. (The log names the email an account is signed in as when it is the wrong one.) Nothing but the checkpoint file, and the skill's state file until the save takes it, holds the model's text, on purpose. The index logs hold the programs' own output, never the conversation.
- **Nothing sent.** Longhaul has no telemetry. The one network connection it opens itself is the supervisor's check that `api.anthropic.com` answers on port 443, before it reopens a conversation whose Remote Control link was lost: opened and closed, nothing sent. The programs it starts (`claude`, and with `LONGHAUL_INDEX=on` CodeGraph or Trail-Code) have their own network behaviour.
- **Not a security boundary.** The hooks are advice and accounting. The guard checks a whole `Read` and a bare `cat`; a part read, a pipe, `head` or `sed` pass it, and a hook that fails, overruns or cannot start lets the call run. Read the plugin's files before you install it (see [Install](Installation)).

<details>
<summary><b>Every file Longhaul writes</b>, what it holds and what writes it</summary>

<br>

Everything Longhaul keeps is under `~/.longhaul` (or the folder `LONGHAUL_HOME` names). The files it writes are readable by you alone (mode 0600), except the empty lock files and the skill's `<session>.state.json`, which the Write tool makes with your default mode and the save removes once it has read it.

| File | Holds | Written by |
|---|---|---|
| `guard/<session>.json`, `guard/<session>+<agent>.json` | the files read in full (path, size, change times, when), per rule how often the guard fired and how many bytes were involved, the context's search count and whether it was told of a code index; never a command line, a search pattern or a file's text | the guard hook |
| `checkpoints/<session>.json` | the model's own summary of the conversation, on purpose: goal, next action, decisions, done, in progress, blocked, changed files, verification; 0600, read by the checkpoint hook alone | `/longhaul:checkpoint`, through `longhaul checkpoint save` |
| `checkpoints/<session>.state.json` | the same state as the model wrote it, before the save checks it; made by the Write tool with your default file mode; removed as soon as the save has read it, whether it saved or refused | the model, through `/longhaul:checkpoint` |
| `ledger.jsonl` (and `.1` once it is moved aside at 10 MB) | one row each time a status-line reading moves: time, session id, account, API-price cost, the 5-hour and 7-day allowance used, the 5-hour reset time, context size, model id, cache hit ratio, misses and re-cached tokens, the API time of the reading and, from the panel, the claude process id | the status line (and the panel wrapper and `longhaul pipe`, which record a chat's usage the same way) |
| `usage/<account>.json` | the latest allowance reading per account | the status line (and the panel wrapper and `longhaul pipe`, which record a chat's usage the same way) |
| `usage/sessions/<session>.json` | a conversation's last row, the path of its transcript, and the account it last ran on, which a resume reads in ask and never | the status line, the panel wrapper and `longhaul pipe`; the supervisor notes the account at the end of each launch (and the panel wrapper for a chat reopened by id) |
| `index/<key>.json`, `index/<key>.<program>.log` | per repository (`<key>` is its folder name and a hash of its path): which init was started, when, its process id and exit; and that program's own output | the startup hook and the init it starts |
| `advisor/probe.json`, `advisor/enabled.json`, `advisor/state.json`, `advisor/trace.jsonl`, `advisor/version-cache.json` | the Advisor experiment's gate (the Claude Code version a capability probe passed on, and the advisor models whose switch it saw), your key that turns it on for that version, its per-session and per-task counts, brief hashes and admitted calls, one line per consultation attempt (never a brief's or a reply's text), and the version read from the binary when a transcript gives none | `longhaul advisor record-probe`; `longhaul advisor enable` and `disable`; the advisor hooks |
| `longhaul.log` (and `.1` at 5 MB) | what Longhaul did and why, one line each: sessions, sizes, reasons; never message text | every command and hook |
| `labels.json` | the name you gave a session with `--name` | the supervisor and `longhaul pipe --name` |
| `accounts.json`, `state.json`, `auth-cache.json`, `locks/<session>.lock` | the advanced feature's accounts (name, folder, email, and the repositories it may be used in, if restricted); the recorded limits and the limit stops already acted on; per account folder, the email `claude auth status` last reported and when (kept 120 s, `LONGHAUL_AUTH_TTL`); the supervisor's empty per-conversation lock files | `longhaul add` and `remove`; the supervisor, `longhaul pipe`, the panel wrapper and `longhaul clear`; the panel wrapper and `longhaul pipe` (an entry goes at `setup`, `remove` or a sign-in made in a panel chat); the supervisor |
| `.guard.lock`, `.index.lock`, `.state.lock`, `.folders.lock`, `.auth.lock`, `.accounts.lock`, `.<file>-move.lock` | nothing: empty files the OS locks so that one writer at a time updates a record | the guard hook; the index's hook and runner; the log and the ledger when they move aside; the advanced feature |

`vscode.json` is yours: Longhaul reads it and never writes it.

</details>

**The checkpoint's cost:** the whole of it is put back into the context at every compaction and resume, up to about 2,500 tokens each time (the text is kept under 10,000 characters), however stale it is. Save a new one when the state has moved on, and keep it short.

Longhaul never edits `~/.claude/settings.json` or `~/.claude.json`. Two things touch them, and both are yours: installing the plugin, Claude Code's own step, which records the plugin as enabled in your settings; and the status line, which you point at `longhaul statusline` in your own settings. The advanced feature writes elsewhere, and [its page](Account-Switching) says where. Its one exception is the promotion that page describes: a `settings.json`, `keybindings.json` or `CLAUDE.md` you changed in a chat on another account becomes the shared file, and the one before is kept beside it.

## Reliability, compatibility and policy

**Reliability**

- Records are written whole or not at all, through a temporary file and a rename, and readable by you alone.
- One writer at a time: the OS locks a file per record, and the supervisor holds a lock per conversation.
- Bounded: a hook has a timeout (5 seconds; the Advisor's check of a consultation, 30); a crashed conversation is reopened after a countdown that grows each time, and Longhaul stops reopening it after more than five crashes in 30 minutes, and says why.
- Every hook but the Advisor's check of a consultation fails open: whatever goes wrong, the call runs.
- Every numeric `LONGHAUL_*` setting survives a typo: the default is used, and `longhaul status` names the setting ignored.

**Compatibility**

- Documented interfaces first: hooks, skills, the status line's JSON, `claude --resume`. Where the supervisor reads files Claude Code writes but does not document (`sessions/<pid>.json`, the transcript), it has been checked on named versions, and on any other it says so.
- Longhaul's own failure leaves Claude Code running: the hooks fail open, the status line prints a plain line on any error, and the VS Code wrapper runs Claude unchanged when Longhaul cannot start.
- The suite runs in CI on macOS and Linux, on the oldest Python Longhaul supports and on the latest.

**Policy**

- Your own subscriptions only, asked first by default; a move without asking needs `auto`, set by you.
- Longhaul creates, stores and sends no credential: each account signs in through Claude Code's own browser sign-in, and the Keychain entry is Claude Code's.
- A checkpoint, or an Advisor brief, that holds anything shaped like a credential is refused.
