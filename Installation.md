## Install

You need Claude Code (`claude`) and `python3` on your PATH. Longhaul is one Python file with no dependencies; nothing is pip-installed. A plugin runs code with your privileges, so read `hooks/hooks.json`, the hooks module (`hooks/index.ts`, `hooks/display.ts`, `hooks/autocompact.ts`, `hooks/accounts.tsx`, `hooks/question.ts`), `bin/longhaul`, the four `skills/*/SKILL.md` and `longhaul.py` before you install it, and `plugins/longhaul-advisor/` before you add the Advisor's plugin. Where CodeGraph or Trail-Code is installed, Longhaul also runs their init in the git repositories you open, by default (`LONGHAUL_INDEX=off` turns it off), and Trail's init writes a SessionStart hook into the repository's `.claude/settings.json`, which, committed, runs for everyone who opens a clone (see [A code index, built for you](Code-Index)).

**The plugin** installs with the two commands in the README's [Install](https://github.com/Noah-OS/longhaul#1-install), typed in Claude Code in a terminal. In the VS Code panel, type `/plugins`, add `Noah-OS/longhaul` in the **Marketplaces** tab, then install Longhaul from the **Plugins** tab with **Install for you**; or open `vscode://anthropic.claude-code/install-plugin?plugin=longhaul&marketplace=Noah-OS/longhaul` in VS Code, which takes you to the same choice. Or it runs without installing from a checkout with `claude --plugin-dir /path/to/longhaul`. In a session, `/plugin install` opens the plugin's details so you can review it and choose a scope; it does not install outright. The marketplace add needs `git` on your machine; it writes the marketplace to `extraKnownMarketplaces` in your `~/.claude/settings.json` and to Claude Code's own `~/.claude/plugins/` records, and installing records the plugin as enabled there too: Claude Code's own steps, not Longhaul's.

**The Advisor's plugin.** The [Advisor experiment](Advisor-Experiment)'s skill and agent are a second plugin in the same marketplace, `longhaul-advisor`, which declares a dependency on `longhaul`; `/plugin install longhaul-advisor@longhaul` adds it. Leave it out unless you mean to run the experiment: Longhaul's always-on cost in a session's context is about 509 tokens without it, its four skills' descriptions (estimated with `claude plugin details`; about 400 with three before 0.3.2), and `longhaul-advisor` adds about 291. The hooks that check a consultation are Longhaul's, and run whether it is installed or not.

The plugin gives you:

