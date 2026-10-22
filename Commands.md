Every command of the terminal command, `longhaul`; `longhaul -h` prints the full help. Inside a Claude Code session, the plugin's `bin/longhaul` runs only `inspect`, `usage`, `status`, `advisor status`, `checkpoint save` and `-h`, and refuses the rest with a line that says to run it in a terminal.

| Command | What it does | In a session |
|---|---|---|
| `longhaul inspect [ID\|PATH] [--json]` | Where one conversation's usage went; `--json` gives one record per number, with its source | Yes, and as `/longhaul:inspect` |
| `longhaul usage [--days N]` | Each account's allowance, and the work per task and account | Yes |
| `longhaul status` | The accounts, who each is signed in as, the recorded limits, the links, the Claude Code version check and the switching mode | Yes |
| `longhaul statusline` | The status line command, set in your own `~/.claude/settings.json` | Claude Code runs it |
| `longhaul checkpoint save [ID] [--file PATH]` | Saves the model's state; `/longhaul:checkpoint` runs it | Yes |
| `longhaul advisor status` | Whether the Advisor experiment is on, and why not | Yes |
| `longhaul advisor record-probe EVIDENCE` | Records a capability probe that passed; turns nothing on | No |
| `longhaul advisor enable`, `longhaul advisor disable` | Writes, or removes, the key the Advisor's gate needs, for the probe record's version | No; `enable` only from a terminal of your own |
| `longhaul setup [NAME]` | Links `~/.local/bin/longhaul` to the checkout, and signs in any account that is not signed in as its email | No |
| `longhaul add NAME EMAIL [--repo PATH]...` | A new account: its own folder and one browser sign-in; with `--repo`, used only in those repositories | No |
| `longhaul remove NAME` | Takes an account off the list; its folder and sign-in are kept | No |
| `longhaul clear` | Forgets the recorded limits | No |
| `longhaul`, `longhaul -c`, `longhaul -r [ID]` | Runs `claude` with Remote Control on and watches it: a new conversation, the latest one, or one by id ([Account switching](Account-Switching)) | No |
| `--account NAME`, `--switch ask\|auto\|never`, `--name NAME`, `--no-rc`, `--first FILE`, `-- ARGS` | The supervisor's options; anything after `--` goes to `claude` on every launch | No |
| `longhaul pipe [--name L] [--account A] [--swap] [--switch MODE] -- ARGS` | Another program drives `claude` over stream-json, on the same accounts | No |
| `longhaul guard`, `longhaul checkpoint`, `longhaul advisor-hook`, `longhaul advisor-result` | The plugin's hooks ([Hooks](Hooks)) | Claude Code runs them |
