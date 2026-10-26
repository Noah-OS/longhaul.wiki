## Install

You need Claude Code (`claude`) and `python3` on your PATH. Longhaul is one Python file with no dependencies; nothing is pip-installed. A plugin runs code with your privileges, so read `hooks/hooks.json`, the hooks module (`hooks/index.ts`, `hooks/display.ts`, `hooks/autocompact.ts`), `bin/longhaul`, the four `skills/*/SKILL.md`, `agents/advisor.md` and `longhaul.py` before you install it. Where CodeGraph or Trail-Code is installed, Longhaul also runs their init in the git repositories you open, by default (`LONGHAUL_INDEX=off` turns it off), and Trail's init writes a SessionStart hook into the repository's `.claude/settings.json`, which, committed, runs for everyone who opens a clone (see [A code index, built for you](Code-Index)).

**The plugin** installs with the two commands in [Quick start](https://github.com/Noah-OS/longhaul#quick-start), or runs without installing from a checkout with `claude --plugin-dir /path/to/longhaul`. In a session, `/plugin install` opens the plugin's details so you can review it and choose a scope; it does not install outright. The marketplace add needs `git` on your machine; it writes the marketplace to `extraKnownMarketplaces` in your `~/.claude/settings.json` and to Claude Code's own `~/.claude/plugins/` records, and installing records the plugin as enabled there too: Claude Code's own steps, not Longhaul's.

The plugin gives you:

- `/longhaul:inspect`, `/longhaul:checkpoint`, `/longhaul:doctor`, and `/longhaul:advise` (the Advisor experiment's skill, off unless turned on);
- the hooks ([Hooks](Hooks)) and the hooks module: the [Longhaul display](Usage-Report#the-longhaul-display) and [auto-compact](Checkpoints#auto-compact);
- `bin/longhaul`, which the skills run by its full path. From inside a session it runs only `inspect`, `usage`, `status`, `doctor` (with nothing after it), `advisor status`, `checkpoint save` and `-h`, and refuses the rest.

A plugin cannot set the status line or put `longhaul` on your terminal's PATH, and its folder changes at every update, so the terminal command is a second install. Each release bumps the version in both `plugin.json` and `marketplace.json` (a test keeps them equal): users on a cached copy get an update only when the string changes.

**The terminal command**, for the status line, accounts, trials, Auto Model's settings and the advanced feature: `python3 longhaul.py setup`, run in a checkout you keep, links `~/.local/bin/longhaul` to that checkout, never to the plugin cache (it refuses to). With no second subscription on the list that is all it does. The status line is then yours to set, in your own `~/.claude/settings.json`, as [Quick start](https://github.com/Noah-OS/longhaul#quick-start) shows: your edit, not Longhaul's.

Python 3.10 or later. The tests are under [Development](https://github.com/Noah-OS/longhaul#development).

## Check the setup

`longhaul doctor` in a terminal, or `/longhaul:doctor` in any chat, prints a checklist of what is set up and what to do next. It only reads: it writes no file and changes nothing. Each line is marked ✔ (set up), ✘ (broken) or ⚠ (half set up, or not checked), with one next step for each line that is not ✔:

- **Plugin**: installed in Claude Code, its version, and not turned off in your settings; a chat still running the copy an update replaced is told to reload.
- **Terminal command**: `longhaul` on PATH and runnable, and its version against the plugin's. Accounts, switching, the status line, trials, Auto Model's settings and the VS Code panel all need it.
- **Claude Code**: its version, and whether it is in the range Longhaul has checked.
- **Updates**: whether a newer Longhaul is out, and whether Claude Code's auto-update is on for it.
- **Status line**: whether it points at `longhaul statusline`.
- **VS Code panel**: whether VS Code's settings point its Claude at Longhaul's launcher (`longhaul vscode on`); nothing to set with one subscription, or without VS Code.
- **Accounts**: who each is signed in as, and the folders each is kept for. Two accounts that sign in with the same email are one subscription, so a switch between them never helps.
- **Chats running now**: each chat's folder and account, any that runs outside Longhaul or on the wrong account, and how to fix each. A terminal chat is named by its own conversation, so the fix is `longhaul -r ID`, never a `longhaul -c` that could pick up another chat in the same folder. A conversation open in two chats at once is named too.
- **Code maps**: whether CodeGraph and Trail-Code are found on PATH and runnable. A program file that is there but not executable is ✘, with its `chmod +x` as the step.
- **Features**: the switch in force for the context reminder, the subagent reminder, auto-compact, the guard, Auto Model and its cap, and the trial.

The last line counts the lines set up and names the first step, for example `8 of 10 set up. Next: ...`. The doctor reads other processes only for what a chat is, its folder and its `CLAUDE_CONFIG_DIR`, and names accounts, never their emails.

**The first chat after an install or an update** says how much is set up and points to the doctor, once per version, in the terminal and as a pop-up:

```text
Longhaul 0.2.7 is on: 7 of 8 quick checks pass. Type /longhaul:doctor for the full list and what's left.
```

That count is of the quick checks alone: the ones that run no program, list no process and ask no network, so the hook stays fast. The doctor's own count has more lines.

## Updates

Installed copies update when the version changes:

```
claude plugin marketplace update longhaul
claude plugin update longhaul@longhaul
```

then `/reload-plugins` in a running chat. A chat keeps the version it started with until then.

**Word of a newer Longhaul.** Once a day, at a chat's start, Longhaul asks GitHub's API for the latest release, in the background, so no chat waits for it. The request carries Longhaul's version in its `User-Agent` and nothing else: no id, no path, no account. `LONGHAUL_UPDATE_CHECK=off` turns it off, and so does Claude Code's own `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`. A later chat's start then says, in the terminal and as a pop-up:

- when a newer release is out, once per version a day, with the update steps above;
- when a newer version is installed than the chat runs: type `/reload-plugins`. This line comes at a compaction, a `/clear` and a resume too, since a long chat updated under it never starts again. It is a local fact, said whatever the check's switch.

**`longhaul update`** (or `longhaul update status`) shows the version this copy runs, the one Claude Code has installed, the latest release and when GitHub was asked, and whether Claude Code's own auto-update is on for Longhaul's marketplace. That auto-update is off by default for a marketplace like Longhaul's. `longhaul update on` turns it on, and `longhaul update off` turns it off: each asks first in a terminal (`--yes` changes it without asking), sets `autoUpdate` on Longhaul's entry in each account's `known_marketplaces.json`, and keeps a copy of the old file. `/plugin` > Marketplaces > Enable auto-update does the same. With it on, Claude Code updates Longhaul within about ten minutes of a session's first message and says "Plugin updated"; a chat already running loads it with `/reload-plugins`. `update` runs only in a terminal, never from inside a session.

## Supported platforms and versions

- **macOS**, where Longhaul was built and checked. The supervisor uses macOS pieces: notifications through `osascript`, `caffeinate` to keep the Mac awake while it runs, and the Keychain entry Claude Code keys to each account's folder.
- **Linux:** the suite passes in CI (Ubuntu, Python 3.10 and the latest 3.x, from the first release on); not used in anger.
- **Claude Code.** The supervisor reads files Claude Code writes but does not document (the running process's `sessions/<pid>.json` and the conversation's transcript); it has been checked on 2.1.295 to 2.1.310. On a newer version `longhaul` says it "has not been checked" until it has seen a real limit there: Claude runs as normal, and if Longhaul does not switch accounts at a limit, that is why. `longhaul doctor` says so too. The hooks, the shim and the skills were built against 2.1.304. The display and auto-compact need Claude Code's plugin modules (the `modules` entry in `hooks/hooks.json`).
- **Python 3.10 or later**, the oldest CI runs the suite on; standard library only; nothing is pip-installed. `python3` must be on PATH: the hooks and the plugin's `bin/longhaul` run it by name. Without it the hooks fail open (nothing is checked, nothing is put back) and the shim, which the skills run, stops with one line that says to install it (`xcode-select --install` or `brew install python` on a Mac).
- **Where the plugin loads:** the terminal, the desktop app and VS Code. The VS Code panel shows no status line and no hook message; the [Longhaul display](Usage-Report#the-longhaul-display) shows Longhaul's status and its events there. claude.ai and Cowork do not install a plugin that has a `bin/` folder, and Longhaul has one.
