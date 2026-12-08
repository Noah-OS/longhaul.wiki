## Advanced, experimental: carry on across your subscriptions (opt-in)

> [!WARNING]
> Off unless you turn it on, and experimental: the supervisor's behaviour at a real usage limit, after a real crash and across a real account change has been exercised against a fake Claude and in short live checks, one of them at a real weekly limit on Claude Code 2.1.310 (the stop, the question, the move), not yet end to end on long real sessions (see [Limitations](Limitations)). It moves one person's own conversation between that person's own subscriptions, never an account between people; read your subscriptions' terms and decide for yourself.

If you have more than one Claude subscription, `longhaul`, the terminal command, not the plugin, runs `claude` in your terminal with Remote Control on and watches it. At a usage limit it closes Claude, and then:

- `--switch ask`, the default: it asks in that terminal whether to move the conversation to the other account. On `y` it reopens the conversation there with a "carry on" message; on `n`, Enter, or no answer by the reset, it waits for the reset and carries on where it was. Since 0.3.2 it never moves a chat early, before the limit: to ask, it would have to close Claude first, and a chat followed from a phone would be gone while it waited. Since 0.3.3, when every account allowed here is at its limit and another one resets before this one, it asks once instead: "Every account is at its limit. Pro resets first, at 14:00. Carry on there then?" On `y` it waits for that account and reopens the conversation there with a carry-on message; on `n`, Enter, no answer by that reset, or with no terminal, it waits for this account, as before. Nothing is asked when this account resets first, or when the other is signed in as someone else. In the VS Code panel, `ask` asks in Longhaul's pane, `/accounts` ([below](#at-a-limit-in-the-vs-code-panel)).
- `--switch auto`: it moves without asking, and early when an account is nearly full and Claude is idle. With every account at its limit it waits for the first one to reset and carries on there.
- `--switch never`: it always waits for this account's reset, and carries on there. Since 0.3.18 `wait` is another word for it, wherever a mode is given, and is saved as `never`.

