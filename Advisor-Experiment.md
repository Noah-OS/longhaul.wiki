## The Advisor experiment (off)

An experiment, off unless you turn it on, and built to be measured before it is trusted. When on, the model doing your task (the executor) may ask a stronger model for an independent review at four decision points: early, before the first write on a multi-file, architectural or unclear task; when stuck; before changing approach; and before declaring a long task done. It does so through `/longhaul-advisor:advise`, which writes a short brief and calls the read-only `longhaul-advisor:advisor` agent; the advisor may Read, Grep and Glob the repository and nothing else, answers in a fixed shape (`Verdict: proceed | adjust | stop`, why, risks, the next step, its confidence) in at most 300 words, and changes nothing. The executor weighs the advice, stays responsible for the work, pauses and asks you on `stop`, and tells you in one line after each consultation.

**Its own plugin.** Since 0.2.9 the skill and the agent are a second plugin in Longhaul's marketplace, `longhaul-advisor`, which declares a dependency on `longhaul`: `/plugin install longhaul-advisor@longhaul` adds it. Left out, they cost nothing in a session's context: Longhaul's always-on cost is about 509 tokens without it, its four skills' descriptions since 0.3.2, and `longhaul-advisor` adds about 291. The hooks that check, cap and trace a consultation stay in Longhaul, so the rules below hold whether the Advisor's plugin is installed or not; a session started on 0.2.8 that still calls `longhaul:advisor` is checked the same way, and an admitted call goes to `longhaul-advisor:advisor`. The experiment is Claude Code's alone for now: Longhaul's hooks in Codex have no Advisor check ([Codex](Codex)).

A hook checks every consultation before it runs. It denies the consultation, with a reason the executor can act on, unless all of these hold:

- the switch is on and you have enabled it from a terminal;
- Longhaul's folder is an absolute path outside the session's folder and its repository. That way a repository's own settings cannot point it at a probe record or key the repository ships. A session started in your home folder itself is refused for the same reason;
- a capability probe has passed on the Claude Code version running, read from the session's own transcript. The record is `~/.longhaul/advisor/probe.json`. It has passed on 2.1.307 only, so any other version, an update included, is refused until a probe passes there;
- the executor's model has a stronger advisor. Haiku and Sonnet get Opus, Opus gets Fable, and an unavailable advisor is never replaced by another;
- that advisor model's switch has been seen working by the probe;
- no Claude Code setting forces the subagent's model: `CLAUDE_CODE_SUBAGENT_MODEL`, `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` and `CLAUDE_CODE_COORDINATOR_FORCE_WORKER_INHERIT_MODEL` are all unset (set but empty counts as set);
- the account may be used in this repository, by the restrictions in this Longhaul folder and in `~/.longhaul` both;
- the call holds no field the hook does not know, and does not ask to run in the background;
- the brief is at most 8,000 characters, in its fixed lines, with no credential in it;
- the task is known;
- the caps hold. With Opus as advisor, that is 2 per task plus 1 reconcile call, and 6 per session. With Fable, it is 1 plus 1, and 3. The two advisors are counted apart, and the same brief twice is refused;
- the account's 5-hour window is not nearly full, by a fresh status-line reading.

Anything the hook cannot check, it denies. An admitted brief carries a one-time admission line, and the advisor refuses a brief without one, so a consultation the hook never saw gets no answer. The consultation runs in the same session, on the same account and model provider as everything else: no new credential and no new data path. Each attempt is one line in `~/.longhaul/advisor/trace.jsonl` (times, the trigger, the models, the decision and its reason, sizes and a hash of the brief, the verdict; never the brief's or the reply's text), kept 30 days and at most 2,000 lines, and `/longhaul:inspect` shows a conversation's consultations and their tokens.

**Off by default.** With `longhaul-advisor` installed, it takes three more things to turn it on:

1. A passing probe record for your Claude Code version.
2. `longhaul advisor enable`, run by you in a terminal. It is refused inside a Claude Code session, and refused without a terminal for `~/.longhaul`. It writes `advisor/enabled.json` for the probe record's version, so a new version needs a new enable.
3. `LONGHAUL_ADVISOR=experiment`, where Claude Code gets its environment (as for `LONGHAUL_INDEX`).

Turning it off takes either of these:

- `longhaul advisor disable`, which always works;
- unsetting the switch.

`longhaul advisor status` says whether it is on and why not. `LONGHAUL_ADVISOR_VERSION_TIMEOUT` sets how long the gate waits for `claude --version` (2 seconds unless set). While it is fully on, a line naming the four decision points is added to each prompt's context. [Auto Model](Auto-Model) never touches a consultation's model. Its value is not measured yet: a benchmark against runs without it is built and waits.
