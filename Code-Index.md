## A code index, built for you

On by default since 0.2.2, and for CodeGraph only since 0.3.6. `LONGHAUL_INDEX` in the environment Claude Code starts with sets it:

- unset or `on`: CodeGraph only;
- `all`: CodeGraph and Trail-Code, as before 0.3.6;
- `off`: nothing.

By default Longhaul runs no `trail` command at all, neither an init nor a rebuild. A project already set up keeps its `.trail/` files and Trail's hooks, and Longhaul deletes nothing. Two measures, below, found no token saving from a map.

If `codegraph` (or, with `all`, `trail`) is on that PATH and executable, the startup hook builds that program's map for the repository you open, when the repository has none:

- `codegraph init -y` when no `.codegraph/` is in the project folder or above it, up to the repository's top;
- with `all`, `trail init --yes --no-global --no-statusline --no-agents` when no `.trail/` is. The init runs in the repository's top level (the nearest folder with a `.git`), in the background, detached from the hook, so the session is usable at once. You are told in one line that the init started and where its log is, and the [display](Usage-Report#the-longhaul-display) shows a pop-up; the model is told in one sentence that the map is for later sessions and to search as it would without one. The next session finds the map; for CodeGraph the guard's index note and nudge then take over, for Trail its own hook speaks.