`LONGHAUL_SWITCH` sets the mode without the flag, and the answer the guided `longhaul add` saves in `~/.longhaul/config.json` sets it for the terminal and the panel both. Since 0.3.2 `longhaul switch` shows the mode in force and where it comes from, and `longhaul switch ask`, `auto` or `never` saves one there, the file's other keys kept; the flag, then `LONGHAUL_SWITCH` (and, for the panel, `"switch"` in `~/.longhaul/vscode.json`) override that answer. Where no one can be asked, ask acts as never: `longhaul pipe` (another program driving `claude` over stream-json) moves a session only when the driver passes `--swap` and the mode is `auto` (`--switch auto` before `--`, or `LONGHAUL_SWITCH=auto`). The VS Code panel, through the `longhaul-vscode` process wrapper, stays in each chat, in every mode, unless `"switch_mid_session": false` in `vscode.json` turns that off. There, since 0.3.3, `ask` asks in a pane and moves only on your answer, `auto` moves without asking, and `never` carries on at this account's reset ([At a limit in the VS Code panel](#at-a-limit-in-the-vs-code-panel)). Nothing moves without an explicit auto or your answer.

**Each account is its own claude.ai sign-in.** A chat that moves to another account takes that account's connectors and artifacts, not the first one's: a connector may ask you to sign in again, and an artifact the first account owns may be read-only from the second.

**What the accounts share.** Your history, memory, settings, skills, plugins and MCP servers are one set for every account. Since 0.3.23 an MCP server added, changed or removed on any account (`claude mcp add`, `claude mcp remove`), user-scope or a folder's own, reaches all of them, `~/.claude.json` included, before the next chat starts; before, servers went one way, from `~/.claude.json` to the account a chat started on. Only the servers' settings (`mcpServers`) are shared. To tell a removal from an addition, Longhaul keeps the servers as last shared in `~/.longhaul/mcp-shared.json` (0600): each name and a hash of its settings, never the settings, which may hold a token. When two accounts changed one server differently, the file saved last wins; a server changed on one account and removed on another is kept as changed. The first chat after the update joins every account's servers and removes none. A folder opened only on another account gets its servers only, not its trust: Claude Code asks once. Sign-ins to remote servers (OAuth via `/mcp`) and claude.ai connectors stay per account, as Claude Code keeps them.

**Which connector or sign-in each account lacks.** Since 0.3.24 `longhaul connections`, in a terminal, shows where each claude.ai connector and each server sign-in is, so you can add or sign in to each once per account; it copies nothing and changes no setting. It runs `claude mcp list` on the default sign-in and on each account (each folder once), all at once and from an empty folder, so no project's servers are read. That command connects to each server to check it, so it takes a while: up to 90 seconds an account, and an account that takes longer, or fails, is named and left out. The report lists the connections missing on some account first, then those that need a sign-in or fail on one, then the rest on one line ("fine on every account: Claude Docs, Linear"); it says which accounts sign in as one email, and so hold the same connectors, and where to add a connector (claude.ai → Settings → Connectors, signed in as that account) or sign in (`/mcp` in a chat on that account). A connector numbered differently on two accounts, "شات (2)" on one and "شات (3)" on the other, is shown as one: "شات (2) / شات (3)". Only names and states are shown or kept, never a server's command or address. `--json` gives the same as JSON. The result is kept in `~/.longhaul/connections.json` (0600), and `longhaul doctor` says under Accounts when you last checked and how many connections are not on every account, from that file, without running `claude`. A chat's Claude cannot run it.

A conversation resumed by id (`longhaul -r ID`, a resumed `longhaul pipe` session, a panel chat reopened by id) starts on the account it last ran on in ask and never, unless `--account` names another; with no record of where it ran, or in auto, Longhaul picks. The record is the session's file under `usage/sessions/`, which the status line, the panel wrapper, `longhaul pipe` and the supervisor itself (at the end of each launch) keep, so a terminal session without the status line is remembered too; a panel chat that was new keeps its place once the status line or the relay has recorded it. In `longhaul pipe` and the panel the last account is used only if it is still signed in as its email (and, for pipe, managed); otherwise Longhaul picks as before. If that account is at its limit, `longhaul -r` in ask (since 0.3.4) first asks whether to start on another account with room: "Pro is at its weekly limit until Wed 23:01. Start this conversation on Max instead?" `y` opens it there, and the next `longhaul -r` starts there too; `n`, no answer or no terminal waits for the reset, and `q` stops. In never it waits, or start it with `--account`. The panel, which has no `--account`, asks at once in its pane in ask ([At a limit in the VS Code panel](#at-a-limit-in-the-vs-code-panel)); in never, or with `"switch_mid_session": false`, it sends a notification that the chat stays on the account at its limit. Since 0.2.8, `--account` naming an account Longhaul has at its limit says so ("NAME is at its limit until HH:MM; picking an account") and starts on another; before, it moved without a word. Longhaul also reopens the conversation after a crash, with a countdown that grows each time, and when a Remote Control link stays lost, and gives up after a few.

### Setting it up

Each account needs its own folder with its own sign-in. **`longhaul add`, with nothing after it, in a terminal,** asks for each part and explains it: the name, the email, where its sign-in lives (a new folder is offered when the default exists already), and the folders it may be used in. It then shows a summary to confirm, opens the browser sign-in, and asks whether to add another. With two accounts or more it asks once whether to switch accounts by itself at a usage limit, and keeps the answer (`longhaul switch` changes it later). Last, it offers to set up VS Code's Claude panel (below). Ctrl-C stops it, and nothing unconfirmed is written.

The one-line form is unchanged: `longhaul add NAME EMAIL` makes the folder (`~/.claude-<name>`, lower-cased: `~/.claude-pro` for `Pro`), signs it in once in the browser, and accepts only that email for it from then on. `longhaul setup [NAME]` signs in again any account that is not signed in as its email, and links `~/.local/bin/longhaul` so that `longhaul` works from any folder; `longhaul setup NAME --relogin` signs one in again even when it is. From a chat, `/accounts` does the same with buttons ([below](#the-accounts-screen-accounts)), and `/longhaul:manage` runs `add NAME EMAIL`, `setup NAME`, `remove NAME`, `switch` and `vscode on --yes` after your yes in the chat; the guided `add` stays in a terminal ([From a chat](Commands#from-a-chat)). `longhaul status` shows the accounts, who each is signed in as, where each may be used ("only in ..." or "anywhere"), the accounts the current folder may use (or that none may), the recorded limits, the links, the Claude Code version check and the switching mode in force. `longhaul doctor` checks the same, and names the chats running now on the wrong account or outside Longhaul, with the fix for each ([Check the setup](Installation#check-the-setup)). Then `longhaul` for a new conversation, `longhaul -c` to continue the latest, `longhaul -r [ID]` to resume one, `longhaul --account Pro` to start on an account; anything after `--` goes to `claude` on every launch. `longhaul -h` lists the rest.

### The accounts screen, `/accounts`

Since 0.3.3, `/accounts` in a chat, in the terminal or in the VS Code panel, opens Longhaul's pane, as `/mcp` opens its list of servers. Roughly:

```text
Longhaul accounts

› work   max · signed in · week 41%   (this chat · only in ~/work)
  Pro    pro · at its limit until Fri 02:00
  + Add account
  Settings (at a limit: Ask me first · VS Code panel: on)

Here, in ~/work/client: work may be used.
↑ ↓ to move · Enter to open · Esc to close
```

Each account's line gives its plan, its sign-in ("signed in", "NOT signed in", "signed in as someone else", "sign-in failed" or "could not check"), its limit or its week's use, and where it may be used. Enter opens a line's page:

- **An account's page:** its plan and sign-in, its 5-hour and week use with their resets, its limit, a failed sign-in, where it may be used, its email, masked (`y…@example.com`), and its folder. **Sign in again** runs `longhaul setup NAME --relogin`; it is **Sign in** (`setup NAME`) for an account that is not signed in or is signed in as someone else, and `setup NAME --relogin` again after a failed sign-in. **Remove** asks first ("Remove work from Longhaul's list? Its folder and sign-in stay.") and runs `remove NAME`. Below them, since 0.3.6, **Folders**: "anywhere", or each folder the account is kept to, with a **Remove** button; an **Add a folder** field (starting with `/` or `~/`) and its **Add folder** button; and **Anywhere**, which drops the list. They run `folders NAME --remove PATH`, `--add PATH` and `--anywhere` ([below](#restricting-an-account-to-repositories-and-reserved-folders)). When other accounts keep every folder, the page says so in a warning and the account's line says "used nowhere". Below Folders, since 0.3.8, whether it is a **fallback** ("Fallback: used only when no other account allowed here has room", or "Normal account") and the button that turns it the other way, **Use as fallback** or **Use as a normal account** (`fallback NAME on`, `off`; [below](#a-fallback-account)); a fallback's line says "fallback". Since 0.3.9 the page has three more buttons: **Use for this chat** (`use NAME --chat ID`), shown when this chat can run on that account; **Forget its limit** (`clear NAME`), shown while a limit is recorded for it; and, under Remove, **Remove and delete its folder**, which asks a second time and then runs `remove NAME --delete-folder --yes`.
- **+ Add account:** the name, the email and, if you want, the folders it may be used in ("only in", split by commas, each starting with `/` or `~/`), checked in the pane before it runs `add NAME EMAIL --repo PATH...`.
- **Settings:** what a chat does at a usage limit, **Ask me first**, **Move automatically** or **Stay and wait** (the modes `ask`, `auto` and `never`: `switch MODE`, saved as `longhaul switch` saves it). Since 0.3.20, under the choice, a line says what this chat would do at a limit now, for example "Now: at a limit, this chat asks you before moving to Pro. With no answer, it waits for work's reset.", and one says where the choice comes from: set there (saved in `~/.longhaul/config.json`), the default, or `LONGHAUL_SWITCH` in the environment, which wins over it. In a VS Code panel chat the sentence follows the panel's own mode, and a line names that mode where it differs, set by `"switch"` in `~/.longhaul/vscode.json`. Then the VS Code panel on Longhaul's accounts, **Turn on** or **Turn off** (`vscode on --yes`, `vscode off`; then reload VS Code); and **Forget recorded limits** (`clear`).

**With one subscription** (no `~/.longhaul/accounts.json`), since 0.3.21 `/accounts`, `longhaul status`, the doctor, the status line, Activity and the notifications all call Claude Code's own sign-in the **default sign-in**, with "default sign-in (~/.claude)" on its page; before, `status` and `/accounts` called it "Max" whatever the plan, and its 5-hour and week use did not show there. Its page offers what works for it: forgetting its limit, and **+ Add account** for a second one; a failed sign-in is signed in again with `/login`. Longhaul's files key it `main` (`longhaul clear main`; `clear Max` still works for a limit an older version recorded). Since 0.3.22 `add`, the guided `add` and **+ Add account** refuse `main` as a new account's name, and in `auto` the message sent after its reset reads "The default sign-in account hit its session limit, so longhaul waited for it to reset and reopened this conversation on it.", as in `ask` and `never`; the panel's notification says "default sign-in is at its limit; the panel chat carries on with it at 14:00."

Since 0.3.19 each account's row fits 80 columns: its plan, sign-in and limit on one line, and "this chat", its fallback mark and where it may run on the line under it ("only in 3 folders" where the folders do not fit; its page names each). Facts are in normal weight, dim only for hints. `LONGHAUL_PLAIN=1` draws words for a screen reader where the pane, the doctor and the status line draw marks: OK, Failed and Warning first, commas in place of ` · `, and no `›` on the focused line. The pane reads `longhaul status --json` when it opens and after each action. Since 0.3.18 it first draws the accounts from `status --json --no-check`, which checks no sign-in and answers at once, each sign-in "checking…", and fills the sign-ins in when the full read has checked them; if that check fails, the list stays and says why. It runs `longhaul.py` itself, by its arguments and never through a shell: the same commands `/longhaul:manage` runs in words. One action at a time; its result shows on the page it ran from, with the last lines of its output, every email in them masked. A sign-in opens the browser, as from a terminal, and waits up to 10 minutes. What you type in the pane goes to that command, never to Claude, and a password or a code is typed only in the browser. The arrow keys and Tab move, Enter presses, and Escape goes back to the list, or closes the pane from the list; each page has a **Back** button too, for where Escape is the panel's own. On the phone, over Remote Control, the pane shows the list alone, with "To add, sign in or remove an account, manage accounts from the computer." Where the pane cannot be shown at all, `/accounts` says why and names `/longhaul:manage`. An action cut off by a reload of the plugin shows as not known, and the rows are read again.

**A failed sign-in marks its account** (since 0.3.3). When a turn of the main conversation stops on `authentication_failed` or `oauth_org_not_allowed`, the StopFailure hook keeps the chat's account and the time in `~/.longhaul/sign-in-failed.json`: the account whose folder is the chat's `CLAUDE_CONFIG_DIR`, or, with none set, the account on `~/.claude`, else `main`. A folder no account on the list has keeps nothing. Its line in `/accounts` says "sign-in failed", and its page says when and offers **Sign in**; Since 0.3.24 `longhaul status` says under it "its sign-in was refused at 14:05, so Longhaul passes it over while another account can be used, until it replies again or is signed in again: `longhaul login NAME`" (also `sign_in_refused` in `status --json`, and the doctor warns of it). The mark goes once a reply comes on the account (since 0.3.24 a reply only: a chat's cost that rose there, or the panel's own reply, not the status line's next reading, which may come after a refused turn too), or when `longhaul login` or `longhaul setup` signs it in as its email.

**A refused sign-in moves the chat off it** (since 0.3.24). The email check alone misses an account whose sign-in is right but refused, for instance `oauth_org_not_allowed` when its organization does not allow it. Between turns, as at a usage limit: in `auto` the chat moves to another account and carries on the message that failed; in `ask` a question offers the move (in the terminal, and in the VS Code panel's pane: **Move and carry on** or **Stay**); in `never`, or with no account to move to, it stays and says so once, with `longhaul login NAME`. While the failure is news, every choice of an account passes it over while another can be used, even one at its limit, since a wait beats a chat whose every message fails; with nothing else left, it is tried again. The status line says `personal sign-in refused · move to work? /accounts` while that question waits. Before 0.3.24 the failure was only marked: a move at one account's limit could send chats to an account whose API refused every turn, and nothing moved them off.

### Restricting an account to repositories, and reserved folders

`longhaul add NAME EMAIL --repo ~/work/client` (repeat `--repo` for more), or add `"repositories": ["~/work/client"]` to that account in `~/.longhaul/accounts.json` by hand.

Since 0.3.6, **`longhaul folders NAME`** says where an account may be used and changes it without a hand edit:

- With no option it only reads.
- `--add PATH` adds a folder (repeat it). The path is kept as written, `~` included; it must be absolute, and one that does not exist yet is kept with a note.
- `--remove PATH` takes one off, matched by real path.
- `--anywhere` drops the list.
- `--prefer PATH` (since 0.3.9) makes the account the first choice in that folder, and `--no-prefer PATH` takes it off ([below](#choosing-the-account-yourself)).
- `--keep PATH` (since 0.3.25) keeps a folder for the account while it stays usable everywhere else, and `--no-keep PATH` takes it off ([below](#a-folder-kept-for-some-accounts)).
- `--dry-run` (since 0.3.17), with any of these, says what the change would do and writes nothing: where the account may then be used, which folders would be kept for it, and which chats running now or started in the last 7 days would have their next message stopped. `/accounts` shows the same and waits for **Apply**.

Taking the last folder off has the same effect as `--anywhere`. An unknown account, a relative path or a `--remove` that matches nothing writes nothing (exit 2). `/accounts` does the same with buttons on each account's page. Since 0.3.8 `/longhaul:manage` runs it too, each change after your yes in the chat.

An account with the list is used only in those repositories and the ones inside them, compared by real path: a symlink to one counts, a symlinked folder inside one that leads elsewhere does not.

**A folder an account's list names is reserved for it.** Since 0.2.1, only the accounts whose lists name a repository, or a folder above it, are used there; an account allowed anywhere is not. So with a `work` account kept to `~/work` and a `personal` account allowed anywhere, a chat in `~/work/client` runs on `work` alone and never spends personal tokens, and at `work`'s limit Longhaul waits for its reset instead of moving the work. Elsewhere, the accounts allowed anywhere are used. Outside them Longhaul never starts, resumes or moves a conversation on it, whatever `--account` or the session's record says: `--account` naming it there is refused with exit 2 and one line; a conversation that last ran on it is picked up on an allowed account, and Longhaul says so; with no account allowed it stops before starting Claude with one line naming the folder and each account's list (exit 1), and the VS Code panel refuses the chat with a notification instead of running Claude unchanged. A value that is not a list of absolute paths allows the account nowhere, and `longhaul status` says so. An `accounts.json` that cannot be read refuses rather than falling back to one unrestricted account: `longhaul` and `pipe` exit 2 with the reason, the panel refuses the chat, and `status` shows it; a missing file works as before. An account without the list may be used anywhere but in the folders another account's list reserves.

**`/` on a list reserves every folder.** An account added beside it with no list is then used nowhere. Before 0.3.6 nothing said why, and `--account` named the wrong cause. Now:

- `add` says it in one line.
- `longhaul folders`, `status`, `/accounts` and the doctor name the accounts that keep it out.
- `--account` names the accounts the folder is kept for.
- `status --json` gives them as `kept_out_by`.

Adding a folder to that account shares the folder with the `/` accounts, while `/` stays on their lists. Taking `/` off their lists gives the folders back to the accounts with no list.

`longhaul status` shows each restricted account's list; an account whose list holds `/` is shown as "everywhere (its folders include /)" since 0.3.7. `longhaul remove NAME` also clears the account's recorded limit and its sign-in failure, and keeps the usage ledger and its folder. The repository is the folder Longhaul runs in, taken up to the nearest folder with a `.git`. The log names the account and the repository, never an email it did not name before.

**When a kept folder's accounts are all at their limit**, `longhaul` in a terminal, in `ask`, asks before it waits for their reset whether to run the conversation on another account:

```text
longhaul The account kept for ~/work/client (work) is at its limit. Run this conversation on personal here? (y: run on personal, n: wait for work, q: stop). With no answer longhaul waits and carries on with work at 15:43.
```

It offers only an account allowed anywhere, never one kept for other repositories, that is not at its limit and is signed in as its email. On `y` it runs the conversation there, and allows that chat on that account in that folder for 30 days, as `longhaul allow` does (below), so its prompts go through. On `n`, Enter, or no answer by the reset, it waits, and nothing moves. `auto` never runs a kept folder's chat elsewhere, and `never` asks nothing: both wait for the reset.

### A folder kept for some accounts

Since 0.3.25 an account can keep a folder without being limited to it: `longhaul folders A --keep ~/client-app` and `longhaul folders B --keep ~/client-app` make a chat in `~/client-app`, or in a folder inside it, run only on A or B, and wait for the first reset when both are at their limits; no other account is used there. A and B stay usable everywhere else, for example when another account reaches its limit. A list reserves a folder the same way, but also limits its account to the folders it names, so before 0.3.25 a folder could not be given to two accounts that still cover for a third elsewhere, nor could a second account be let into a folder another account's list reserves without limiting it to that folder: `longhaul folders personal --keep ~/work` now lets `personal` run in `~/work` beside the account kept to it, and anywhere else. `--no-keep PATH` takes one off, matched by real path. The home folder or above it is refused, since it would keep every folder; so is a folder the account may not be used in. It is kept in `accounts.json` as `"kept": ["~/client-app"]`, as written. Every check that reserves a folder reads it too: choosing an account at launch and at a limit, the refusal of a prompt sent on another account, `longhaul use`, `longhaul allow`, the doctor and `--dry-run`, which says which chats running now, or started in the last 7 days, would stop at their next message. `longhaul folders NAME` and `longhaul status` say what each account keeps ("keeps ~/client-app: a chat there runs only on A or B"), and the doctor names an entry that keeps nothing. `/longhaul:manage` runs it after your yes. `/accounts` does not show kept folders yet.

### Choosing the account yourself

Since 0.3.9 you can say which account a chat runs on, and which account a folder takes first.

- **`longhaul use NAME`**, run from inside a chat, runs that chat on NAME; `--chat ID` names another chat, and is needed from a plain terminal. A VS Code panel chat moves the next time Claude is idle in it; any other chat starts there when it is next opened. In `/accounts`, the button is **Use for this chat**.
- It refuses, with nothing changed, an account that is not allowed in the chat's folder, is at its recorded limit, or is not signed in as expected.
- It is no lock. At a usage limit the switching mode decides, as for any chat.
- **`longhaul folders NAME --prefer PATH`** makes NAME the first choice for a new chat in PATH or a folder inside it, and for a chat there that moves at a limit, while NAME has room. `--no-prefer PATH` takes it off. `longhaul status` and `longhaul folders NAME` show it.

`/longhaul:manage` runs both, each after your yes in the chat.

### A limit that is over

Longhaul records a limit with the reset time Claude Code gave, and waits for that time. An account can be reset before it. Since 0.3.9:

- **`longhaul clear NAME`** forgets one account's recorded limit, and `longhaul clear` forgets them all and says which, and until when each had been recorded. In `/accounts`: **It has room: forget this limit** on the account's page (0.3.9: **Forget its limit**). Since 0.3.10 `clear` names the panel chats that carry on because of it, or says that none does, and the pane shows a limit with when it was seen: "limit until 14:00 (in 2 h), seen 11:52".
- **The chats waiting for it carry on** within a few seconds, in the panel and in a terminal: on the chat's own account in every mode, and to another account as the switching mode says, so `ask` still asks first.
- **A reply on the account after the limit forgets the record**, and so does a sign-in started in a chat on an account with no email on Longhaul's list.
- A limit reset early that no chat has replied on since is still not noticed by itself. `longhaul status` names the command under a limited account.

### Removing an account with its folder

`longhaul remove NAME` takes the account off the list and keeps its folder and sign-in. Since 0.3.9, **`longhaul remove NAME --delete-folder`** deletes the folder too, with the sign-in and any chat history kept in it, for good.

- It says what goes and asks first; `--yes` answers the question.
- It changes nothing when the folder is `~/.claude`, is used by another account, is a link, is outside your home folder, or a chat still runs on it, and says why.
- In `/accounts`: **Remove and delete its sign-in folder…** (0.3.9: **Remove and delete its folder**), which asks a second time. A chat's `/longhaul:manage` does not run it: a deletion that cannot be undone is yours to make.
- Longhaul does not sign the account out. On a Mac the sign-in Claude Code keeps in the Keychain may remain.
- `longhaul doctor` names the `~/.claude-*` folders no account uses, with their sizes.

### A cap per account

Since 0.3.23, `longhaul cap NAME PERCENT` lets your chats use at most that share of an account: one number, for both its 5-hour window and its weekly one. `longhaul cap work 25`; `longhaul cap work 50` raises it; `longhaul cap work off` removes it; `longhaul cap` lists each account's cap and where it stands now ("work: cap 25% (now 18% of its week)"). The account's page in `/accounts` says the same ("Cap: 25% (now 18% of its week)", "Cap: 25%, at it until Fri 02:00 (in 2 d 4 h), now 30% of its 5 hours", "Cap: none") with **Cap at 25%**, **Cap at 50%**, **Cap at 75%** and **Remove the cap**, and its row says "capped until Fri 02:00" while it is at it. A chat's own Claude cannot set it: like the fallback mark, it changes in a terminal or with the buttons.

**At its cap, an account is treated as at its limit until that window resets**: strict, by the owner's choice. No new chat starts on it, `longhaul use` refuses it, **Use for this chat** is not offered, and a chat on it leaves it between turns, once Claude is idle and no background agent works, by the switching mode:

- `auto` moves the chat to an account with room, with no carry-on message, since nothing was cut off.
- `ask` asks first: "work is at its cap (25%) until Fri 02:00. Move this chat to personal now?", in `/accounts` with **Move now** and **Wait for the reset (Fri 02:00)**.
- `never` waits for the reset. In a terminal, Claude closes once idle and reopens at the reset; in the VS Code panel, the next message you send is held, not sent to Claude on the capped account, until the reset, or until you move the chat or change the cap. One notification says when it goes and how to send it sooner (`longhaul cap work off`).

When every account is at its cap or its limit, the chat waits for the first one free, as at a limit. Raising or removing the cap frees the account at once, with no `longhaul clear`. `status`, `status --json` (`cap` and `capped_until` for each account; `use_here` can be `"capped"`) and the doctor show it.

The limits: the cap is checked from the status line's reading, written after each request, so a long turn can pass it by a little; a capped account waits for its window's reset, which can be days for the weekly one; and the default sign-in with no list of accounts has no cap. Since 0.3.24, while a cap's question is open, the status line and the status entry say the cap: `personal at cap 25% · move to work? /accounts` (0.3.23 said "at limit").

### A fallback account

Since 0.3.8, an account can be a **fallback**: one used only when no other account allowed in that folder has room. That suits a work subscription you allow everywhere but want spent last.

Without the mark, Longhaul picks among the accounts allowed here that are not at a limit. It takes one that is not nearly full first, and among those the one whose unused allowance expires soonest. So an account whose week resets sooner can take a chat while another account still has plenty of room. A fallback changes that:

- **At a limit** the chat moves to a normal account with room, even when the fallback's allowance expires sooner. It goes to the fallback only when every normal account is at its limit or not allowed there.
- **The early move** off a nearly full account (in `auto`) never goes to a fallback.
- **A chat on a fallback stays there** when a normal account has room again. Nothing moves it back; a later limit picks again.
- **With every account at its limit**, the first reset still wins. At the same reset, a normal account goes first.
- **A new chat** starts on a normal account when one has room.

Set it in `/accounts`: open the account and press **Use as fallback**, or **Use as a normal account** to undo it. In a terminal:

- `longhaul fallback NAME` says whether an account is a fallback.
- `longhaul fallback NAME on` marks it, and `off` makes it a normal account again.
- `longhaul add NAME EMAIL --fallback` marks a new account at once.

It writes `"fallback": true` on the account in `~/.longhaul/accounts.json`, keeping the other keys and the accounts' order. Any other value counts as a normal account. `longhaul status` shows "fallback:" under the account, `status --json` gives `fallback`, the doctor writes "(fallback)" after its name, and the account's line in `/accounts` says "fallback". A chat's `/longhaul:manage` does not run it: the plugin refuses it, so the mark changes only with the button or in a terminal.

### A chat on the wrong account

The supervisor and the panel's wrapper pick the account when a chat starts. A chat that began elsewhere, in a plain `claude`, or in a VS Code tab whose process started before the panel went through Longhaul, never passed through them. The plugin's prompt hook, `longhaul account-check`, catches it: in a folder that `accounts.json` keeps for some accounts, it refuses each prompt of a chat on any other account, by the chat's `CLAUDE_CONFIG_DIR` (unset is `~/.claude`, the default sign-in). Nothing is sent, and you are told how to fix it:

```text
Longhaul: ~/work/client is kept for work, and this chat runs on personal. Nothing was sent. Close this chat and open it again (in a terminal: longhaul -r 1a2b3c4d), so it starts on work, or allow this chat on personal here: longhaul allow 1a2b3c4d (in a terminal, or ask Claude in another chat to run it).
```

It is one log line and a pop-up in the [display](Usage-Report#the-longhaul-display). Only the session's id and folder are used, never the prompt's text. A folder no account keeps is never refused, and whatever the hook cannot read (no `accounts.json`, one it cannot parse, its own error) lets the prompt through. It is the plugin's, so it works without the terminal command once `accounts.json` exists.

**`longhaul allow ID [--account NAME]`**, since 0.3.2, lets one refused chat's prompts through on its account, in the folder it last ran in, for 30 days. ID is the chat's id, or its first 8 characters or more, as the refusal names it. The account is NAME, else the one Longhaul's record says the chat runs on (the refusal notes it). The refusal names the command only for a chat on an account Longhaul knows, that may be used in that folder at all, and whose transcript is there to name the folder; `allow` refuses, and writes nothing, for an unknown chat or account, or an account kept for other repositories. A folder no account keeps, or one the chat's account keeps itself, needs nothing, and it says so. The allowance is per chat, never per folder: the folder stays kept, and keeping folders is still `accounts.json`'s job. It is kept in `~/.longhaul/allowed.json` (the chat's id, the account, the folder and the time; the newest 200). The refused chat cannot ask its own Claude, so `allow` runs in a terminal or from another chat, where Claude runs it on your word.

### The VS Code panel

**`longhaul vscode`** (or `longhaul vscode on`) points VS Code's Claude panel at Longhaul's accounts: it sets the panel's process wrapper (`claudeCode.claudeProcessWrapper`) to `longhaul-vscode` in VS Code's user settings, as VS Code writes them: comments and trailing commas are kept, one line is added, a copy of the old file is kept, and nothing changes without a yes. `longhaul vscode off` takes the line out, and the panel uses its own sign-in again. From then on every chat the panel starts runs on the account Longhaul picks for its folder; a tab already open keeps the process it had, so close it and open it again. A chat the panel cannot place on an allowed account is refused with a notification, never run unchanged on `~/.claude`.

**One conversation, one window.** Two windows on one conversation both write to it, and Remote Control jumps between them. So `longhaul -r ID` refuses a conversation still open in the VS Code panel or another window, and since 0.2.6 the panel refuses to reopen a conversation a terminal is running:

```text
This conversation is already open in a terminal (process 41234). Close it there first, then open it here again.
```

Both checks read Claude Code's own records of its running processes (`sessions/<pid>.json`), in the default folder and every account's. `longhaul doctor` names a conversation open in two chats at once.

**A chat open twice no longer misleads the panel** (fixed in 0.3.2). When one chat ran in the panel and, as a plain `claude --resume`, in a terminal on another account, the terminal copy's limit stop was written into the same conversation and taken for the panel's: the panel's account was recorded as limited, and the chat was left where it was. The panel now acts only on a limit stop its own Claude showed in its stream. A stop that only another copy wrote is left alone: nothing is recorded as limited, nothing moves, and a notification says the chat seems open twice and to close the other copy.

### At a limit in the VS Code panel

Since 0.3.3 the panel keeps the work going at a usage limit. Longhaul's wrapper stays in each panel chat to ask and to carry on, in every mode, with nothing to set. To turn that off, run `longhaul panel pause`, or press **Pause Longhaul in panel chats** on the **Troubleshoot** page of `/accounts` (since 0.3.15); `longhaul panel resume` turns it back on, and `longhaul panel` says which is in force. Either sets this key in `~/.longhaul/vscode.json` and keeps the file's other keys; writing it by hand still works:

```json
{"switch_mid_session": false}
```

The panel then runs Claude alone: at a limit there is no question, no carry-on and no move. It counts for the chats opened after it. Only `false` itself turns it off; any other value keeps the default, and `longhaul status` and `longhaul doctor` name it.

**`ask`.** At the limit the wrapper writes the question to `~/.longhaul/questions/<chat>.json` and says it in a system notification too. Longhaul's hooks module looks for this chat's question every 3 seconds. For a new one it opens `/accounts` by itself, with a pop-up beside it, "Longhaul: Max hit its weekly limit. A question waits: type /accounts if it did not open." The question shows at the top of every page of `/accounts`, with two buttons:

- "Max hit its weekly limit (resets Fri 02:00). Move this chat to Pro and carry on?", when another account allowed here has room. **Move and carry on** moves the chat to Pro now, with the carry-on message; **Wait, carry on at 02:01** (before 0.3.10: **Wait for the reset**) carries on on Max a minute after its reset.
- "Every account is at its limit. Pro resets first, at 14:00. Carry on there then?", when every account allowed here is at its limit. **Yes, carry on at 14:01** carries on on Pro a minute after its reset; **No, leave this chat stopped** (before 0.3.10: **No, I'll come back**) leaves the chat as it is, and nothing is scheduled. When this account resets first, it asks "Max resets at 14:00. Carry on then?"

A button runs `longhaul answer CHAT QID CHOICE`, which writes the answer beside the question, and the wrapper acts on it within a few seconds. That yes is the permission for that one move. No answer moves nothing, ever. While the question is open the chat stays on its account: a message you type then goes to Claude on that account, gets its limit error and stays in the conversation, so the account the answer leaves the chat on has it. A reply on the account after the limit (Claude Code's own wait carried on, or the limit passed) withdraws the question. One question at a time per chat, and none for a subagent's limit.

**A chat reopened at its limit** (since 0.3.4). A panel chat reopened by VS Code (a reload, or its tab reopened) starts on the account it last ran on. When that account is at its limit, `ask` asks at once, before your first message: the move question above when another account allowed here has room, the first-reset one when none has. While the move question is open, what you type waits in the wrapper and is not sent to Claude; the panel's own requests, `/accounts` among them, go through. **Move and carry on** opens the chat on the other account and sends what you typed there, with no carry-on message, and the next reopen starts there too. **Wait for the reset** lets it through to the limit's answer and carries on at the reset. With no answer nothing moves, and what you typed goes on to that account once its limit has reset. A message still waiting when the chat closes never reaches Claude, and the log says how many. The first-reset question holds nothing: there a message meets a limit on every account.

**`auto`** moves the chat to an account with room without asking, as before. With every account at its limit it waits for the first one to reset and carries on there, and a notification says so: "Every account is at its limit; the panel chat carries on with Pro at 14:01."

**`never`** carries on on this account at its own reset.

**The carry-on.** It waits in `~/.longhaul/waits/<chat>.json` until a minute after the reset, since a reset time is approximate. Then, on the same account, the carry-on message goes to the Claude running; on another, the chat moves there first. It goes only to a chat that has been idle since its limit. If a reply came since its latest stop (Claude Code's own wait carried on, or you did), or Claude Code said it continued the chat (`quota_auto_resume_fired`), Longhaul sends nothing. Since 0.3.6 only the chat's own reply counts: a top-level assistant message, not a subagent's line, an API error, or Claude Code's own `<synthetic>` message. Before 0.3.6 any of those skipped the carry-on. And it goes only to an account that can take it: one at its limit again, signed in as someone else or not allowed here makes `ask` ask again, `auto` pick again, and `never` wait for the next reset. A notification says when the chat carried on. The wrapper lives as long as the panel's chat: after a sleep, the carry-on goes at its first look once the Mac wakes; when the chat closes, VS Code closed included, its question and its carry-on go with it, and the log says so.

**A running chat sees your changes** (since 0.3.6). The terminal's `longhaul`, the panel's wrapper and `longhaul pipe` read `accounts.json`, `config.json` and, in the panel, `vscode.json` again when one changes. They check before each pick of an account, each limit decision, question and carry-on, and every few seconds while waiting for a reset. Before 0.3.6 a chat kept what it read when it started, until it was reopened.

- **`--switch` and `LONGHAUL_SWITCH` still win** over a saved mode.
- **A file that cannot be read** keeps what was read before, said once in the log.
- **In auto**, a carry-on waiting for a reset goes at once when an account allowed in the folder has room.
- **In ask**, a question about the first reset is asked again as a move.
- **A chat whose account was removed**, or is no longer allowed in its folder:
  - in auto, it moves to an allowed account the next time it is idle, with no carry-on message;
  - in ask or never, it stays and says so once, and closing and reopening the chat moves it.
- **`longhaul remove NAME`** names the chats still running on that account and says which of these happens.

**A turn stopped by an API server error is carried on once** (since 0.3.7). When the main thread's turn ends on a `server_error`, after Claude Code's own retries, the panel waits a minute. If nothing else happened in the chat meanwhile, it sends one message: "The last turn stopped on an API server error. Carry on where you left off." Nothing else means you typed nothing, Claude did not reply, and no question, carry-on or move is under way.

- If the retried turn stops the same way, it says so once and sends nothing more until a turn ends normally.
- `longhaul pipe` never retries.
- In a terminal chat, or with `LONGHAUL_API_RETRY=off`, the StopFailure hook says it in one notification instead: "This turn stopped on an API server error; prompt again to carry on."

**A rate limit that never stops the turn** no longer holds your next message (since 0.3.7). The panel holds your lines for up to 20 seconds after a rejected `rate_limit_event`, to see whether a limit stop follows. It no longer holds while the account is already at its limit or a question or carry-on is open, and it lets them go as soon as Claude replies or the turn ends with no limit stop.

**The status entry** says it right after the account: `Max at limit · move to Pro? /accounts` while a question waits, and `Max at limit · carries on 14:01 on Pro` while a carry-on waits (since 0.3.16; the terminal's status line uses the same words), with `update 0.3.4` last when a newer Longhaul is out. **`longhaul activity`**, and the Activity page in `/accounts`, list what Longhaul did by itself today and why: the account each chat started on or moved to, and each question, carry-on, stopped message and forgotten limit.

### What it writes outside `~/.longhaul`

The plugin writes none of this:

- `~/.claude-<name>/`, one folder per account you add (mode 0700), holding that account's sign-in and its own `.claude.json`. Inside it, links to `~/.claude`'s `projects`, `sessions`, `file-history`, `history.jsonl`, `plans`, `plugins`, `skills`, `agents`, `commands`, `settings.json`, `keybindings.json`, `CLAUDE.md`, `ide` and `todos`, so that every account sees one history, memory and setup. Claude Code keys each account's Keychain entry to its folder.
- The account's own `.claude.json`: at setup, some keys are copied once from `~/.claude.json` (MCP servers, project trust, onboarding done, install method, auto-update, theme; never the sign-in), and before each launch the MCP servers are shared both ways between every account's `.claude.json` and `~/.claude.json` (since 0.3.23; before, only from `~/.claude.json` to the account launching), with `~/.longhaul/mcp-shared.json` holding their names and hashes as last shared.
- `~/.local/bin/longhaul`: the launcher `longhaul setup` writes from the installed plugin, or a link to your checkout's `longhaul.py` ([Installation](Installation#install)).
- With `longhaul vscode`, after your yes (or `--yes`, which a chat passes after your yes there): one line in VS Code's user `settings.json`, with a copy of the file as it was.
- If Claude Code saves a linked file as a separate copy under an account, Longhaul puts the link back at the next launch and keeps the copy beside it. For `settings.json`, `keybindings.json` and `CLAUDE.md`, a copy newer than the shared file is your latest edit, made in a chat on that account, and becomes the shared one, with the older kept as `settings.json.before-<account>-<stamp>`. It says so each time.
