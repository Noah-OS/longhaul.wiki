## How to read this page

Everything here was measured on one person's work, the author's, unless a row says otherwise. The author built Longhaul and has an interest in it, so each result gives its sample and what it does not show. A result that showed no gain, or a cost, is reported with the same weight as a gain.

Where a row gives a p-value, it is the chance of a difference this large if the feature did nothing. A 95% interval is the range the true figure most likely lies in. With samples this small, only large effects can be seen at all.

## The scoreboard

| Feature | Question | Sample | Result | Verdict |
|---|---|---|---|---|
| The checkpoint | Does Claude recall more of the work after a compaction? | 8 compactions near 400k, 4 projects, 12 questions each | 72% of tested facts recalled with it, 66% without: +5.9 points (95% interval +2.2 to +9.7, p = 0.007). Two more runs on the same cases with new questions: +2.8 (−0.6 to +6.3) and +2.6 (+0.3 to +4.9) | **Helps a little**, on recall: about 3 points |
| The checkpoint, on top of `/compact` with instructions | Does it add when the compaction is told what to keep? | The same 8 cases, each compacted again for real | +2.7 points (−1.4 to +6.8) | **Not shown**: the same size as above, and its interval includes zero |
| The checkpoint, on the work after | Does the next piece of work come out better? | 8 synthetic tasks, 3 runs per arm (48 runs) | Hidden tests passed in every run without it (24 of 24) and in 23 of 24 with it: −4.2 points (−14.0 to +5.7). With it, 17% more input tokens | **Not shown.** Claude Code's own memory had kept the plan in both arms |
| Instructions to `/compact` | Does telling the compaction what to keep raise recall? | The same 8 real compactions, with and without | −1.0 points (−6.7 to +4.6) | **No effect shown** |
| The wait advice for subagents | Do subagents rebuild their cache less often? | One week before (35,543 requests) against one week after (20,292), one project | Cache rebuild writes about halved per unit of work; input-side cost per turn 12.8% lower | **Helps**, before and after, no control |
| The read guard, block mode | Does denying whole-file reads save tokens? | Two repeatable tasks, five runs per mode | Nothing saved on one; 3.5 times the baseline's prompt tokens on the other | **Costs more.** `warn` is the default |
| The output filter | Does cutting Bash output save much? | A shadow week, 37,112 Bash outputs | It would cut 0.35% (`lossless`) to 1.24% (`on`) | **No effect worth its cost.** Off by default since 0.3.8 |
| The code index (CodeGraph) | Does an index lower tokens or cost? | 5 runs per arm, one project | Same answers, half the searches, no fewer tokens carried, no lower cost | **No saving shown** |
| The whole of Longhaul | Does the author correct Claude less often? | The author's own messages, labelled by hand | 2.1 corrections per 100 messages against 5.2, p = 0.15 | **No effect shown** |

## What helped

### The checkpoint, after a compaction

Before a compaction Longhaul has Claude write down where it is, and gives that back afterwards. The test asks whether Claude then recalls more of the work.

- **The cases.** 8 compactions of real chats, each near 400,000 tokens, in 4 projects, from 2026-10-27 to 2026-11-01. They were chosen by a rule, not by hand: Longhaul's own compactions between 350,000 and 450,000 tokens with a checkpoint handed back, at most 2 per chat, one per day where possible.
- **The questions.** For each case a model wrote 12 questions about facts from the chat before the compaction: what was said, what a tool showed, facts from 2 to 3 compactions back, and the next step. A second pass checked each question, fixed 6 and dropped 2.
- **The answers.** Claude answered from the compacted context alone, with no tools, once with the checkpoint in it and once with the checkpoint taken out. Each was run twice.
- **The grading.** Two model graders marked each answer. They gave the same mark on 371 of 376 items (98.7%). The author marked a blind 20% sample by hand and matched the graders on 69 of 73 items (94.5%).
- **The result.** 72% recalled with the checkpoint (95% interval 62 to 82) and 66% without (59 to 74). Paired by case, the checkpoint added 5.9 points (+2.2 to +9.7, p = 0.007). It was higher in 7 of the 8 cases, equal in 1 and lower in none.

