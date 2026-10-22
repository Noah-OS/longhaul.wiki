Where each part of the plan stands. Dates and version numbers are not promised.

| Phase | What it covers | State |
|---|---|---|
| Discovery | The repository mapped, the tests run, and the names and paths that do not belong in a public tool taken out | **Done** |
| Independence and reliability | A product of its own; the supervisor's states, reopening with a growing countdown, a lock per conversation | **Done** in 0.1.0; checks end to end on real sessions are next |
| Usage observability | `inspect`, the status line and its ledger, `usage`, each number with its source | **Done** in 0.1.0; search counts and tokens by model since |
| Checkpoints | The checkpoint skill and its hook | **Done** in 0.1.0 |
| Exploration | The guard's three rules, warn by default; output filtering is not built | **Done** in 0.1.0; the default waits on a week of real use |
| Code index | CodeGraph and Trail-Code detection, the code-index note, the opt-in build | **Done** since 0.1.0; a benchmark over three task shapes is planned |
| Model routing | A model chosen per task | **Not built:** measured first |
| Advisor | A stronger model's review at four decision points | **Built** since 0.1.0, off; its benchmark waits |
| Release | The plugin and its marketplace, CI on macOS and Linux, a clean public history | **0.1.0 released;** the next release collects what has landed since |
| Later | Splitting the code into a package; a full security audit | **Planned** |

## Releases

**One release so far.** [All releases](https://github.com/Noah-OS/longhaul/releases) &nbsp;·&nbsp; [Changelog](https://github.com/Noah-OS/longhaul/blob/main/CHANGELOG.md)

| Version | What it holds |
|---|---|
| [**0.1.0**](https://github.com/Noah-OS/longhaul/releases/tag/v0.1.0)<br><sub>2026-10-21</sub> | The first release: `inspect` and `/longhaul:inspect`; the status line and the ledger; the guard, warn by default; the checkpoint; the plugin with its own marketplace; and the supervisor across your own subscriptions, opt-in. |

**Since 0.1.0, not yet released.** The default branch has moved on and its version still reads 0.1.0. Installing from the marketplace takes the default branch as it stands, so a new install already has these:

- `inspect` counts the searches (their runs and big results), says whether a code index was seen, and sums tokens by model, main conversation and subagents apart.
- The guard names a project's CodeGraph index to the model at a new session's start and at a context's twentieth search; it never denies a search.
- `LONGHAUL_INDEX=on` builds a CodeGraph or Trail-Code map, once, in the background, for a repository that has none.
- An account can be kept to some repositories: `longhaul add NAME EMAIL --repo PATH`.
- The Advisor experiment, off by default.
- The guard's second measured run (see [Measured](Measurements)).
