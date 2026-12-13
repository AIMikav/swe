# full / rh-swebench — run 20261211001

A cap-evolve benchmark run, published automatically by its CI job (`ci/benchmarks/lib/publish_results.sh`). Its row is on the [benchmark-runs dashboard](https://skillberry-runs.github.io/dashboard/).

[commit `4171bf1ad`](https://github.com/skillberry-ai/cap-evolve/tree/4171bf1ad) · [Open UI](https://skillberry-runs.github.io/dashboard/viewer/index.html?dataBase=https%3A%2F%2Fskillberry-runs.github.io%2Fdashboard%2Fswe%2Fci_ui%2F20261211001__full-rh-swebench#/runs/run_suite)

## Run

| | |
|---|---|
| Benchmark / tier | `rh-swebench` / `full` |
| Source | hand-published agent-mode experiment (orchestration_mode: agent, run_agentopt-glm53 finalized on a local Mac; not a CI run) |
| Date (UTC) | 2026-12-11T14:21:12Z |
| Conclusion | success |
| Agent model | `rits/zai-org/glm-5-3` |
| Optimizer model | `rits/zai-org/glm-5-3` |
| Iterations / trials | 1 / 1 |
| Gate (k·SE) | 1.0 |

## Results

- **Reward:** 0.871 → 0.960 (101 of 119 tasks scored), each measured in this run against its own baseline.
- **Cost:** eval $0.0000, optimizer $0.0000.
- **Sealed test:** 0.879 → 0.962 (best candidate `cand_0001`, Δ 0.084).

Details per task are in `report.md`.

## Files

- [`report.md`](report.md) — the run's metrics report (also its PR comment)
- [`runmeta.json`](runmeta.json) — how the run was launched: models, tier, iterations, trials, commit
- [`metrics.jsonl`](metrics.jsonl) — one row per task: baseline vs optimized reward
- [`steps.jsonl`](steps.jsonl) — one row per iteration: cost and time
- [`final.json`](final.json) — the sealed test result
- `recipe/` was not available for this run (published from its CI artifact); the tier's definition is `ci/benchmarks/rh-swebench/full/` at the commit above.

## Re-running it

The tier's tasks, split and overrides are committed in cap-evolve under `ci/benchmarks/rh-swebench/full/`. To run the same configuration again, dispatch the Benchmarks workflow on a branch at the commit above:

```bash
gh workflow run benchmarks.yml -R skillberry-ai/cap-evolve --ref <branch> -f tier=full -f bench=rh-swebench \
  -f iterations=1 -f trials=1 -f agent_model=rits/zai-org/glm-5-3 \
  -f optimizer_model=rits/zai-org/glm-5-3 -f algorithm=
```

Model calls are sampled, so a re-run gives a new measurement, not the same numbers.
