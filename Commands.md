Every command of the terminal command, `longhaul`; `longhaul -h` prints the full help. Inside a Claude Code session, the plugin's `bin/longhaul` runs only `inspect`, `usage`, `status`, `doctor` (with nothing after it), `advisor status`, `checkpoint save` and `-h`, and refuses the rest with a line that says to run it in a terminal.

| Command | What it does | In a session |
|---|---|---|
| `longhaul inspect [ID\|PATH] [--json]` | Where one conversation's usage went, the subagents by agent type and model included; `--json` gives one record per number, with its source | Yes, and as `/longhaul:inspect` |
| `longhaul usage [--days N]` | Each account's allowance, and the work per task and account | Yes |
| `longhaul status` | The accounts, who each is signed in as, where each may be used, the accounts this folder may use, the recorded limits, the links, the Claude Code version check and the switching mode | Yes |
| `longhaul doctor` | What is set up and what to do next, one line each with ✔, ✘ or ⚠ and the next step; it only reads ([Check the setup](Installation#check-the-setup)) | Yes, and as `/longhaul:doctor` |
| `longhaul statusline` | The status line command | Claude Code runs it |
| `longhaul statusline install [--yes]`, `longhaul statusline uninstall` | Sets Claude Code's status line to `~/.local/bin/longhaul statusline` in `settings.json`, with a copy of the file kept and the line test-run, and asks before it replaces one of yours; or puts back the line before it ([Install](Installation#install)) | No |
| `longhaul uninstall [--dry-run] [--purge] [--yes]` | Lists what Longhaul set up outside the plugin (the terminal command, its status lines, VS Code's wrapper line, auto-update) and, after a yes, removes it; `--dry-run` only lists, `--purge` also removes `~/.longhaul`; then says what stays ([Uninstall](Installation#uninstall)) | No |
| `longhaul checkpoint save [ID] [--file PATH]` | Saves the model's state; `/longhaul:checkpoint` runs it | Yes |
| `longhaul models [guide\|on\|off\|trial]` | Auto Model's mode; with nothing after it, the mode, the guide, the cap and the table ([Auto Model](Auto-Model)) | No |
| `longhaul models cap MODEL\|off` | Keeps every subagent at or below MODEL where the guide is given, or no cap | No |
| `longhaul models TYPE MODEL` | One row of the table of agent type to model (`haiku`, `sonnet`, `opus`, `fable` or `keep`), for the `on` and `trial` modes | No |
| `longhaul trial start [--days N] [--kind checkpoint\|models]` | Starts a trial on your own work, 14 days unless set ([Trials](Measurements#trials-on-your-own-work)) | No |
| `longhaul trial status`, `report [--json]`, `rate [CHAIN N]`, `stop` | Whether one is on and its sessions per half; each half's numbers and the rule's verdict; the finished chains to rate blind, or one rating from 1 to 5; an early end, its record kept | No |
| `longhaul update [status\|on\|off] [--yes]` | The running, installed and latest versions; turns Claude Code's auto-update for Longhaul on or off, after a yes ([Updates](Installation#updates)) | No |
| `longhaul advisor status` | Whether the Advisor experiment is on, and why not | Yes |
| `longhaul advisor record-probe EVIDENCE` | Records a capability probe that passed; turns nothing on | No |
| `longhaul advisor enable`, `longhaul advisor disable` | Writes, or removes, the key the Advisor's gate needs, for the probe record's version | No; `enable` only from a terminal of your own |
| `longhaul setup [NAME]` | From the installed plugin, writes `~/.local/bin/longhaul`, a launcher that runs the newest installed Longhaul; from a checkout, links it to the checkout ([Install](Installation#install)). Then signs in any account that is not signed in as its email | No |
| `longhaul add` | A new account, guided: it asks for each part and explains it, then signs it in; offers the switching question and VS Code's panel | No; in a terminal |
| `longhaul add NAME EMAIL [--dir PATH] [--repo PATH]...` | The same in one line: its own folder and one browser sign-in; with `--repo`, used only in those repositories, which are then reserved for it | No |
| `longhaul remove NAME` | Takes an account off the list; its folder and sign-in are kept | No |
| `longhaul vscode [on\|off]` | Points VS Code's Claude panel at Longhaul's accounts, or back to its own sign-in; edits VS Code's settings after a yes, a copy kept | No |
| `longhaul clear` | Forgets the recorded limits | No |
| `longhaul`, `longhaul -c`, `longhaul -r [ID]` | Runs `claude` with Remote Control on and watches it: a new conversation, the latest one, or one by id ([Account switching](Account-Switching)) | No |
| `--account NAME`, `--switch ask\|auto\|never`, `--name NAME`, `--no-rc`, `--first FILE`, `-- ARGS` | The supervisor's options; anything after `--` goes to `claude` on every launch | No |
| `longhaul pipe [--name L] [--account A] [--swap] [--switch MODE] -- ARGS` | Another program drives `claude` over stream-json, on the same accounts | No |
| `longhaul guard`, `longhaul checkpoint`, `longhaul reminder`, `longhaul account-check`, `longhaul advisor-hook`, `longhaul advisor-result`, `longhaul advisor-note`, `longhaul stop-failure`, `longhaul quota-note`, `longhaul session-end`, `longhaul precompact`, `longhaul filter` | The plugin's hooks ([Hooks](Hooks)) | Claude Code runs them |
| `longhaul autocompact-note SID TOKENS`, `longhaul autocompact-note --before SID` | Logs a compaction auto-compact made and keeps its time; with `--before`, marks the chat just before auto-compact's `/compact`, so the PreCompact line says `by=longhaul` | The hooks module runs it |