**Kept out of `git status`.** Before the program runs, when the repository's own rules do not ignore its map folder already, Longhaul adds two lines to the repository's local exclude file, `.git/info/exclude` (in a linked worktree, the main repository's, which every worktree reads):

```text
# Longhaul: codegraph code map, local only
/.codegraph/
```

The local exclude is never committed, and Longhaul never touches `.gitignore`, stages or commits anything. It says so in one log line. If git is not found, or the file cannot be written, that is one log line with a short reason, and the init goes on. Before 0.2.4 a new map folder showed as untracked, and a `git add -A` would have committed it.

It runs once per repository: `~/.longhaul/index/<key>.json` records the start, the process id and the exit; a run in progress is not started twice; a failed or interrupted one is retried after 24 hours, and a half-built map of its own making is rebuilt then, whatever the folder shows, while a map it did not make is never touched. If you rebuild a map by hand after a failure, delete the state file: the map is then yours, never touched, and the guard names it. (Running an init again over a good map does no harm either: CodeGraph rebuilds it, and Trail's init merges its settings.) A map that goes after a good build (a `git clean`, a fresh clone at the same path) is rebuilt at the next session's start. To retry a failure sooner, delete that state file and the half-built map folder together: a map folder with no state entry of Longhaul's is taken as someone else's and never touched, so deleting the state file alone does nothing. A run is bounded at 600 seconds (`LONGHAUL_INDEX_TIMEOUT`); past it the program and its child processes are killed, and that is not retried on its own, since a repository that needs longer will need longer tomorrow: on a large repository (CodeGraph's own figure is 100 s for 27,000 files) run the init by hand once, or raise the bound. A failure that stands is said to you once more at each later session's start, with its day, its reason, its log and how to retry. The program's own output goes to `~/.longhaul/index/<key>.<program>.log` and never into the conversation or Longhaul's log. The program gets the environment Claude Code started with, minus the session's own Claude variables (its id, its process id, its messaging socket and token, and the like); your telemetry settings pass through untouched.

It never runs:

- with `LONGHAUL_INDEX=off`;
- in your home folder, a parent of it, or the root;
- outside a git work tree;
- for a subagent;
- at a resume, a compaction or a clear (the hook acts at a new session's start only);
- in an unattended run (`claude -p`, which starts its hooks with `CLAUDE_CODE_SESSION_ATTENDED=0`, seen on Claude Code 2.1.304; the variable is not documented, and the desktop app and VS Code are not yet checked; the one refusal that writes a log line, so a "why not" is cheap to answer);
- for a program found through a relative PATH entry or inside the repository itself;
- where the map already exists, including one a repository ships.

**A map is looked for** in the session's folder and each folder above it, up to the repository's top, never in your home folder or a folder above it. CodeGraph keeps its own files in `~/.codegraph/` and Trail's init writes `~/.trail/`; since 0.2.0 neither makes every project under your home folder look mapped. Outside a git work tree only the session's folder is looked in.

**`longhaul doctor`** says whether each program is found on PATH and runnable. A program that is there but not executable (seen once with Trail-Code installed through npm) is ✘, with its `chmod +x` as the next step: until then neither the shell nor Longhaul can run it, and no map is built. Since 0.3.5, Trail-Code's hooks left with no map are ✘ too: Trail-Code's init writes hooks in a project's `.claude/settings.json` that run `.trail/hook.cjs`, and with the `.trail/` folder gone they fail in every chat there. Doctor looks in the folder it runs in and in each project Longhaul ran Trail-Code in, and gives the command that builds the map again, or the hooks to remove.

<details>
<summary><b>What each program writes</b>, and which of it was measured</summary>

<br>

`codegraph init -y`, measured on a clone of this repository on 2026-10-21: `.codegraph/` (3.6 MB, with its own `.gitignore`, so `git status` stays clean) in 3.6 s, nothing else, no process left. `trail init --yes --no-global --no-statusline --no-agents` has not been run here as written. Measured on 2026-10-21 (Trail-Code 0.23.1) without `--no-agents` and with `--no-build`, it wrote, in the repository, `.claude/settings.json` (a SessionStart hook, meant to be committed for your team), `.claude/settings.local.json` (hooks on edits, tool calls and prompts) and `.trail/` (its hooks and its map's cache, which Trail git-ignores; its learnings go there later), plus the other agents' files that `--no-agents` skips by Trail's description of the flag ("Claude Code wiring only"); on the machine, `~/.trail/`, despite `--no-global`. That init took 0.4 s and a separate `trail build` 1.2 s (3.4 MB under `.trail/cache/`); the form Longhaul runs builds inside the init and has not been timed. In that run `git status` then showed `.claude/` and `.trail/` as untracked. Since 0.2.4 Longhaul puts `/.trail/` in the local exclude before the init, so `.trail/` no longer shows; that hides Trail's learnings under it from `git status` and `git add` too, so to commit them for a team, take that line out of `.git/info/exclude`. `.claude/` still shows: the hook file is meant to be committed, the local file not; what Trail's init does to a `.claude/settings.json` the repository already has is not measured. In those runs neither program changed `CLAUDE.md`, `~/.claude/settings.json` or `~/.claude.json`. Telemetry is each program's own and Longhaul never sets it: CodeGraph keeps your saved choice; Trail's is on by default with a daily flush, off with `trail telemetry disable` or `DO_NOT_TRACK=1`. Longhaul never installs either program.

</details>

## Pairs well with CodeGraph and Trail-Code

**[CodeGraph](https://github.com/colbymchenry/codegraph)** is a local code index (MIT) that builds a symbol and dependency graph of a repository in SQLite under `.codegraph/` and exposes one MCP tool, `codegraph_explore`, and a CLI, `codegraph explore`, so that a question like "how does X decide Y" is answered in one call with the symbols' source and the call paths between them, instead of a grep-then-read loop. Its README reports 88% fewer tool calls and 62% fewer tokens on architecture questions over seven repositories, the median of four runs each: self-reported, not independently replicated. Its README also gives the counterweight: an answer leaves about 80% more retrieval context resident by the end of a session (67k against 18k tokens on one repository), so it moves cost as well as cutting it, and a long session should budget for that.

<details>
<summary><b>Measured here once:</b> no saving shown on one question, and a cost shown</summary>

<br>

2026-10-21, hooks at `46f599f`, clones at `4564738`: ten `claude -p` runs with `--model opus`, five in a plain clone of this repository and five in a clone with a CodeGraph index, interleaved, the indexed runs allowed the `codegraph_explore` tool, the question *"Which functions in longhaul.py call `write_json`, and which of those run inside a plugin hook? Name each caller and say whether it runs in a hook. Do not change any file."*, five callers to name. Every run named all five. With the index the model made 3 searches per run against 4 without (medians; 2–4 against 2–8), and carried 638,548 prompt tokens against 288,931 (medians; every indexed run above every plain run), in 11 requests against 6, with a context peak of 78,583 tokens against 62,426. In every indexed run the model first tried the `codegraph` CLI, which the run's tool list denied, then called `codegraph_explore` up to four times at 10–16 KB an answer, and in four of the five runs read the 17 KB output of CodeGraph's own prompt hook, which its installer had put in this machine's settings. No saving shown on this question, and a cost shown; the figures above stay self-reported.

</details>

<details>
<summary><b>Measured again, on a larger repository:</b> fewer searches and somewhat faster, no token saving</summary>

<br>

**Setup.** On 2026-11-02 the same method ran on a larger project: two clones at one commit, plain and indexed, 5 `claude -p --model opus` runs each, interleaved, with the same allowed tools. The question traced one message from an HTTP route to the database row that records the turn, across 4 core files; a pilot took 17 requests without the index.

**Medians, plain against indexed:**

| Measure | Plain | Indexed |
|---|---|---|
| Search calls | 16 | 8 |
| Read calls | 13 | 9 |
| Characters read | 99,410 | 68,883 |
| Prompt tokens carried | 1,391,896 | 1,411,069 |
| Requests | 18 | 17 |
| Context peak (tokens) | 102,700 | 112,105 |
| Cost per run | $1.01 | $1.07 |
| Duration, API stalls taken out | 159 s | 115 s |

The duration ranges touch: the plain runs alone met API stalls, and the medians above have them taken out.

**Answers.** All 10 answers, graded blind against the code, named every fact of the key and all 4 core files. The plain answers named more correct neighbouring files (median 5 against 2), and two indexed answers each made one minor wrong claim off the path.

**Verdict.** By the rule set before the run (a saving counts only if the indexed medians sit below the plain range), there was no saving. The index replaced about half the searches and a third of the reading, but carried no fewer tokens, cost no less and raised the context peak.

</details>

Longhaul's part is to show whether an index helps: `/longhaul:inspect` counts the calls per tool, the searches repeated with nothing changed in between and the files read again, so you can see how search-heavy a session was before you add one. A search in that count is a Grep or Glob call, or a Bash `grep`, `rg`, `ag`, `find` or `fd` (`git grep` is not counted: by the program alone it cannot be told from `git log`). When a conversation made 20 or more searches and no index was seen (no `.codegraph/` or `.trail/` folder in the project folder or above it up to the repository's top, and no `codegraph` or `trail` call), the report's Search section says so and names the install: `npm i -g @colbymchenry/codegraph` (or `curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh`), then `codegraph init` in the project. Where the index exists, the guard says so to the model rather than to you: once at a new session's start, and once more to any context, the main conversation or a subagent, whose count of Bash searches reaches twenty, naming `codegraph explore` and the `codegraph_explore` tool for symbol and dependency questions and leaving `grep` and `rg` for plain text; it is context, never a denial (see [Hooks](Hooks)). CodeGraph's own installer may write a section into your instructions file, sets up permissions and a prompt hook for its tools in Claude Code unless told not to, and asks you about telemetry up front.

**[Trail-Code](https://github.com/trailhq/Trail-Code)** (formerly Graft, MIT) is the other map Longhaul knows: a tree-sitter index of files, functions and calls, plus "learnings", decisions saved from your conversations as files under `.trail/` and committed for your team. Its README reports 46% fewer tool calls over 162 runs and 33 of 50 SWE-bench issues solved against 27 without: self-reported, not independently replicated, and not measured here. Its full `trail init` wires Claude Code deeply (hooks and the status line in `~/.claude/settings.json`, its MCP server in `~/.claude.json`) and seeds learnings from your past transcripts and merged pull requests. With `LONGHAUL_INDEX=all` (by default from 0.2.2 to 0.3.5), Longhaul runs it with `--no-global --no-statusline --no-agents`, so Trail's hook lands in each repository's `.claude/settings.json` where Trail is installed: in the run measured here `~/.claude/settings.json` and `~/.claude.json` were unchanged and your status line is left alone; whether that form still seeds learnings was not checked. Claude Code has one status line, and Trail's init sets it unless one is set already. `inspect` counts a `.trail/` map, a `trail_*` call or a `trail` command in Bash as an index seen, the same as CodeGraph's.

**A saved lesson, measured** (2026-11-02, Trail-Code with `DO_NOT_TRACK=1`, 5 `claude -p --model opus` runs per arm). The task was a small project whose tests must run with a scratch data folder, a rule written nowhere a fresh session would find it:

| Arm | Runs that repeated the mistake |
|---|---|
| No lesson | 5 of 5 |
| The lesson saved with `trail note` | 0 of 5 |
| The same lesson as one line in the project's `CLAUDE.md` | 0 of 5 |

- Both lessons against none: Fisher p = 0.008 each. Between the two: p = 1.
- The `CLAUDE.md` line took one tool call and two turns fewer, cost about 22% less, and does not depend on the prompt sharing words with the lesson's title, as Trail's match does.
- Generic platform mistakes (`timeout`, GNU `sed -i`) were never made in the first place, so there was nothing for a lesson to prevent.

So a lesson helps, and a line in `CLAUDE.md` gives the same result for less. That, and Trail's telemetry being on for the whole machine by default, is why Longhaul no longer runs Trail-Code's init by default since 0.3.6, and the doctor no longer suggests it.

Longhaul never installs either program. Where CodeGraph is installed, it runs its init for you by default, since 0.2.2; `LONGHAUL_INDEX=off` turns that off and `all` adds Trail-Code. Two measures (above) showed no token saving from CodeGraph: on this repository a cost, and on a larger one fewer searches and somewhat faster answers. What each init writes, and which of it was measured, is in [A code index, built for you](#a-code-index-built-for-you). The links and the decision are yours.

## In Codex

Since 0.3.2 the code index works in OpenAI's Codex too ([Codex](Codex)), with two differences. Codex's model is told of a CodeGraph index by its command line: at a new chat's start, where the project has a `.codegraph/` and `codegraph` is on PATH (by PATH's absolute entries, never a copy inside the project), one note says to run `codegraph explore "<question>"` in the shell for a symbol, its callers or how code connects. The MCP tool is not named, since Codex has it only when its own config adds the server; `longhaul doctor` lists the MCP servers in Codex's `config.toml` whose name holds `codegraph` or `trail`. And the searches are not counted, so no nudge comes at the twentieth. The build runs at a new chat's start as on Claude Code, with the same rules, and never in a `codex exec` run, Codex's unattended one: its rollout's first record says `exec`.
