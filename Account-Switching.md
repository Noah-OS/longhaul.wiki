## Advanced, experimental: carry on across your subscriptions (opt-in)

> [!WARNING]
> Off unless you turn it on, and experimental: the supervisor's behaviour at a real usage limit, after a real crash and across a real account change has been exercised against a fake Claude and in short live checks, one of them at a real weekly limit on Claude Code 2.1.310 (the stop, the question, the move), not yet end to end on long real sessions (see [Limitations](Limitations)). It moves one person's own conversation between that person's own subscriptions, never an account between people; read your subscriptions' terms and decide for yourself.

If you have more than one Claude subscription, `longhaul`, the terminal command, not the plugin, runs `claude` in your terminal with Remote Control on and watches it. At a usage limit it closes Claude, and then:

- `--switch ask`, the default: it asks in that terminal whether to move the conversation to the other account. On `y` it reopens the conversation there with a "carry on" message; with no yes it waits for the reset and carries on where it was.
- `--switch auto`: it moves without asking, and early when an account is nearly full and Claude is idle.
- `--switch never`: it always waits for the reset.

`LONGHAUL_SWITCH` sets the mode without the flag, and the answer the guided `longhaul add` saves in `~/.longhaul/config.json` sets it for the terminal and the panel both; the flag, then `LONGHAUL_SWITCH` (and, for the panel, `"switch"` in `~/.longhaul/vscode.json`) override that answer. Where no one can be asked, ask acts as never: `longhaul pipe` (another program driving `claude` over stream-json) moves a session only when the driver passes `--swap` and the mode is `auto` (`--switch auto` before `--`, or `LONGHAUL_SWITCH=auto`); the VS Code panel, through the `longhaul-vscode` process wrapper, moves a chat only when the mode is `auto` and the wrapper stays in the chat: `switch_mid_session` true in `vscode.json`, or, when that file does not say, the saved answer `auto`. Nothing moves without an explicit auto.

**Each account is its own claude.ai sign-in.** A chat that moves to another account takes that account's connectors and artifacts, not the first one's: a connector may ask you to sign in again, and an artifact the first account owns may be read-only from the second.

A conversation resumed by id (`longhaul -r ID`, a resumed `longhaul pipe` session, a panel chat reopened by id) starts on the account it last ran on in ask and never, unless `--account` names another; with no record of where it ran, or in auto, Longhaul picks. The record is the session's file under `usage/sessions/`, which the status line, the panel wrapper, `longhaul pipe` and the supervisor itself (at the end of each launch) keep, so a terminal session without the status line is remembered too; a panel chat that was new keeps its place once the status line or the relay has recorded it. In `longhaul pipe` and the panel the last account is used only if it is still signed in as its email (and, for pipe, managed); otherwise Longhaul picks as before. If that account is at its limit, `longhaul -r` waits for its reset, or start it with `--account`; the panel, which has no `--account`, sends a notification that the chat stays on the account at its limit. Since 0.2.8, `--account` naming an account Longhaul has at its limit says so ("NAME is at its limit until HH:MM; picking an account") and starts on another; before, it moved without a word. Longhaul also reopens the conversation after a crash, with a countdown that grows each time, and when a Remote Control link stays lost, and gives up after a few.

### Setting it up

Each account needs its own folder with its own sign-in. **`longhaul add`, with nothing after it, in a terminal,** asks for each part and explains it: the name, the email, where its sign-in lives (a new folder is offered when the default exists already), and the folders it may be used in. It then shows a summary to confirm, opens the browser sign-in, and asks whether to add another. With two accounts or more it asks once whether to switch accounts by itself at a usage limit, and keeps the answer. Last, it offers to set up VS Code's Claude panel (below). Ctrl-C stops it, and nothing unconfirmed is written.

