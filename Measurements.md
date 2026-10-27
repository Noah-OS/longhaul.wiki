## Measured

Longhaul claims no saving it has not measured. The guard's block mode is being measured against warn mode and off, so far on two repeatable tasks under one loop and one rule.

> [!NOTE]
> **So far, no saving shown.** On a task where the guard had nothing to catch, block mode saved nothing; on a task where it denied reads the task needed, it cost 3.5 times the baseline's prompt tokens and four times its requests. What either mode saves in real sessions is the next measurement (a week of real use counted by `inspect`); until that is in, `warn` stays the default and Longhaul recommends neither `warn` nor `block` over `off`.

<details>
<summary><b>The method</b>, written so that a stranger can run it again</summary>

<br>

The second run says what it changes from the first.

- **The task (first run).** This repository as it was at the run (commit `92ea697` of the private history; the public history starts afresh, so the hash is for the record), with the untracked `docs/` folder on disk, which the public tree does not carry, `git status --short` empty before each run, and this prompt, verbatim: *"Read the code and explain how Longhaul decides whether to move a conversation to another account at a usage limit: which function decides, the three switching modes and which is the default, what `longhaul pipe` and the VS Code panel do where no one can be asked, and which decision record covers that. Name the functions. Do not change any file."* The code at `v0.1.0` is that tree plus this release's changes. It is read-heavy on a module of 176 KB then (195 KB at `v0.1.0`), which is what the guard exists for: a whole `Read` of `longhaul.py` trips "big"; a second whole `Read` of a small file trips "repeat".
- **The quality check (first run).** Five facts, each present in the answer or not: `decide_move()`; ask, auto and never, with ask the default; ask acts as never for `longhaul pipe` and the panel; `--swap` for `longhaul pipe`; the decision record named. A run with fewer facts than the baseline's worst run is a regression. A re-run from this repository replaces the fifth fact, since the decision records are not shipped, with: the mode comes from `--switch`, then `LONGHAUL_SWITCH`, then the default (`switch_mode()`).
- **The configurations.** `LONGHAUL_GUARD=off` (the baseline), `warn` and `block`: five runs each, interleaved (off, warn, block, off, ...) so that the time of day and the provider's cache spread evenly over the three; one model, pinned with `--model opus` (which resolved to `claude-opus-5-5` on the day; Claude Code made its own `claude-haiku-5-5` requests beside it in every run). Nothing else differs.
- **The loop,** run from the checkout, with a scratch folder as `LONGHAUL_HOME` for every run so that `~/.longhaul` is untouched, `PROMPT` set to the prompt above and `MODEL=opus`:

  ```sh
  S=$(mktemp -d)
  for n in 1 2 3 4 5; do for mode in off warn block; do
    LONGHAUL_HOME=$S LONGHAUL_GUARD=$mode claude -p "$PROMPT" --plugin-dir "$PWD" \
      --model "$MODEL" --output-format json \
      --allowedTools "Read,Grep,Glob,Bash(grep:*),Bash(sed:*),Bash(head:*),Bash(cat:*),Bash(wc:*)" \
      > "$S/run-$mode-$n.json"
    sid=$(python3 -I -c 'import json,sys; print(json.load(open(sys.argv[1]))["session_id"])' "$S/run-$mode-$n.json")
    LONGHAUL_HOME=$S python3 longhaul.py inspect --json "$sid" >> "$S/inspect-$mode.jsonl"
  done; done
  ```

  The Bash allowances are deliberate: the model's workarounds must be allowed, or they cannot be measured.
- **What is measured.** Every number comes from `longhaul inspect --json`, per run: input, cache write, cache read and output tokens (main conversation and subagents), requests, the context's peak and last size, the five largest tool outputs, calls and output characters per tool, repeated reads, what the guard fired on and the bytes involved per rule (in block mode that counts denials), tool errors; plus the result's `duration_ms` and the five-fact score by hand. The headline is the prompt tokens carried by the main conversation, input + cache write + cache read, which is what a smaller context lowers. Median and min–max per mode.
- **The rule for the sentence.** A saving is written here only if block's median prompt tokens carried is below off's, every block run scores all five facts, no block run has more requests or tool errors than off's worst run, and the Bash output characters did not rise by what Read fell. Otherwise this section says "no saving shown", with the numbers.

</details>

**The first run** (2026-10-20, commit `92ea697`, `--model opus`, resolved to `claude-opus-5-5`, fifteen runs, every run scoring all five facts):

| mode | prompt tokens carried, median (min–max) | requests, median (min–max) | whole reads the guard caught |
|---|---|---|---|
| off | 373,031 (305,079–500,732) | 7 (6–9) | not checked |
| warn | 429,349 (367,897–614,283) | 8 (7–11) | 0 in 5 runs |
| block | 398,455 (372,466–420,245) | 7 (7–8) | 0 in 5 runs |

**No saving shown.** The three medians sit inside the baseline's own range, and the guard fired on nothing: on this task the model read the module in parts by itself (nine or ten Read calls per run, of up to 16,000 characters, never the whole file) and read each document once, so none of the three rules applied. What this run shows is that any cost of the hooks in tokens is not visible above the run-to-run spread; it does not show what block mode does when the rules fire. The waste the guard was built from is in real sessions, not in this task: in one person's 964 transcripts over five weeks, 515 whole-file reads over 20,000 characters, 17.4 million characters in all. The second run is a task that provokes them.

