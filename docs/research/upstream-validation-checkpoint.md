# Upstream validation checkpoint

Date: 16 December 2026. Tracking: [#27](https://github.com/PoolPooer/AWCDE/issues/27), under [#16](https://github.com/PoolPooer/AWCDE/issues/16).

## Objective and effort limit

Determine whether one small contribution to inference-perf would help engineers reproduce and interpret cross-tool benchmark comparisons. Start with existing code and one workload. Keep AWCDE as the evidence record while evaluating that contribution.

Use two focused engineering days for the initial decision, within the remaining original POC budget. Extend to at most five total only for a demonstrated, useful contribution. Upstream response time is outside this effort estimate. If the owner has not responded, record that and pause speculative implementation.

## What is already available upstream

Inspected inference-perf commit: [`a340ec1eab3d33e197ec2204743b3172f0d1e27f`](https://github.com/kubernetes-sigs/inference-perf/tree/a340ec1eab3d33e197ec2204743b3172f0d1e27f).

- [Comparison guidance](https://github.com/kubernetes-sigs/inference-perf/blob/a340ec1eab3d33e197ec2204743b3172f0d1e27f/docs/comparability.md) documents workload, token-counting, warmup and measurement differences.
- The [comparison harness](https://github.com/kubernetes-sigs/inference-perf/blob/a340ec1eab3d33e197ec2204743b3172f0d1e27f/e2e/tests/parity/README.md) records traffic at a simulated endpoint. Its documentation reports previous vLLM 0.32.0 case passes. AWCDE has not independently reproduced those runs.
- The [converter registry](https://github.com/kubernetes-sigs/inference-perf/blob/a340ec1eab3d33e197ec2204743b3172f0d1e27f/inference_perf/tools/convert/versions.py) accepts vLLM 0.10.0 and 0.34.0. It does not accept 0.32.0. Harness history and converter support are different facts.
- [Issue #481](https://github.com/kubernetes-sigs/inference-perf/issues/481) is open and assigned. Its scope includes diagnostic comparisons; substantial supporting code already exists. An open umbrella issue is not an unimplemented feature list.

## Completed local preflight

The upstream worktree was clean. PDM 2.29.8 created a Python 3.12.16 environment and installed the upstream locked dependencies through `pdm run setup`; no upstream source or dependency files were changed.

Executed from the inference-perf checkout:

```bash
pdm info
pdm run python -V
pdm run pytest \
  tests/required/tools/test_convert_vllm_bench.py \
  tests/required/tools/test_convert_cli.py \
  tests/required/tools/test_convert_parity.py \
  -q --tb=short -o log_cli=false
```

Observed result: **143 passed in 8.65s**. These are existing converter and mapping-fixture tests, not the live two-client comparison harness, a full upstream test suite or a GPU benchmark.

The [raw preflight record](evidence/2026-12-16-converter-preflight.json) preserves the source commit, lockfile hash, Python/package versions, commands, exit codes, stdout and stderr for three offline invocations:

| Declared peer version | Observed exit | Observed output | Interpretation |
| --- | --- | --- | --- |
| v0.32.0 | 2 | Refusal; no configuration on stdout | Version is not in the verified registry. Expected protective behaviour. |
| v0.34.0 | 0 | Configuration with assumptions and differences | Positive control for conversion only. |
| v99.0.0 | 2 | Refusal; no configuration on stdout | Unknown-version negative control remains effective. |

The argument shape uses 60 requests, 512 input tokens, 128 output tokens, 1 request/s and 5 warmup requests, reflecting numbers from the historical AWCDE baseline. It is a representative test input, not a recovered original command or replay of that run. No model was loaded, no vLLM client was executed and no inference requests were sent. The missing-PyTorch warning in stderr is retained; these offline checks did not require a model runtime.

To reproduce the historical-version refusal after the upstream setup:

```bash
pdm run inference-perf-convert vllm-bench --peer-version v0.32.0 -- \
  --model awcde-qwen25-3b --dataset-name random \
  --num-prompts 60 --request-rate 1 \
  --random-input-len 512 --random-output-len 128 \
  --seed 42 --num-warmups 5
```

Expected exit: 2, with no emitted configuration. The other exact commands are stored in the JSON record. Its v0.34.0 output is not an approved runnable benchmark configuration: it contains warmup/sampling differences and a served-model alias that is not a verified tokenizer identifier. Relabelling an old invocation as a newer version is not a compatibility fix.

## Immediate work and acceptance

| Order | Work | Evidence needed to finish |
| --- | --- | --- |
| 1 — done | Inspect implementation and run the offline preflight | Pinned sources, 143 existing tests passed and three recorded version-guard outcomes. |
| 2 | Agree a useful slice with the existing issue owner | Confirm whether historical converter support, current-pin validation or another narrowly specified test would help. Check for overlapping work before implementation. |
| 3 | Run the existing two-client harness | Exact client versions, workload cases, actual recorded requests, full results and explicit skips. Both client legs must execute to claim a comparison. |
| 4 | Make one accepted change, if needed | Required upstream tests and a reproducible before/after result, or a documented finding that existing tooling is sufficient. |

At the two-day checkpoint, record the remaining gap, who needs it, expected benefit and remaining effort. Proceed only when the contribution is concrete and useful. An unlisted older version alone is not enough justification. Prefer the already supported client when it answers the engineering question; choosing a benchmark client does not require upgrading the serving deployment.

## Next validation procedure — not yet executed

Use the upstream PDM environment and read its current contribution instructions. Obtain a runnable benchmark client matching the harness's verified pin before enabling its required-client check. Record the checkout and client revision; re-check the pin if upstream has moved.

From that checkout, with `VLLM_BENCH_BIN` set to the verified client's executable, the upstream entry point is:

```bash
VLLM_REQUIRED=1 pdm run pytest e2e/tests/parity -q
```

Do not count missing-client skips as validation. The simulated endpoint tests request generation and accounting; it cannot establish model latency, GPU capacity or queueing behaviour. Use it before allocating GPU time. A later real-endpoint run requires a current environment check and a bounded protocol; the November cluster state is historical.

If the chosen change requires more version-specific coverage, extend the existing implementation and tests. Do not copy the 0.34.0 registry entry under a 0.32.0 label without checking the relevant source and actual client behaviour. Keep unknown-version refusal and the distinction between workload mismatch and metric disagreement.

## Draft upstream proposal — not posted

> I'm evaluating a small contribution around #481 using an existing OpenShift benchmarking workflow. I have read the comparison harness and converter, and the 143 existing vLLM-converter/CLI/mapping tests passed locally at a340ec1e. Our historical client was vLLM 0.32.0; the converter correctly refuses that version, while the harness documentation records prior 0.32.0 runs. Before adding older-version support, would verification of the currently pinned two-client path be more useful? I can contribute one reproducible compatibility, test or documentation improvement agreed with the current owner. I have not independently run the two-client harness yet.

Follow the upstream [contribution process](https://github.com/kubernetes-sigs/inference-perf/blob/a340ec1eab3d33e197ec2204743b3172f0d1e27f/CONTRIBUTING.md), including agreement on the issue assignment before an upstream PR. No outreach, assignment or acceptance is claimed here.

## Effect on the existing project

This checkpoint informs #19 and #24 under the existing reuse principle. EXP-001, the original #17–25 tasks and their acceptance criteria remain uncompleted and deferred. The preflight does not close them. No new benchmark engine, shared report format, dashboard, advisory model or cluster resource is part of this work.

inference-perf is the immediate candidate for a contribution. llm-d-benchmark and Prism remain possible homes for later evidence interpretation or explanation work only if a separate gap is demonstrated. PR #14 remains untouched.
