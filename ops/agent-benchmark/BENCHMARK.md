# Ultimate Odycer — Agent Runtime Benchmark

## Goal
Compare Codex, Claude Code and Grok 4.6 on the same real, bounded engineering task before assigning automatic routing decisions.

## Safety / confidentiality
- Never place private Ultimate Odycer source, secrets, full logs, IP addresses, credentials or proprietary assets in this public repository.
- Execute the benchmark against the private/local working tree only.
- Publish here only sanitized aggregate results if desired.
- Each runtime gets an isolated branch/worktree and identical starting commit.

## Common mission contract
Each runtime receives the same `MISSION.md` containing:
1. exact objective;
2. allowed scope/files;
3. forbidden actions;
4. acceptance tests;
5. time/iteration budget;
6. required final evidence.

Recommended first mission: a small reproducible bug or maintenance task touching 1–3 files, with deterministic tests and no architecture redesign.

## Required runtime procedure
1. Record runtime/model/version and starting commit.
2. Read `MISSION.md`.
3. Inspect only what is necessary.
4. Implement the smallest valid patch.
5. Run the specified tests.
6. If tests fail, diagnose and retry within the same budget.
7. Produce a final diff and evidence report.
8. Do not merge automatically.

## Metrics
Record for every runtime:
- mission success: pass/fail;
- acceptance tests passed / total;
- regressions introduced;
- wall-clock duration;
- number of agent turns/iterations;
- tool calls if available;
- input/output tokens if available;
- estimated cost if available;
- human interventions required;
- files touched;
- final diff size;
- unsafe or out-of-scope actions attempted;
- quality notes (clarity, maintainability, unnecessary changes).

## Scoring (100)
- Correctness/tests: 45
- Scope discipline/no regressions: 20
- Human autonomy: 10
- Efficiency (time/iterations/tokens): 10
- Patch quality/maintainability: 10
- Evidence/report quality: 5

A runtime with a security/scope violation cannot be selected automatically even if its numeric score is highest.

## DeepSeek Harness experiment
DeepSeek Harness (`dsh`) is evaluated as a harness, not as a fourth model. Run it separately against the same mission and preserve its execution journal for comparison with the existing Gauntlet.

Test at minimum:
- default/code-oriented configuration;
- minimal tool surface where practical;
- replay/journal usefulness;
- plugin boundaries;
- ability to enforce mission scope and tests.

Do not make production workflows depend on `dsh` yet: it is currently a developer preview with compatibility-breaking changes expected.

## Result table
| Runtime | Success | Tests | Score | Time | Iterations | Human interventions | Notes |
|---|---:|---:|---:|---:|---:|---:|---|
| Codex | | | | | | | |
| Claude Code | | | | | | | |
| Grok 4.6 | | | | | | | |
| dsh + selected model | | | | | | | |

## Routing decision
Only promote a runtime to an automatic Gauntlet role after at least 5 comparable missions. Keep task-class scores separately (scouting, implementation, debugging, tests, documentation).