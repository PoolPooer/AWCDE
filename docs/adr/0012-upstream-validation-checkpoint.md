# ADR 0012 Prioritize a bounded upstream validation checkpoint

Status: Proposed; prepared for repository review
Date: 2026-12-16

## Context

Existing projects now cover substantial portions of the planned benchmark, analysis and reporting workflow. In particular, inference-perf already has comparison documentation, a two-client workload comparison harness and a version-aware configuration converter. An open umbrella issue is not evidence that these components are missing.

The historical AWCDE baseline used a vLLM 0.32.0 client. The current converter excludes that version from its verified registry. The [recorded preflight](../research/upstream-validation-checkpoint.md) confirms the expected refusal, not a defect or a need for a new engine. Upstream demand for supporting this older client remains unconfirmed.

## Decision

Prioritize [#27](https://github.com/PoolPooer/AWCDE/issues/27) before further EXP-001 collection or standalone implementation. Allocate two focused engineering days from the remaining POC budget to test contribution fit. A concrete justified contribution may receive an explicit extension to at most five total days; waiting for upstream review is not engineering effort or approval to expand scope.

Keep AWCDE as the experiment and evidence record. Prepare a bounded proposal for the current upstream owner, validate existing tooling and contribute only a requested compatibility, test or documentation improvement. A decision that the existing tools suffice is a successful checkpoint outcome.

This changes execution priority under the existing reuse principle and proceed/pivot/stop gate. It does not alter constitution v3.0.0, EXP-001 acceptance criteria or ADR-0011's advisory gate. The original experiment and advisory tasks remain uncompleted and deferred. PR #14 remains separate.

## Alternatives and consequences

- Resuming the full standalone experiment immediately risks duplicating completed upstream work.
- Adding a historical version merely because it is absent risks maintaining support nobody needs; prefer the supported pin when appropriate.
- A new wrapper, schema or LLM layer would need a separate demonstrated requirement and decision.
- No upstream acceptance, assignment or review time is assumed. The proposal is prepared but not posted.

The README, delivery plan, task index and quickstart point to this checkpoint. The original specification and templates retain their existing evidence and reuse requirements; no experiment is marked complete.
