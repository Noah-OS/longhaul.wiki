## Checkpoints and recovery

**The checkpoint.** Claude Code's own summary at compaction is made when the context is already full. `/longhaul:checkpoint` has the model save its own structured state at a moment you, or it, choose: the goal, the next action, your own words, the facts it found, the decisions and why, what failed, the files and lines the next step needs, what is done, in progress and blocked, the files changed, and how to verify. Longhaul keeps it private under `~/.longhaul/checkpoints/` and puts it back after a compaction or a resume, with its age and which of the named files changed or went since, and once after a `/clear` (below). It is capped at 1,000 characters per text, 20 entries per list and 16,000 bytes in all, and a save that holds anything shaped like a credential is refused.

A checkpoint is not a copy of the conversation: it is the model's own summary of the state, at most 16,000 bytes, and only what it chose to save. The transcript stays where Claude Code keeps it.

**What comes back.** Up to about 9,000 characters, in the order the next turn needs them most: the goal, the next action, your words, the facts, the decisions, what failed, the working set, then what is in progress, blocked, changed, done and how to verify (one without the new lists comes back in its old order when it fits). Whole entries only; when some do not fit, one line says how many of each list stayed in the file, and where, so the model reads them there rather than guess. A fact or a working-set entry that names a file changed since the save ends with `(changed since: <file>)`. Last, before the files changed since, one line says your newest message comes first: when you say to carry on, Claude starts on the next action, and goes ahead on an open question that has a proposed answer, saying so (from 0.3.14; in a test, 1 run in 24 stopped on a checkpoint whose next action was to wait for you, after you had said to carry on: [Measurements](Measurements#the-checkpoint-on-the-work-after-2026-11-14)). (Claude Code passes a hook at most 10,000 characters of text; past that the model would get a file path instead.)

**Nothing carried over is lost by accident.** The skill has the model start from the last checkpoint and keep each of your words and each fact that still holds, word for word. The save then counts the last checkpoint's `owner_said` and `facts` entries missing from the new one, and says so: "3 of the last checkpoint's 12 owner_said and facts entries are not in this one word for word: if any still holds, add it back and save again".

**Recovery, as intended.** Save with `/longhaul:checkpoint` when the state is worth keeping (the model may do it on its own, and the [context reminder](#the-context-reminder) asks it to). Then:

- a compaction, automatic, `/compact` or [auto-compact's](#auto-compact), brings the state back in the same session;
- `/exit` and later `claude --resume <id>` (or `longhaul -r <id>`) bring it back too, days later included;
- `/clear` starts a session with a new id, which has no checkpoint of its own. Longhaul carries over, once, the newest checkpoint saved in the same folder within the last 6 hours, and says so: "Longhaul restored your checkpoint from before /clear (12 min old)." The model is told where it came from, and to ignore it if you have started something new.

**The carry after `/clear`.** The save records the folder it ran in and the time, beside the checkpoint (`<session>.carry.json`), never its text. After a `/clear` the hook takes the newest checkpoint whose folder is the new session's, compared by real path, and marks it carried, so two clears at one moment do not both take it. A checkpoint from another folder never comes back this way, nor one saved before the folder was recorded. `LONGHAUL_CHECKPOINT_CARRY_HOURS` sets the window (6 unless set); `0` or `off` turns the carry off. A checkpoint is still per session id, never per project: the carry is the one bridge.

**An old checkpoint is said to you.** When a compaction or a resume puts back a checkpoint six hours old or more, you are told its age too, not only the model, in the chat and as a pop-up: "Longhaul put back a checkpoint from 9 h ago: it may be out of date. If it is, ask Claude to save a fresh one with /longhaul:checkpoint." A stale one is then not followed unseen.

## The context reminder

Every request carries the whole context again, so a long conversation costs more with each turn. When the context passes 400,000 tokens (`LONGHAUL_CHECKPOINT_AT`; 200,000 before 0.3.15, and still in Codex), and again at each further multiple, Longhaul does two things:

- **You see one line** (the terminal shows it; in the VS Code panel the [display](Usage-Report#the-longhaul-display) shows a pop-up): "Longhaul: this conversation's context is about 412k tokens, and every request carries all of it again. To start fresh without losing the thread: /longhaul:checkpoint, then /clear. The checkpoint comes back."
- **The model is asked** to save a checkpoint at its next natural stopping point, not in the middle of an edit or a test run, and in any case before it ends its turn; then to tell you so in one line, since the VS Code panel shows no hook message; then to carry on.

It reaches the model on your prompts (a `UserPromptSubmit` hook) and during unattended work, on its `Read` and `Bash` calls (the guard's hook, whatever `LONGHAUL_GUARD` is). Each multiple is said once. **The count starts again at each compaction**, whoever compacted: the `SessionStart` hook that runs after a compaction forgets the multiple said, so the new context is reminded at 200,000, 400,000 and so on. Up to 0.2.8 it was forgotten only when a prompt's reading fell more than one threshold below the last reminder, or under half the threshold; when no prompt came between a compaction and the context's regrowth, the next 200,000 crossing was skipped and the next reminder came at 400,000. That fall still starts the count again too. A reading from before the compaction does not count: right after one, the transcript's last response is still the one before it, so the size is read only from after the compaction's line. A smaller drop, as when Claude Code clears old tool results, changes nothing. Each reminder is one log line, with the size, and so is each multiple forgotten.

`LONGHAUL_CHECKPOINT_AT` sets the threshold, in tokens; `off` turns it off. In a checkpoint trial's "usual" half no reminder is given ([Trials](Measurements#trials-on-your-own-work)).

### The check line

Each prompt's reminder hook logs one line in `~/.longhaul/longhaul.log`, so a reminder that did not come says why. Since 0.3.7 the line for a context still below the threshold is written only with `LONGHAUL_LOG=debug`; every other outcome is always written:

```text
reminder check: <session> context=<n> threshold=<n> told=<n> <code>
```

`context` is the size read, `threshold` the setting in tokens (`off` when it is off), and `told` the highest multiple said before this prompt; `-` stands for a number not read, and `?` for an input with no session id. The code is the outcome:

| Code | Meaning |
|---|---|
| `fired` | the context crossed a multiple above the one told: you see the line and the model is asked |
| `already-reminded` | this multiple was said already |
| `below-threshold` | under the first multiple |
| `reset` | the context fell far enough to start the count again |
| `trial-arm` | the session is in a checkpoint trial's "usual" half |
| `no-reading` | no response with a size since the last compaction, as in a new chat or right after a compaction |
| `no-session` | the input names no session |
| `subagent` | the input is a subagent's, which has its own reminder |
| `off` | `LONGHAUL_CHECKPOINT_AT=off` |
| `too-big` | the hook's input was over its limit of 1,000,000 characters |
| `error` | something went wrong; the prompt went through as usual |

Numbers and codes only, never the prompt's text. The reminder on `Read` and `Bash` calls logs no check line.

## Auto-compact

Claude has no tool to run `/compact`, so a saved checkpoint used to leave the context as large as it was. Once the reminder has fired and Claude has saved this chat's checkpoint after it, Longhaul runs `/compact` once, at the end of that turn. The conversation goes on from a small context, and the checkpoint comes back right after the compaction.

- At most once per reminder, and never twice in ten minutes for one chat.
- Only at the end of an answered turn of the main conversation; a turn you interrupt leaves it for the next one, and a subagent's turn is not the chat's.
- Logged (`autocompact: compacted <session> after its checkpoint (the context was 609,154)`) and shown as a pop-up: "compacted this chat after its checkpoint (609k tokens); the checkpoint comes back now".
- `LONGHAUL_AUTO_COMPACT=off` turns it off.

It works through Claude Code's plugin modules (`hooks/autocompact.ts`), which read Longhaul's log for this chat's reminder and save. A module just loaded, at a chat's start or after `/reload-plugins`, also reads the last fifteen minutes of the log on its first turn, so a reminder and a save made in that turn are not missed; its own log line keeps a replay from compacting twice. In one live check in the terminal, a conversation of about 610,000 tokens was compacted to about 21,000 right after its save, with no one typing anything; it has since been seen in the terminal and in the VS Code panel alike.

## Compactions, and compact instructions

**Every compaction is one log line**, from a `PreCompact` hook, whoever starts it:

```text
compaction: <session> trigger=auto by=claude-code checkpoint_age=5400
```

`trigger` is `auto`, `manual` or `other`; `by` is `longhaul` when auto-compact asked for it, else `claude-code`, and in a Codex chat `codex`; `checkpoint_age` is how old this chat's checkpoint is, in seconds, `none` when it has none, or `unusable` for one that would not be put back. So the log shows when Claude Code compacted on its own with no fresh checkpoint saved first. The hook never blocks a compaction and never reads its instructions ([Hooks](Hooks)).

### Compact instructions

Until 0.3.11 the doctor ended with a block to paste into your CLAUDE.md, asking a compaction to keep what a checkpoint keeps: "When compacting, keep: the goal; the next action; the decisions made and why; the files changed; how to verify the work (the commands and tests)."

The live control of 2026-11-12 gave that sentence to a real `/compact` on 8 compactions. Recall was 1.0 point lower than a plain `/compact` (−6.7 to +4.6): nothing shows it helps, so the doctor no longer suggests it ([Measurements](Measurements)). If you pasted it, nothing shows it harms either: keep it or take it out.

## Long subagent runs

A subagent has its own context, and each of its requests re-reads all of it. Long runs are the costly ones: in one person's real work subagents made most of the cost, and one run made about 350 requests at about 470,000 tokens each. Longhaul's reminder and auto-compact are the main conversation's; a subagent gets its own reminder.

When a subagent's own context passes 150,000 tokens, Longhaul tells that subagent, at its next file read or shell command, to finish the step it is on and stop, and to report back what it has done, what is left and what the next agent needs to know. The main conversation can then hand the rest to a fresh subagent.

- The size is read from the subagent's own transcript; the multiple said is kept in its own guard record.
- Once per multiple of the threshold per run; the count starts again after the subagent's own compaction, once its context has fallen more than one threshold below the last reminder or under half the threshold (the main reminder's rule up to 0.2.8). A reading from before that compaction does not count.
- Nothing is said to you or to the main conversation. Each reminder is one log line, with the agent type and the size.
- `LONGHAUL_SUBAGENT_AT` sets the size, in tokens (150,000 unless set); `off` turns it off. `longhaul doctor` shows the setting, and `/longhaul:inspect` how many subagents were told and the highest size.
- It reaches a subagent only on its `Read` and `Bash` calls; one that makes neither is not told. In a checkpoint trial's "usual" half it is not given.

## What a checkpoint holds

The model writes this object when `/longhaul:checkpoint` asks it to. `goal` and `next_action` are required texts; the other ten are lists of texts and may be empty. The skill asks for 5,000 to 9,000 characters, with exact ids, `file:line` locations and numbers. `next_action` is the work itself, never a wait: when you paused the work, that goes in `owner_said`, and an open question goes in `blocked` with the answer Claude would take (from 0.3.14).

```json
{
  "goal": "what this conversation is for, in a sentence or two",
  "next_action": "the one thing to do first when work resumes",
  "owner_said": ["2026-10-27: an instruction, preference or correction of the user's, near their own words"],
  "facts": ["a fact from tool output that would cost work to find again (a root cause, src/app.py:120, an id, a commit, a value, a test count), and where it came from"],
  "decisions": ["a choice made, because of why"],
  "tried_failed": ["an approach that failed, and why"],
  "working_set": ["a file or symbol the next step needs, with its lines: src/app.py 120-180"],
  "done": ["a step finished"],
  "in_progress": ["a step started and not finished, and where it stands"],
  "blocked": ["what waits, and on whom or what"],
  "changed_files": ["a/path/relative/to/this/folder.py"],
  "verification": ["the command that shows the work is right"]
}
```

The caps are 1,000 characters per text, 20 entries per list and 16,000 bytes in all. Since 0.3.7:

- **A little over is saved.** A text up to 10% over its cap is cut at a word and ends in "…", and a total up to 10% over is saved; the save's line names what was cut.
- **Further over is refused.** The refusal names every field over its cap, with its size. The state file is kept, so the model edits that field and saves again rather than writing the whole checkpoint anew. Before 0.3.7 it was deleted at each refusal, which happened 40 times in two weeks.
- **A value shaped like a credential is refused,** and that file is still removed.

**The schema's version.** A checkpoint that uses any of the four lists added in 0.3.0 (`owner_said`, `facts`, `tried_failed`, `working_set`) is saved as `schema_version` 2; one with only the first eight keys is saved as `schema_version` 1, as before. A Longhaul before 0.3.0, such as another account's older copy, does not put a version 2 checkpoint back, and logs why. Up to 0.2.9 the cap was 8,000 bytes. Only the main conversation saves one; a subagent reports its state to its caller instead. The skill has the model write the state with the Write tool to a file under `~/.longhaul/checkpoints/`, which the skill may do without a permission prompt, and the save removes that file once it has read it. In a print-mode run (`claude -p`) the Write tool is denied, so no checkpoint is saved there.

## In Codex

Since 0.3.2 the checkpoint, the context reminder and the subagent reminder run in OpenAI's Codex too ([Codex](Codex)). What differs:

- **The skill is `$longhaul:checkpoint`.** It saves the same twelve keys, with the same caps, through `longhaul checkpoint save --agent codex`, the JSON on stdin. The chat's id comes from `CODEX_THREAD_ID`, and the checkpoint is kept as `checkpoints/codex-<id>.json`, so it is never a Claude Code session's.
- **It comes back** after a compaction, a resume or a clear, up to about 9,000 characters, with its age and the files changed since; the hook's `additionalContextLimit` is 4,000 tokens. After a clear the carry takes only a Codex chat's checkpoint, and a Claude Code session's only a Claude Code one's: in one folder they are two pieces of work. An old one is said to you with `$longhaul:checkpoint` as the way to save a fresh one.
- **The save asks once** where Codex's sandbox lets the model write only in the project, since it writes `~/.longhaul`. The doctor gives the `writable_roots` line that lets it through ([The doctor's Codex line](Codex#the-doctors-codex-line)).
- **The reminder** reads the context from the chat's rollout and says `$longhaul:checkpoint, then /compact`. It reaches the model on your prompts and before its shell commands, and its count starts again at each compaction. A sub-agent is told at 150,000 tokens, at its next shell command.
- **No auto-compact.** Longhaul starts no compaction in Codex. Codex compacts by itself at 90% of the model's window (about 245k tokens on today's 272k-token models), or at `model_auto_compact_token_limit` when that is lower, so with the default threshold the reminder comes first. Each compaction is one log line with `by=codex`.
- **No compact instructions.** Codex's `compact_prompt` replaces its whole summary prompt rather than adding to it, so the doctor offers no block to paste there.