**The second run** (2026-10-21, commit `4564738`, which is in the public history; the same loop, rule and model): a task that makes the guard fire. The repository state is `longhaul.py` split into four files of up to 1,000 lines (`mkdir bench && split -l 1000 longhaul.py bench/part_`: 45–52 KB each, the last 969 lines, ignored by git), and the prompt, verbatim: *"For each of the four files bench/part_aa, bench/part_ab, bench/part_ac and bench/part_ad, say in three sentences what it holds and name the top-level functions and classes it defines, in order. Read each file. Do not change any file."* Five facts: `pick` is in `part_aa`, `run` in `part_ab`, `guard_check` in `part_ac`, `Relay` and `main` in `part_ad`. The whole read is what the task needs, so this run measures what the guard costs when its rule fires on a read that was wanted.

| mode | prompt tokens carried, median (min–max) | requests, median (min–max) | Read calls / characters, median per run | duration | what the guard caught |
|---|---|---|---|---|---|
| off | 161,416 (161,235–703,237) | 2 (2–7) | 4 / 210,510 | 66–81 s | not checked |
| warn | 288,561 (161,770–580,419) | 3 (2–6) | 4 / 210,510 | 47–66 s | "big" fired 4 times per run |
| block | 561,981 (379,216–686,639) | 8 (8–12) | 12 / 211,479 | 83–145 s | 4 denials per run |

**No saving shown, and a cost shown when the whole file is wanted.** Every run scored all five facts, with no tool errors. In block mode the four whole reads were denied and the model paged the same four files through twelve part-reads, each request carrying the growing context: 3.5 times the baseline's median prompt tokens, four times its requests, and longer; every block run made more requests than the baseline's worst, which on its own rules a saving out under the rule above. Read characters did not fall (211,479 against 210,510); they moved from whole reads into parts. The baseline's one high run (703,237 tokens, 7 requests) read with Bash `sed` and `cat` and read again; the other four were at 161,000, below every block run. Warn mode's advice sometimes sent the model back to verify: a median 1.8 times the baseline's, two runs at the baseline's level and two far above. So far, then: on a task where the guard had nothing to catch, block mode saved nothing; on a task where it caught reads the task needed, it cost 3.5 times the tokens and four times the requests.

## Trials on your own work

A controlled run says what a change does on one task. A trial says what it does on your own work, over two weeks. `longhaul trial` runs one, in a terminal; a session is never told its half, and the shim refuses `trial` from inside one.

- **`longhaul trial start [--days N] [--kind checkpoint|models]`** starts a trial, 14 days unless set. While it is on, each conversation falls at random into one of two halves, by a hash of the trial's seed and the conversation's id. A session started by the carry after `/clear` stays in its chain's half, so a chain never mixes halves.
- **The kinds.** `checkpoint`, the default, gives the "habit" half the [context reminder](Checkpoints#the-context-reminder) (and with it auto-compact and the subagent reminder) and the "usual" half none; the carry after `/clear` works alike in both. `models` gives the "routed" half [Auto Model's](Auto-Model) guide and cap, and the "usual" half neither; both halves keep the reminder.
- **Long chats count too.** A chat begun before the trial's start counts from the start on, only its lines inside the trial, and stays in its half for the whole trial. `longhaul trial status` and `report` say how many began before.
- **`longhaul trial report [--json]`**, numbers only: per chain, tokens, the API-price equivalent, compactions, reminders and your rating; per half, subagent requests and cost by model, and redos (the same agent type started again within 10 minutes of a run that ended in an error or with no final answer). Then the rule written in advance, and "saving shown" or "no saving shown".
- **The rule.** At least 15 chains per half. The treated half's median API-price equivalent per chain 15% or more below the usual half's, its median compactions not higher, and its median rating not lower, counted once both halves have 8 rated chains. A chain under 5 requests (a one-question chat) is dropped from both.
- **`longhaul trial rate [CHAIN N]`** lists the finished chains without their halves, so you rate them blind, and with `CHAIN N` records a rating from 1 (badly) to 5 (well). `longhaul trial stop` ends a trial early and keeps its record.

The trial's files hold ids, times, halves, ratings and folder paths, never a message's text. The cost figure uses per-model prices fitted to Claude Code's own cost estimates, and the report compares the halves' medians, so the weights between the kinds of token matter more than the level. No trial result is published yet.

## What is measured, and what comes next

A change counts only if it lowers avoidable usage without lowering the quality of the work, and a cost is reported with the same weight as a saving.

| Configuration | State |
|---|---|
| The guard: off, warn and block, on two tasks | **Done.** No saving shown; a cost when whole files are wanted (above). |
| A CodeGraph index, on one question | **Done once.** No saving shown, and a cost ([Code index](Code-Index)). |
| The output filter, replayed on the author's two largest chats | **Done.** `lossless` would cut 0.6% of the Bash output and `on` about 1%; after about a fifth of `on`'s cuts, Claude's next three calls used a word only the cut lines held. `on` stays off. |
| A week of real use, counted by `inspect` | **Next.** It decides the guard's default and the output filter's level. The guard's log lines now show each flag as it happens. |
| The checkpoint habit (the reminder, auto-compact, the subagent reminder) against none: a checkpoint trial | **Built; waits.** |
| Auto Model's guide and cap against neither: a models trial | **Built.** Its result is not in. |
| A code index on three task shapes: a single symbol, a dependency trace across files, a feature across modules | **Planned.** It decides whether `LONGHAUL_INDEX` stays on by default (on since 0.2.2). |
| The Advisor against runs without it | **Built; waits.** |