What it does not show:

- It measures recall, graded by a model. It does not measure whether the task after the compaction went better. That was tested on 2026-11-14: no gain shown ([below](#the-checkpoint-on-the-work-after-2026-11-14)).
- It is one person's work, in 4 projects.
- Older facts mostly do not survive either way: of facts from 2 to 3 compactions back, 28% were recalled with the checkpoint and 25% without. A checkpoint is not a memory of everything.
- It does not show that Longhaul's compaction beats Claude Code's own. Claude Code's own compaction, near 968,000 tokens, kept 66% (50 to 81) in different chats on different days; no difference between those rows is significant.

The run cost $12.06 at API prices, over 112 calls.

### The second run, and the control (2026-11-12)

The same 8 compactions were extracted again and new questions written by the same prompts. The plan and its rule were written before any call was made. Four memories per case: the compaction's own summary with and without the checkpoint, and a summary written under compact instructions with and without the checkpoint.

| Memory | Recalled | 95% interval |
|---|---|---|
| The compaction's own summary | 64.0% | 55.4 to 72.6 |
| The same, with the checkpoint | 66.8% | 56.9 to 76.7 |
| A summary written under compact instructions | 91.5% | 85.1 to 98.0 |
| The same, with the checkpoint | 91.2% | 86.0 to 96.5 |

- **The checkpoint's gain was smaller this time:** +2.8 points (−0.6 to +6.3), higher in 5 cases, equal in 2, lower in 1. The interval includes zero. With the first run's +5.9, the honest reading is a small gain in recall, somewhere between 3 and 6 points.
- **On top of compact instructions the checkpoint added nothing measurable:** −0.3 points (−3.7 to +3.1). By the rule written in advance, the checkpoint is not shown to add to a summary written under compact instructions.
- **This control was weak, and the 91% is not a result about compact instructions.** The instructed summary was not a real `/compact`. It was written offline, by one model call, from the same digest of the conversation that the questions were written from, older part included. It recalled 89% of the older facts, where a real compaction recalled 21%, because a real compaction no longer holds those lines. So the instructed memories sat near the ceiling, with little room for anything to add to them. Do not read the table as "compact instructions keep 27 points more".
- A test that answers the question needs the real `/compact`, with instructions, on a whole live context. It ran the same day, below.

Graders gave the same mark on 733 of 752 items (97.5%). No hand spot check this time. The run cost $23.13 at API prices, over 217 calls.

### The live control (2026-11-12)

Each of the 8 chats was copied up to the line before its real compaction, and the copy was compacted again by Claude Code itself, twice: once with a plain `/compact`, which is what Longhaul sends, and once with `/compact` followed by "keep: the goal; the next action; the decisions made and why; the files changed; how to verify the work". Every copy loaded the same context as the real compaction had, to within 0.04% of its token count. The plan and its rule were written before any real case ran. New questions, two answer runs, two graders.

| Memory | Recalled | 95% interval |
|---|---|---|
| A plain `/compact` | 69.0% | 59.1 to 78.9 |
| The same, with the checkpoint | 71.6% | 60.6 to 82.7 |
| `/compact` with the instructions | 68.0% | 55.2 to 80.7 |
| The same, with the checkpoint | 70.7% | 57.5 to 83.9 |

- **The checkpoint over a plain compaction: +2.6 points** (+0.3 to +4.9), higher in 6 cases, equal in 1, lower in 1. It is the third measurement, after +5.9 and +2.8. The gain is small and steady: about 3 points of recall.
- **The checkpoint over a compaction with instructions: +2.7 points** (−1.4 to +6.8), higher in 5, equal in 1, lower in 2. The same size, but with 8 cases the interval includes zero, so by the rule written in advance it is not shown.
- **The instructions by themselves: −1.0 points** (−6.7 to +4.6). Telling `/compact` what to keep did not raise recall here.
- Older facts were recalled 19% to 28% of the time in every memory. The 89% of the offline control above was the artefact it was said to be.

Limits: the copies hold the turn in which Claude wrote the checkpoint, so even the memories without it come from a context that had just written one. The model that compacted the copies may not be the one that compacted the chats at the time. Recall, not the task after. One person's work.

Graders gave the same mark on 755 of 768 items (98.3%). The run cost about $41 at API prices: 16 real compactions at about $1.40 each, and the questions, answers and grades.

### The wait advice for subagents

In a week of the author's work, 18.4% of the input-side cost was subagents rebuilding their cache, and 11.2% came from tool calls that outlasted the five-minute cache. Since 0.3.0 Longhaul advises a subagent about a long wait.

In the week after, against the week before, on the same project:

- Cache rebuild writes fell by 72.5% in all, and by about half against the work done: 51.8% per turn, 53.6% per subagent run and 49.9% per 1,000 subagent requests.
- The share of input-side cost from tool calls outlasting the cache went from 15.4% to 4.7%.
- Input-side cost per turn fell by 12.8%.

This is a before and after on one project, with no control: the work in the two weeks was not the same.

## What did not

- **The read guard's block mode** saved nothing on one task and cost 3.5 times the baseline's prompt tokens on another, where it denied reads the task needed. `warn`, which only advises, stays the default. The two runs are [below](#the-guard-two-controlled-runs).
- **The output filter.** In a shadow week over 37,112 Bash outputs it would have cut 0.35% of the output in `lossless` and 1.24% in `on`. A replay of the same period found that after 12 of 94 of `on`'s cuts, Claude's next calls used a word only the cut lines held. It is off by default since 0.3.8.
- **The code index.** On one question in one project, five runs with a CodeGraph index and five without: every run named all nine facts. The indexed runs made half the search calls (8 against 16) and read a third less. They carried no fewer prompt tokens (median 1.41M against 1.39M) and cost no less ($1.07 against $1.01). See [Code index](Code-Index).
- **Quality as the author's corrections.** Corrections per 100 of the author's messages were 2.1 in the 400k period (382 messages) and 5.2 in the 200k period before it (96 messages), p = 0.15. Not significant, and the labelling changed between the two.

### The checkpoint, on the work after (2026-11-14)

Recall is not the work. This test asks whether the work after a compaction comes out better with the checkpoint. The plan and its rule were written before anything ran.

- **The tasks.** 8 small Python repositories with long docs, written by an agent that was not shown the checkpoint. Each has a scripted chat in two parts. The first part (10 to 12 messages) builds part of the work and states the facts the rest depends on: the plan, decisions with their reasons, and asides said once. The second part is one message after the compaction: "Carry on with what is left." Hidden tests, never in the repository during a run, check each of those facts.
- **The arms.** From the same first part, forked at its end: a plain `/compact`, or Longhaul's checkpoint request, then `/compact`, then the checkpoint handed back in the words Longhaul's hook uses. The second part ran 3 times per arm. Opus throughout, Claude Code in print mode, hooks off.
- **The rule.** The share of hidden tests passed, with minus without, averaged over the 3 runs, then paired over the 8 tasks. "Better" only if the 95% interval is above zero.

| | Without the checkpoint | With it |
|---|---|---|
| Runs that passed every hidden test | 24 of 24 | 23 of 24 |
| The plan / decisions / asides | 72 of 72 / 48 of 48 / 48 of 48 | 69 of 72 / 46 of 48 / 46 of 48 |
| Input tokens per run (mean) | 814,099 | 948,877 |
| File reads per run (mean) | 4.7 | 6.0 |
| Turns per run (mean) | 22.9 | 24.7 |

- **The result: not shown.** −4.2 points (−14.0 to +5.7). The checkpoint did not save re-reading either: 17% more input tokens (paired interval −26% to +59% of the plain mean) and 1.25 more reads per run (−0.18 to +2.68).
- **The one miss** was a run that stopped after 6 turns, having written neither of the two modules left. Every one of the 8 checkpoints had set its next action to waiting for the user, or asking the open questions first, because the first part ended with the user pausing. No run without the checkpoint stopped. The reply was not kept, so this is the likely reason, not a proven one.
- **Found after the run.** Claude Code's auto memory, on by default, saved the plan and the decisions in the project's memory folder in every task, and that folder is loaded into every new session. So both arms had them, and the arm without the checkpoint left no room to gain. What was compared is the checkpoint against Claude Code's compaction plus its own memory. Whether the checkpoint helps with that memory off was not tested.

Limits: synthetic tasks built so that later work depends on earlier talk; contexts of 102,000 to 278,000 tokens at the fork, below the 400,000 of real compactions; one model; one harness. The run cost $101.66 at API prices, the pilot included.

One result that is not a Longhaul feature: a saved lesson in a memory tool stopped a repeated mistake (5 of 5 runs made it without, 0 of 5 with, p = 0.0079), and one line in `CLAUDE.md` did the same for about 22% less.

## What is not known yet

- **Whether the checkpoint helps the work with Claude Code's memory off.** With it on, the default, it did not ([above](#the-checkpoint-on-the-work-after-2026-11-14)).
- **The context size after auto-compact.** In one chat the mean context per request went from about 409,000 to 163,000 tokens. One chat, no control.
- **Checkpoint 2 against the first checkpoint:** 3 cases, not significant.
- **Auto Model:** a trial was started and stopped; no result.
- **The Advisor:** a benchmark is built and has not run.
- **Codex:** built in 0.3.2 and never tested in a real Codex chat.
- **Account switching at a real limit:** tested against a fake Claude and in sandboxes; see [Account switching](Account-Switching).

## What it costs you

- The hooks add about 87 to 94 ms to every `Read` and `Bash` call, measured warm on one Mac.
- The skills add about 509 tokens to every session; the Advisor's plugin about 291 more where it is installed.
- What it writes, and where: [Privacy and security](Privacy-and-Security) lists each file.
- One network call: the daily check for a newer release.

## Run it yourself

The scripts behind these numbers are public: [longhaul-measurements](https://github.com/Noah-OS/longhaul-measurements).

- They read your own Claude Code transcripts, on your machine. Nothing is sent anywhere except the `claude -p` calls the memory test makes, which cost money (the 400k run: $12.06 at API prices).
- Their outputs hold text from your transcripts. Keep them private.
- The author's project names, chat ids, hand labels and data are not in it, so a rerun measures your sessions, not these.

## The guard: two controlled runs

Longhaul claims no saving it has not measured. The guard's block mode is being measured against warn mode and off, so far on two repeatable tasks under one loop and one rule.

> [!NOTE]
> **No saving shown for the guard.** On a task where the guard had nothing to catch, block mode saved nothing; on a task where it denied reads the task needed, it cost 3.5 times the baseline's prompt tokens and four times its requests. `warn` stays the default, and Longhaul recommends neither `warn` nor `block` over `off`.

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
| A CodeGraph index, on one question in two projects | **Done twice.** No saving shown ([Code index](Code-Index)). |
| The output filter, replayed on the author's two largest chats | **Done.** `lossless` would cut 0.6% of the Bash output and `on` about 1%; after about a fifth of `on`'s cuts, Claude's next three calls used a word only the cut lines held. `on` stays off. |
| A week of real use, counted by `inspect` | **Done.** Subagent cache rebuilds were 18.4% of the week's input-side cost; the output filter went off by default (above). |
| The checkpoint against none, on 8 real compactions | **Done.** +5.9 points of facts recalled (above). |
| The checkpoint on top of compact instructions, offline | **Done.** Not shown to add; a weak test (above). |
| The same against the real `/compact` with instructions | **Done.** +2.7 points, not shown at this size; the instructions themselves added nothing (above). |
| The checkpoint against none, on the work after a compaction (8 synthetic tasks) | **Done.** Not shown; Claude Code's memory kept the plan in both arms (above). |
| The checkpoint habit (the reminder, auto-compact, the subagent reminder) against none: a checkpoint trial | **Built; waits.** |
| Auto Model's guide and cap against neither: a models trial | **Started and stopped.** No result. |
| The Advisor against runs without it | **Built; waits.** |
