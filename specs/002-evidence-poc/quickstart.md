# Planning quickstart

There is no runnable AWCDE engine or verified benchmark command in this snapshot.

**Current work (16 December 2026):** start with [#27](https://github.com/PoolPooer/AWCDE/issues/27) and the [upstream validation checkpoint](../../docs/research/upstream-validation-checkpoint.md). It contains executed offline converter checks and a distinct, unexecuted two-client validation step. The EXP-001 instructions below remain deferred.

Read the [charter](../../docs/research/poc-charter.md), [tasks](tasks.md) and [protocol](../../benchmarks/experiments/EXP-001-load-response/protocol.md). Complete the environment and tool-selection fields before running experiments.

This change is prepared on `002-evidence-poc` against main at `de0fd6a93a0a9e017c7643c5bac12fbaffc8bd6e`. Review the draft PR and merge through the normal repository workflow. PR #14 remains separate. The migration inventory in `docs/research/migration-manifest.json` records additions, changes and historical moves.

Spec Kit's active feature folder is `specs/002-evidence-poc/`, selected by `.specify/feature.json`. The Bash prerequisite checker has been exercised on this branch. Full workflow generation and Cursor integration remain unverified; inspect generated context and do not use archived specs to generate tasks.

Record tool-specific execution and reanalysis commands here only when they have been run successfully. Do not reuse the archived REST API quickstart as an executable implementation.
