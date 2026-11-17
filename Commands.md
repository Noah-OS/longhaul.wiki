Every command of the terminal command, `longhaul`; `longhaul -h` prints the full help. Inside a chat, the plugin's `bin/longhaul` runs only the forms listed in [From a chat](#from-a-chat), and refuses the rest with a line that says to run it in a terminal. The last column says which.

| Command | What it does | From a chat |
|---|---|---|
| `longhaul inspect [ID\|PATH] [--json]` | Where one conversation's usage went, the subagents by agent type and model included, and each hook's times; `--json` gives one record per number, with its source | Yes, and as `/longhaul:inspect` |
| `longhaul inspect --agent codex [ID\|PATH] [--json]` | The same for an OpenAI Codex chat, from its rollout under `CODEX_HOME/sessions` (default: the newest); a rollout's path is read as Codex's without `--agent` ([Codex](Codex#from-the-terminal)) | Yes, and as `$longhaul:inspect` in Codex |
| `longhaul usage [--days N]` | Each account's allowance, Codex's after them, and the work per task and account | Yes |
| `longhaul status [--json]` | The accounts, who each is signed in as, where each may be used, the accounts this folder may use, the recorded limits, a sign-in that failed in a chat, the links, the Claude Code version check and the switching mode. `--json` (since 0.3.3) gives what `/accounts` draws as one JSON object and nothing else: the accounts with their sign-ins, plans, limits, 5-hour and week use, a failed sign-in and where each may be used, this chat's account, this folder's accounts, the switching mode and whether VS Code runs Longhaul's wrapper. Emails are masked (`y•••@example.com`). It only reads; exit 2 when `accounts.json` cannot be read, the object still printed with the problem | Yes |
| `longhaul doctor` | What is set up and what to do next, one line each with ✔, ✘ or ⚠ and the next step, the hooks each event runs and Codex's line among them; it only reads ([Check the setup](Installation#check-the-setup)) | Yes, with nothing after it, and as `/longhaul:doctor` (`$longhaul:doctor` in Codex) |
| `longhaul statusline` | The status line command | Claude Code runs it |
| `longhaul statusline install [--yes]`, `longhaul statusline uninstall` | Sets Claude Code's status line to `~/.local/bin/longhaul statusline` in `settings.json`, with a copy of the file kept and the line test-run, and asks before it replaces one of yours; or puts back the line before it ([Install](Installation#install)) | `install --yes` and `uninstall` |
| `longhaul uninstall [--dry-run] [--purge] [--yes]` | Lists what Longhaul set up outside the plugin (the terminal command, its status lines, VS Code's wrapper line, auto-update) and, after a yes, removes it; `--dry-run` only lists, `--purge` also removes `~/.longhaul`; then says what stays ([Uninstall](Installation#uninstall)) | `--dry-run` or `--yes`, each with or without `--purge` |
| `longhaul checkpoint save [ID] [--file PATH] [--agent codex]` | Saves the model's state; `/longhaul:checkpoint` runs it, and in Codex `$longhaul:checkpoint` runs it with `--agent codex` | Yes |
| `longhaul models [guide\|on\|off\|trial]` | Auto Model's mode; with nothing after it, the mode, the guide, the cap and the table ([Auto Model](Auto-Model)) | Yes |
| `longhaul models cap MODEL\|off` | Keeps every subagent at or below MODEL where the guide is given, or no cap | Yes |
| `longhaul models TYPE MODEL` | One row of the table of agent type to model (`haiku`, `sonnet`, `opus`, `fable` or `keep`), for the `on` and `trial` modes | Yes |
| `longhaul trial start [--days N] [--kind checkpoint\|models]` | Starts a trial on your own work, 14 days unless set ([Trials](Measurements#trials-on-your-own-work)) | No |
| `longhaul trial status`, `report [--json]`, `rate [CHAIN N]`, `stop` | Whether one is on and its sessions per half; each half's numbers and the rule's verdict; the finished chains to rate blind, or one rating from 1 to 5; an early end, its record kept | No |
| `longhaul update [status\|on\|off] [--yes]` | The running, installed and latest versions; turns Claude Code's auto-update for Longhaul on or off, after a yes ([Updates](Installation#updates)) | `update`, `update status`, and `on` or `off` with `--yes` |
| `longhaul advisor status` | Whether the Advisor experiment is on, and why not | Yes |
| `longhaul advisor record-probe EVIDENCE` | Records a capability probe that passed; turns nothing on | No |
| `longhaul advisor enable`, `longhaul advisor disable` | Writes, or removes, the key the Advisor's gate needs, for the probe record's version | No; `enable` only from a terminal of your own |
| `longhaul setup [NAME] [--relogin]` | From the installed plugin, writes `~/.local/bin/longhaul`, a launcher that runs the newest installed Longhaul; from a checkout, links it to the checkout ([Install](Installation#install)). Then signs in any account that is not signed in as its email, or only NAME; `--relogin` signs it in again even when it is signed in | `setup NAME` and `setup NAME --relogin` |
| `longhaul add` | A new account, guided: it asks for each part and explains it, then signs it in; offers the switching question and VS Code's panel | No; in a terminal |
| `longhaul add NAME EMAIL [--dir PATH] [--repo PATH]... [--fallback]` | The same in one line: its own folder and one browser sign-in; with `--repo`, used only in those repositories, which are then reserved for it; with `--fallback` (since 0.3.8), a fallback account | Yes, without `--fallback` |
| `longhaul remove NAME` | Takes an account off the list; its folder and sign-in are kept | Yes |
| `longhaul remove NAME --delete-folder [--yes] [--dry-run [--json]]` | Since 0.3.9: takes the account off the list and deletes its folder, with the sign-in and the chat history kept in it, for good. It says what goes and asks first (`--yes` answers that), and changes nothing when the folder is `~/.claude`, is used by another account, is a link, is outside your home folder, or a chat still runs on it ([Removing an account with its folder](Account-Switching#removing-an-account-with-its-folder)) Since 0.3.17 `--dry-run` says what the delete would take (the sign-in folder, its size, whether the chat history only links into `~/.claude` and stays) and deletes nothing. | No: `/accounts` or a terminal |
| `longhaul use NAME [--chat ID]` | Since 0.3.9: runs a chat on the account you name ([Choosing the account yourself](Account-Switching#choosing-the-account-yourself)) | Yes |
| `longhaul folders NAME [--add PATH]... [--remove PATH]... [--prefer PATH]... [--no-prefer PATH]... [--anywhere] [--dry-run [--json]]` | Since 0.3.6: where an account may be used, read with no option; `--add` and `--remove` change its folders, `--anywhere` drops the list; since 0.3.9 `--prefer` makes the account the first choice in a folder and `--no-prefer` takes that off ([Restricting an account](Account-Switching#restricting-an-account-to-repositories-and-reserved-folders)) Since 0.3.17 `--dry-run` says what the change would do (where the account may then be used, which folders would be kept for it, and which chats of the last 7 days would have their next message stopped) and writes nothing; `/accounts` shows the same before it applies a change. | Yes, since 0.3.8 (not `--dry-run`) |
| `longhaul fallback NAME [on\|off]` | Since 0.3.8: whether an account is a fallback, used only when no other account allowed there has room; `on` marks it, `off` makes it a normal account again ([A fallback account](Account-Switching#a-fallback-account)) | No: `/accounts` or a terminal |
| `longhaul switch [ask\|auto\|never]` | With nothing after it, the switching mode in force and where it comes from (`LONGHAUL_SWITCH`, else `~/.longhaul/config.json`, else `ask`); with a mode, saves it in `config.json` for the terminal and the VS Code panel. `--switch` and `LONGHAUL_SWITCH` still win over it ([Account switching](Account-Switching)) | Yes |
| `longhaul allow ID [--account NAME]` | Lets one chat's prompts through for 30 days on its account (or NAME), in the folder it last ran in, where other accounts keep it and the account check refused them. ID is the chat's id or its first 8 characters or more, as the refusal names it ([A chat on the wrong account](Account-Switching#a-chat-on-the-wrong-account)) | Yes, from another chat: the refused chat cannot ask its own Claude |
| `longhaul answer CHAT QID CHOICE` | Since 0.3.3: answers the question a VS Code panel chat asked at a usage limit (`~/.longhaul/questions/CHAT.json`), `move` or `wait`, `yes` or `no`, as the question offers; what the buttons in `/accounts` run. It writes the answer beside the question, and the chat's wrapper acts on it within a few seconds. Refused, with nothing written, for a chat with no open question, another question's id, a choice not offered, or a chat that has closed ([At a limit in the VS Code panel](Account-Switching#at-a-limit-in-the-vs-code-panel)) | No: the question is yours to answer |
| `longhaul vscode [on\|off] [--yes]` | Points VS Code's Claude panel at Longhaul's accounts, or back to its own sign-in; edits VS Code's settings, a copy kept. `on` asks first in a terminal, and replaces a program of your own in the setting only after a yes; `--yes` changes it without asking, and without a terminal it changes nothing without `--yes` | `vscode on --yes` and `vscode off` |
| `longhaul clear [NAME]` | Forgets the recorded limits, or since 0.3.9 one account's, and says which it forgot and until when each had been recorded; the chats waiting for one carry on within a few seconds, and since 0.3.10 the panel chats that do are named ([A limit that is over](Account-Switching#a-limit-that-is-over)) | Yes |
| `longhaul repair [--dry-run] [--yes] [--json] [--fix ID]` | Since 0.3.13: finds what is stuck or broken in Longhaul's own records (a carry-on or a question whose relay is gone, an answer with no question, a `use` choice no chat will take, a recorded limit that is not a time, a broken `accounts.json` with its JSON error's line and column, VS Code's wrapper pointing at a Longhaul that is gone) and says each in one line with what its fix does. In a terminal each fix asks first; `--yes` makes them all; `--dry-run` and `--json` change nothing. Each fix writes one log line. Since 0.3.15 `--fix ID` makes one finding's fix alone (the ids are in `--json`), and the Troubleshoot page of `/accounts` has a Fix button for each. A broken `accounts.json` is put back from `accounts.json.last-good`, kept at each change to the list since 0.3.13 | `--dry-run` and `--json` only |
| `longhaul panel [status\|pause\|resume]` | Since 0.3.15: says whether Longhaul stays in VS Code panel chats (to ask, carry on and move at a limit), or turns that off (`pause`) and on (`resume`) by setting `switch_mid_session` in `~/.longhaul/vscode.json`, its other keys kept. A change counts for the chats opened after it. The Troubleshoot page of `/accounts` has the same as a button | Yes, since 0.3.17 |
| `longhaul activity [--chat ID] [--days N] [--json]` | Since 0.3.16: what Longhaul did by itself, and why, from its own log: the account a chat started on or moved to, a message it stopped, a limit recorded or forgotten, a carry-on, a question, a checkpoint saved or put back, a compaction, a repair, a pause. Today by default, this chat first; `--json` gives `[{time, chat, what, why}]`. The Activity page of `/accounts` shows the same | Yes, since 0.3.17 |
| `longhaul`, `longhaul -c`, `longhaul -r [ID]` | Runs `claude` with Remote Control on and watches it: a new conversation, the latest one, or one by id. Since 0.3.7 a short id of 4 characters or more is expanded to the full one, and refused when several conversations or none match ([Account switching](Account-Switching)) | No |
| `--account NAME`, `--switch ask\|auto\|never`, `--name NAME`, `--no-rc`, `--first FILE`, `-- ARGS` | The supervisor's options; anything after `--` goes to `claude` on every launch | No |
| `longhaul pipe [--name L] [--account A] [--swap] [--switch MODE] -- ARGS` | Another program drives `claude` over stream-json, on the same accounts | No |
| `longhaul guard`, `longhaul checkpoint`, `longhaul reminder`, `longhaul account-check`, `longhaul advisor-hook`, `longhaul advisor-result`, `longhaul advisor-note`, `longhaul stop-failure`, `longhaul quota-note`, `longhaul session-end`, `longhaul precompact`, `longhaul filter` | The plugin's hooks ([Hooks](Hooks)) | Claude Code runs them |
| `longhaul guard`, `checkpoint`, `reminder`, `precompact`, `filter` and `models-hook`, each with `--agent codex` | The plugin's hooks in Codex, through `hooks/codex_hook.py`; `models-hook` is Auto Model's log on `spawn_agent` ([Hooks in Codex](Hooks#hooks-in-codex)) | Codex runs them |
| `longhaul autocompact-note SID TOKENS`, `longhaul autocompact-note --before SID` | Logs a compaction auto-compact made and keeps its time; with `--before`, marks the chat just before auto-compact's `/compact`, so the PreCompact line says `by=longhaul` | The hooks module runs it |

## From a chat

Inside a chat, Claude runs Longhaul through the plugin's `bin/longhaul`. It runs these forms and no other:

| Form | Note |
|---|---|
| `inspect`, `usage`, `status`, `allow`, `models`, `-h` | with whatever the command takes |
| `doctor` | with nothing after it |
| `advisor status` | the Advisor's gate, read only |
| `checkpoint save` | the checkpoint skill's save |
| `add NAME EMAIL [--dir DIR] [--repo PATH]...` | the sign-in opens in your browser |
| `setup NAME`, `setup NAME --relogin` | one account, by its name |
| `remove NAME` | |
| `switch`, `switch ask\|auto\|never` | |
| `vscode on --yes`, `vscode off` | |
| `statusline install --yes`, `statusline uninstall [--yes]` | |
| `update`, `update status`, `update on --yes`, `update off --yes` | |
| `clear` | with nothing after it |
| `uninstall --dry-run [--purge]`, `uninstall --yes [--purge]` | |

**`/accounts`**, since 0.3.3, is the same for the accounts with buttons: a pane of the plugin's hooks module that lists the accounts and runs `setup`, `add`, `remove`, `switch`, `vscode on --yes`, `vscode off` and `clear` itself, one at a time, when you press a button; it reads `status --json`. It is also where you answer the question at a usage limit in the VS Code panel ([The accounts screen](Account-Switching#the-accounts-screen-accounts)).

**`/longhaul:manage`** is the skill for the ones that change something. Ask in your own words, for example "add my work account" or "set switching to ask". Claude shows the exact command and says what it changes, and runs it only after your yes in the chat: one yes, one command. Claude Code's own permission prompt is not enough, since the VS Code panel can run in a mode that approves Bash by itself. Where a command asks in a terminal, its `--yes` stands for your yes in the chat. Before `uninstall --yes --purge` it says first that this deletes `~/.longhaul`. No password, code or token passes through the chat: `add` and `setup` open the browser sign-in, as from a terminal.

**What stays in a terminal.** The refusal says which forms run from a chat, and to ask you to run the rest in a terminal:

- the guided forms that wait for typed answers: a bare `add`, and a bare `setup`, which signs in every account at once;
- the forms that ask first in a terminal, without their `--yes`: a bare `vscode` or `vscode on`, `statusline install`, `update on` and `update off`, and a bare `uninstall`;
- the status line itself (a bare `statusline`), which Claude Code runs;
- starting a chat: `longhaul`, `-c`, `-r`, and `pipe` and `wrap`, which start a Claude of their own; in VS Code the panel already runs the chat on the right account;
- the trials (`trial ...`): a chat must not know or set its own arm;
- `advisor record-probe`, `enable` and `disable`, which set the Advisor's gate;
- `answer`, since 0.3.3: the question at a limit is yours, so Claude must not answer it for you. The buttons in `/accounts` run `longhaul.py` themselves;
- the hooks, which Claude Code and Codex run themselves.

In Codex the skills run the same `bin/longhaul`, so the same forms hold there.
