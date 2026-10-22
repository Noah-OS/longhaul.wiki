## The context guard

The guard runs before every `Read` and every `Bash` call (the hook is described on [Hooks](Hooks)) and catches three kinds of waste:

1. **Read again unchanged:** a file read in full that is already in the context and has not changed since (same size, modification time and change time).
2. **Whole read of a big file:** a `Read` of a file over 20,000 bytes (`LONGHAUL_GUARD_BIG`) with no `offset`, `limit` or `pages`. Images and PDFs are excepted.
3. **`cat` of a big file:** a bare `cat` of such a file. A `cat` with a pipe, a redirect or a chain is left alone: it is filtered, or it is a write.

| Mode | What happens | Set with |
|---|---|---|
| **warn** | The call runs, and the model gets the advice as context, naming the part to read instead. | the default |
| **block** | The call is denied with the same text and "Make the narrower call instead". | `LONGHAUL_GUARD=block` |
| **off** | Nothing. | `LONGHAUL_GUARD=off` |

What the model was told in this README's own session, when it read the old README whole (path shortened):

```text
longhaul guard (advice; the call went ahead): README.md is 51,108 bytes, and a whole Read puts all of it into the context. Read it with offset and limit, or grep -n for the part you need.
```

**Blocking has a price.** A denied read is extra work: the model pages through the file in parts, and each request carries the growing context. On a measured task that needed whole files, block mode cost 3.5 times the baseline's prompt tokens and four times its requests (see [Measured](Measurements)). The model always has a way through, because a part read is never checked, so the guard is advice and accounting, not a fence.

A subagent is its own context, so its first read of a file is never a repeat of the main conversation's; after a compaction or a clear the guard forgets what was read and its search count. `inspect` shows what the guard caught, by rule and in bytes. In a project with a CodeGraph index (`.codegraph/` in the project folder or one above it) the guard also tells the model so, once at a new session's start and once more in any context whose count of Bash searches (`grep`, `rg`, `ag`, `find`, `fd`) reaches twenty; it counts searches and never denies one. It never installs a program; with `LONGHAUL_INDEX=on`, where CodeGraph or Trail-Code is installed and the repository has no map, it builds the map for you (see [A code index, built for you](Code-Index)).