- `/longhaul:inspect`, `/longhaul:checkpoint`, `/longhaul:doctor` and, since 0.3.2, `/longhaul:manage`, which runs the setup commands from a chat, each after your yes ([From a chat](Commands#from-a-chat)) (the Advisor's `/longhaul-advisor:advise` comes with its own plugin, above);
- the hooks ([Hooks](Hooks)) and the hooks module: the [Longhaul display](Usage-Report#the-longhaul-display), [auto-compact](Checkpoints#auto-compact) and, since 0.3.3, the [accounts screen](Account-Switching#the-accounts-screen-accounts), `/accounts`;
- `bin/longhaul`, which Longhaul's skills run by its full path (the Advisor plugin's runs it as a bare `longhaul advisor status`: `bin/` is on the Bash tool's PATH while Longhaul is enabled). From inside a session it runs only the forms [From a chat](Commands#from-a-chat) lists, and refuses the rest.

A plugin cannot set the status line or put `longhaul` on your terminal's PATH, and its folder changes at every update, so the terminal command and the status line are two more steps, one command each in a terminal. Each release bumps the version in both `plugin.json` and `marketplace.json` (a test keeps them equal): users on a cached copy get an update only when the string changes.

**The terminal command**, for the status line, accounts, trials, Auto Model's settings and the advanced feature. `longhaul doctor` gives the line to type under *Terminal command* (`/longhaul:doctor` shows it in a chat), from the newest installed copy, such as:

```
python3 ~/.claude/plugins/cache/longhaul/longhaul/<version>/longhaul.py setup
```

Run from the installed plugin, setup writes `~/.local/bin/longhaul`, a 42-line Python launcher (its second line begins `# longhaul-launcher 1`) that runs the newest Longhaul Claude Code has installed, looked up at each run, so the command keeps working after every update. It finds that copy from the `installPath` of `longhaul@longhaul` in `plugins/installed_plugins.json`, in each Claude config folder Longhaul knows (`CLAUDE_CONFIG_DIR`, `~/.claude`, and each account's `config_dir` in `accounts.json`), absolute paths only, and runs its `longhaul.py` with `python3 -I` and your arguments. It reads only those files, writes nothing and installs nothing. With no installed copy it stops with one line:

```text
longhaul: no installed Longhaul was found. Reinstall the plugin: claude plugin install longhaul --marketplace Noah-OS/longhaul
```

Setup writes the launcher in place of an older one, a link into the plugin's cache or a link to a `longhaul.py` that is gone, and leaves any other file at that path alone. It knows its launcher by the second line, its name and version after a `#!` line of any length; a file of your own that only mentions it is yours (before 0.3.2 a mention in the first 200 bytes was enough, so setup could write over such a file and uninstall remove it). With no second subscription on the list that is all it does.

**`longhaul: command not found`.** Installing the plugin does not create the terminal command: run the setup line `/longhaul:doctor` gives in a chat under *Terminal command*, above. When `~/.local/bin` is not on PATH, setup says so and what to add to your shell's profile; for zsh, this line in `~/.zshrc` (or `~/.bashrc` for bash), then open a new terminal:

```
export PATH="$HOME/.local/bin:$PATH"
```

That doctor line says which of the two it is: no `longhaul` on PATH, or `~/.local/bin/longhaul` there but `~/.local/bin` not on PATH.

**From a checkout**, the developer's way: `python3 longhaul.py setup`, run in a git clone you keep, links `~/.local/bin/longhaul` to that checkout's `longhaul.py`, in place of the launcher. Setup from the installed plugin leaves such a link alone and says so; remove the link and run setup again to use the installed plugin instead.

**The status line**, in a terminal, once the terminal command is there:

```
longhaul statusline install
```

It sets Claude Code's status line to `~/.local/bin/longhaul statusline` in the `settings.json` of the config folder it runs under (`~/.claude`, or `CLAUDE_CONFIG_DIR`; a linked file is changed at its target), and changes nothing else in the file. First it keeps a copy of the file beside it, `settings.json.before-longhaul-statusline-<stamp>`. A status line of your own is shown, and replaced only after a yes in a terminal; `--yes` replaces it without asking, and without a terminal nothing is replaced without `--yes`. Then it test-runs the command as Claude Code would, with a sample reading: if the run fails (a non-zero exit, nothing printed, or no line within 10 seconds), it puts the file back, removes the copy and says why. A file that is not a JSON object is left alone, and so is everything while `~/.local/bin/longhaul` is missing: it prints the setup line to run first.

`longhaul statusline uninstall` undoes it, and only when the line is Longhaul's: the line in install's newest copy comes back (or none, when there was none), every other key stays as it is now, and the file as it was is kept as `settings.json.before-longhaul-uninstall-<stamp>`. When there was no `settings.json`, install keeps an empty copy, so an uninstall after the file was deleted and made again puts back no older install's line (fixed in 0.3.2). Longhaul never runs either on its own. From a chat only `statusline install --yes` and `statusline uninstall` run, through `/longhaul:manage`, after your yes in the chat ([From a chat](Commands#from-a-chat)). A line you point at `longhaul statusline` by hand works the same.

**Accounts for the VS Code panel.** To use more than one subscription in the panel, add each account in a terminal, `longhaul add` (guided) or `longhaul add work you@example.com`, which opens the browser sign-in; then `longhaul vscode on`, and reload VS Code: Cmd+Shift+P, then *Developer: Reload Window*. A tab already open keeps the process it had. `longhaul vscode off` puts the panel back on its own sign-in. From a chat, `/longhaul:manage` runs `longhaul add NAME EMAIL` and `longhaul vscode on --yes` after your yes ([Account switching](Account-Switching#the-vs-code-panel)).

**In Codex**, the plugin installs with two `codex plugin` commands and one trust step in Codex's `/hooks`: see [Codex](Codex#install).

Python 3.10 or later. The tests are under [Development](https://github.com/Noah-OS/longhaul#development).

## Check the setup

`longhaul doctor` in a terminal, or `/longhaul:doctor` in any chat, prints a checklist of what is set up and what to do next. It only reads: it writes no file and changes nothing. Each line is marked ✔ (set up), ✘ (broken) or ⚠ (half set up, or not checked), with one next step for each line that is not ✔:

- **Plugin**: installed in Claude Code, its version, and not turned off in your settings; a chat still running the copy an update replaced is told to reload.
- **Terminal command**: `longhaul` on PATH and runnable: the launcher and the version it runs, or a checkout's link and its version against the plugin's. The next step is the exact setup line to type. Accounts, switching, the status line, trials, Auto Model's settings and the VS Code panel all need it.
- **Claude Code**: its version, and whether it is in the range Longhaul has checked.
- **Updates**: whether a newer Longhaul is out, and whether Claude Code's auto-update is on for it.
- **Status line**: whether it points at `longhaul statusline`.
- **VS Code panel**: whether VS Code's settings point its Claude at Longhaul's launcher (`longhaul vscode on`); nothing to set with one subscription, or without VS Code.
- **Accounts**: who each is signed in as, and the folders each is kept for. Two accounts that sign in with the same email are one subscription, so a switch between them never helps.
- **Chats running now**: each chat's folder and account, any that runs outside Longhaul or on the wrong account, and how to fix each. A terminal chat is named by its own conversation, so the fix is `longhaul -r ID`, never a `longhaul -c` that could pick up another chat in the same folder. A conversation open in two chats at once is named too.
- **Code maps**: whether CodeGraph and Trail-Code are found on PATH and runnable. A program file that is there but not executable is ✘, with its `chmod +x` as the step. Since 0.3.5, Trail-Code's hooks left with no map are ✘ too: Trail-Code's init writes hooks in a project's `.claude/settings.json` that run `.trail/hook.cjs`, and with the `.trail/` folder gone they fail in every chat there. Doctor looks in the folder it runs in and in each project Longhaul ran Trail-Code in, and gives the command that builds the map again, or the hooks to remove.
- **Features**: the switch in force for the context reminder, the subagent reminder, auto-compact, the guard, Auto Model and its cap, and the trial.
- **Hooks**: how many hooks each event runs here, and from where: your settings, the project's, each enabled plugin; and the times Claude Code recorded for Longhaul's own in this folder's newest chat, against their 100 ms budget ([The hook budget](Hooks#the-hook-budget)).
- **Codex**: with no Codex folder, a line saying so (since 0.3.12); with one, its chats, its version, and from its `config.toml` whether Longhaul runs there and its hooks are trusted ([The doctor's Codex line](Codex#the-doctors-codex-line)).

Since 0.3.12 the first line says how many lines are to fix, for example `Longhaul 0.3.12 · nothing to fix`, and the checks are grouped: **To fix** (a core line that is not ✔, or an extra set up and broken), **Working now**, **Worth adding** (an extra not set up, drawn ⚠) and **Not for you right now** (one subscription, no VS Code, no Codex, code maps not built: a map saved no tokens in the [benchmark](Measurements)). The last line is the first step, `Next: ...`; a command to copy is on a line of its own. Before 0.3.12 the last line counted the lines set up (`9 of 11 set up. Next: ...`). The doctor reads other processes only for what a chat is, its folder and its `CLAUDE_CONFIG_DIR`, and names accounts, never their emails.

**The first chat after an install or an update** says what works now, one thing to try, and points to the doctor, once per version, in the terminal and as a pop-up:

```text
Longhaul 0.3.12 is on. Working now: checkpoints, auto-compact at 400k tokens and the read guard. Try it: /longhaul:checkpoint, then /clear. Extras: /longhaul:doctor.
```

It names only what the quick checks found working (the ones that run no program, list no process and ask no network, so the hook stays fast); when one of them is to fix, "Extras" becomes "1 to fix: /longhaul:doctor". Before 0.3.12 it said "7 of 8 quick checks pass", which read as two failures when the misses were extras.

## Updates

Installed copies update when the version changes:

```
claude plugin marketplace update longhaul
claude plugin update longhaul@longhaul
```

then `/reload-plugins` in a running chat. A chat keeps the version it started with until then.

**Word of a newer Longhaul.** Once a day, at a chat's start, Longhaul asks GitHub's API for the latest release, in the background, so no chat waits for it. The request carries Longhaul's version in its `User-Agent` and nothing else: no id, no path, no account. `LONGHAUL_UPDATE_CHECK=off` turns it off, and so does Claude Code's own `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`. A later chat's start then says, in the terminal and as a pop-up:

- when a newer release is out, once per version a day, with the update steps above. Since 0.3.3 the status line and the display's status entry also end with `update 0.3.4` (the newer version) for as long as it is out, from the same record: nothing more is sent, and the check's switch turns it off;
- when a newer version is installed than the chat runs: type `/reload-plugins`. This line comes at a compaction, a `/clear` and a resume too, since a long chat updated under it never starts again. It is a local fact, said whatever the check's switch.

**`longhaul update`** (or `longhaul update status`) shows the version this copy runs, the one Claude Code has installed, the latest release and when GitHub was asked, and whether Claude Code's own auto-update is on for Longhaul's marketplace. That auto-update is off by default for a marketplace like Longhaul's. `longhaul update on` turns it on, and `longhaul update off` turns it off: each asks first in a terminal (`--yes` changes it without asking), sets `autoUpdate` on Longhaul's entry in each account's `known_marketplaces.json`, and keeps a copy of the old file. `/plugin` > Marketplaces > Enable auto-update does the same. With it on, Claude Code updates Longhaul within about ten minutes of a session's first message and says "Plugin updated"; a chat already running loads it with `/reload-plugins`. From a chat only `update`, `update status`, and `update on --yes` or `update off --yes` run, through `/longhaul:manage`, after your yes in the chat.

## Uninstall

Undo what Longhaul set up outside the plugin first, while the terminal command still runs:

```
longhaul uninstall --dry-run
```

lists what it would remove and removes nothing:

- `~/.local/bin/longhaul`, when it is Longhaul's launcher or a link to a `longhaul.py`;
- Longhaul's status line in each Claude config folder's `settings.json`, with the line you had before put back from `statusline install`'s copy (or the key removed when you had none);
- VS Code's wrapper line, only when it is Longhaul's;
- Claude Code's auto-update for Longhaul's marketplace, turned off again.

`longhaul uninstall` lists the same, asks, and then removes them (`--yes` skips the question; with no terminal and no `--yes` it stops). `~/.longhaul`, Longhaul's records and its log, stays unless you add `--purge`. From a chat, `/longhaul:manage` runs `uninstall --dry-run` and, after your yes, `uninstall --yes`; before `--purge` it says first that this deletes `~/.longhaul`. Then remove the plugins: `claude plugin uninstall longhaul-advisor@longhaul`, if you added it, then `claude plugin uninstall longhaul@longhaul` and `claude plugin marketplace remove longhaul` (or `/plugin`). Since 0.3.2 `longhaul uninstall` names `longhaul-advisor` first where Claude Code has it installed.

**What stays**, and `longhaul uninstall` says so: Claude Code's cached copy of the plugin, which Claude Code keeps for about 14 days; the code index's lines in each repository's `.git/info/exclude` (`.codegraph/`, `.trail/`), and the maps themselves; the hook Trail's init wrote into a repository's `.claude/settings.json`; your account folders and their sign-ins; and the `.before-longhaul-*` copies of the files Longhaul changed.

## Supported platforms and versions

- **macOS**, where Longhaul was built and checked. The supervisor uses macOS pieces: notifications through `osascript`, `caffeinate` to keep the Mac awake while it runs, and the Keychain entry Claude Code keys to each account's folder.
- **Linux:** the suite passes in CI (Ubuntu, Python 3.10 and the latest 3.x, from the first release on); not used in anger.
- **Claude Code.** The supervisor reads files Claude Code writes but does not document (the running process's `sessions/<pid>.json` and the conversation's transcript); it has been checked on 2.1.295 to 2.1.310. On a newer version `longhaul` says it "has not been checked" until it has seen a real limit there: Claude runs as normal, and if Longhaul does not switch accounts at a limit, that is why. `longhaul doctor` says so too. The hooks, the shim and the skills were built against 2.1.304. The display and auto-compact need Claude Code's plugin modules (the `modules` entry in `hooks/hooks.json`).
- **Python 3.10 or later**, the oldest CI runs the suite on; standard library only; nothing is pip-installed. `python3` must be on PATH: the hooks and the plugin's `bin/longhaul` run it by name. Without it the hooks fail open (nothing is checked, nothing is put back) and the shim, which the skills run, stops with one line that says to install it (`xcode-select --install` or `brew install python` on a Mac).
- **Where the plugin loads:** the terminal, the desktop app and VS Code. The VS Code panel shows no status line and no hook message; the [Longhaul display](Usage-Report#the-longhaul-display) shows Longhaul's status and its events there. claude.ai and Cowork do not install a plugin that has a `bin/` folder, and Longhaul has one. Since 0.3.2 it also loads in OpenAI's Codex, through its own manifest ([Codex](Codex)).