The one-line form is unchanged: `longhaul add NAME EMAIL` makes the folder (`~/.claude-<name>`, lower-cased: `~/.claude-pro` for `Pro`), signs it in once in the browser, and accepts only that email for it from then on. `longhaul setup [NAME]` signs in again any account that is not signed in as its email, and links `~/.local/bin/longhaul` so that `longhaul` works from any folder. `longhaul status` shows the accounts, who each is signed in as, where each may be used ("only in ..." or "anywhere"), the accounts the current folder may use (or that none may), the recorded limits, the links, the Claude Code version check and the switching mode in force. `longhaul doctor` checks the same, and names the chats running now on the wrong account or outside Longhaul, with the fix for each ([Check the setup](Installation#check-the-setup)). Then `longhaul` for a new conversation, `longhaul -c` to continue the latest, `longhaul -r [ID]` to resume one, `longhaul --account Pro` to start on an account; anything after `--` goes to `claude` on every launch. `longhaul -h` lists the rest.

### Restricting an account to repositories, and reserved folders

`longhaul add NAME EMAIL --repo ~/work/client` (repeat `--repo` for more), or add `"repositories": ["~/work/client"]` to that account in `~/.longhaul/accounts.json` by hand. An account with the list is used only in those repositories and the ones inside them, compared by real path: a symlink to one counts, a symlinked folder inside one that leads elsewhere does not.

**A folder an account's list names is reserved for it.** Since 0.2.1, only the accounts whose lists name a repository, or a folder above it, are used there; an account allowed anywhere is not. So with a `work` account kept to `~/work` and a `personal` account allowed anywhere, a chat in `~/work/client` runs on `work` alone and never spends personal tokens, and at `work`'s limit Longhaul waits for its reset instead of moving the work. Elsewhere, the accounts allowed anywhere are used. Outside them Longhaul never starts, resumes or moves a conversation on it, whatever `--account` or the session's record says: `--account` naming it there is refused with exit 2 and one line; a conversation that last ran on it is picked up on an allowed account, and Longhaul says so; with no account allowed it stops before starting Claude with one line naming the folder and each account's list (exit 1), and the VS Code panel refuses the chat with a notification instead of running Claude unchanged. A value that is not a list of absolute paths allows the account nowhere, and `longhaul status` says so. An `accounts.json` that cannot be read refuses rather than falling back to one unrestricted account: `longhaul` and `pipe` exit 2 with the reason, the panel refuses the chat, and `status` shows it; a missing file works as before. An account without the list may be used anywhere but in the folders another account's list reserves. `longhaul status` shows each restricted account's list. The repository is the folder Longhaul runs in, taken up to the nearest folder with a `.git`. The log names the account and the repository, never an email it did not name before.

### A chat on the wrong account

The supervisor and the panel's wrapper pick the account when a chat starts. A chat that began elsewhere, in a plain `claude`, or in a VS Code tab whose process started before the panel went through Longhaul, never passed through them. The plugin's prompt hook, `longhaul account-check`, catches it: in a folder that `accounts.json` keeps for some accounts, it refuses each prompt of a chat on any other account, by the chat's `CLAUDE_CONFIG_DIR` (unset is `~/.claude`, the default sign-in). Nothing is sent, and you are told how to fix it:

```text
Longhaul: ~/work/client is kept for work, and this chat runs on personal. Nothing was sent. Close this chat and open it again (in a terminal: longhaul -r 1a2b3c4d), so it starts on work.
```

It is one log line and a pop-up in the [display](Usage-Report#the-longhaul-display). Only the session's id and folder are used, never the prompt's text. A folder no account keeps is never refused, and whatever the hook cannot read (no `accounts.json`, one it cannot parse, its own error) lets the prompt through. It is the plugin's, so it works without the terminal command once `accounts.json` exists.

### The VS Code panel

**`longhaul vscode`** (or `longhaul vscode on`) points VS Code's Claude panel at Longhaul's accounts: it sets the panel's process wrapper (`claudeCode.claudeProcessWrapper`) to `longhaul-vscode` in VS Code's user settings, as VS Code writes them: comments and trailing commas are kept, one line is added, a copy of the old file is kept, and nothing changes without a yes. `longhaul vscode off` takes the line out, and the panel uses its own sign-in again. From then on every chat the panel starts runs on the account Longhaul picks for its folder; a tab already open keeps the process it had, so close it and open it again. A chat the panel cannot place on an allowed account is refused with a notification, never run unchanged on `~/.claude`.

**One conversation, one window.** Two windows on one conversation both write to it, and Remote Control jumps between them. So `longhaul -r ID` refuses a conversation still open in the VS Code panel or another window, and since 0.2.6 the panel refuses to reopen a conversation a terminal is running:

```text
This conversation is already open in a terminal (process 41234). Close it there first, then open it here again.
```

Both checks read Claude Code's own records of its running processes (`sessions/<pid>.json`), in the default folder and every account's. `longhaul doctor` names a conversation open in two chats at once.

### What it writes outside `~/.longhaul`

The plugin writes none of this:

- `~/.claude-<name>/`, one folder per account you add (mode 0700), holding that account's sign-in and its own `.claude.json`. Inside it, links to `~/.claude`'s `projects`, `sessions`, `file-history`, `history.jsonl`, `plans`, `plugins`, `skills`, `agents`, `commands`, `settings.json`, `keybindings.json`, `CLAUDE.md`, `ide` and `todos`, so that every account sees one history, memory and setup. Claude Code keys each account's Keychain entry to its folder.
- The account's own `.claude.json`: at setup, some keys are copied once from `~/.claude.json` (MCP servers, project trust, onboarding done, install method, auto-update, theme; never the sign-in), and before each launch any MCP server `~/.claude.json` has and the account lacks is copied across.
- `~/.local/bin/longhaul`: the launcher `longhaul setup` writes from the installed plugin, or a link to your checkout's `longhaul.py` ([Installation](Installation#install)).
- With `longhaul vscode`, after your yes: one line in VS Code's user `settings.json`, with a copy of the file as it was.
- If Claude Code saves a linked file as a separate copy under an account, Longhaul puts the link back at the next launch and keeps the copy beside it. For `settings.json`, `keybindings.json` and `CLAUDE.md`, a copy newer than the shared file is your latest edit, made in a chat on that account, and becomes the shared one, with the older kept as `settings.json.before-<account>-<stamp>`. It says so each time.
