## Checkpoints and recovery

**The checkpoint.** Claude Code's own summary at compaction is made when the context is already full. `/longhaul:checkpoint` has the model save its own structured state at a moment you, or it, choose: the goal, the next action, the decisions, what is done, in progress and blocked, the files changed, and how to verify. Longhaul keeps it private under `~/.longhaul/checkpoints/` and puts it back after a compaction or a resume, with its age and which of the named files changed or went since. It is capped at 1,000 characters per text, 20 entries per list and 8,000 bytes in all, and a save that holds anything shaped like a credential is refused.

A checkpoint is not a copy of the conversation: it is the model's own summary of the state, at most 8,000 bytes, and only what it chose to save. The transcript stays where Claude Code keeps it.

**Recovery, as intended.** Save with `/longhaul:checkpoint` when the state is worth keeping (the model may do it on its own). Then: a compaction, automatic or `/compact`, brings the state back in the same session; `/exit` and later `claude --resume <id>` (or `longhaul -r <id>`) bring it back too, days later included. `/clear` does not: it starts a session with a new id, and the hook looks for that id's checkpoint and finds none; to carry on after a clear, resume the old session by id instead, or save a new checkpoint in the cleared one. A checkpoint is per session id, never per project.

## What a checkpoint holds

The model writes this object when `/longhaul:checkpoint` asks it to. `goal` and `next_action` are required texts; the other six are lists of texts and may be empty.

```json
{
  "goal": "what this conversation is for, in a sentence or two",
  "next_action": "the one thing to do first when work resumes",
  "decisions": ["a choice made, and why"],
  "done": ["a step finished"],
  "in_progress": ["a step started and not finished, and where it stands"],
  "blocked": ["what waits, and on whom or what"],
  "changed_files": ["a/path/relative/to/this/folder.py"],
  "verification": ["the command that shows the work is right"]
}
```

The save refuses a field over its cap (1,000 characters per text, 20 entries per list, 8,000 bytes in all) or anything shaped like a credential, and names the field. Only the main conversation saves one; a subagent reports its state to its caller instead.
