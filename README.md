# TundraBench

TundraBench is the frozen benchmark and evaluation harness used in:

> **TundraTrace: Evaluating Compact Runtime Evidence in LLM Program Repair**

This repository preserves the released benchmark snapshot as a self-contained
package.

## Contents

- `bench/tasks/pilot/` - frozen 36-task final benchmark inventory
- `bench/prompts/v2/` - frozen final prompt templates
- `bench/scripts/` - prompt generation, scoring, audit, and summary tools
- `bench/results/` - released final-study outputs and audit files
- `docs/` - benchmark methodology, leakage rubric, and reproduction notes
- `src/tundra/` - interpreter source required by the released scorer

## Reproduce the Final Tables

Compile the interpreter:

```sh
javac -d out src/tundra/*.java
```

Summarize the frozen final run:

```sh
python3 bench/scripts/summarize_results.py \
  bench/results/final/combined-results.csv \
  --json
```

Audit strict-versus-normalized scoring gaps:

```sh
python3 bench/scripts/audit_strict_normalized_gaps.py \
  bench/results/final/combined-results.csv \
  --output /tmp/strict-normalized-gaps.csv
```

Recompute paired bootstrap intervals:

```sh
python3 bench/scripts/paired_bootstrap_ci.py \
  bench/results/final/combined-results.csv
```

## Preservation Note

The released scorer expects a local Tundra interpreter, so this first standalone
snapshot includes the interpreter source rather than introducing a new dependency
on another repository after the fact.

## Related Repositories

- [`TundraCore`](https://github.com/ustinvaskin/TundraCore) - small interpreted language snapshot
- [`TundraTrace`](https://github.com/ustinvaskin/TundraTrace) - trace-enabled runtime-evidence snapshot
- [`TundraTrace-artifacts`](https://github.com/ustinvaskin/TundraTrace-artifacts) - frozen citable artifact bundle for the paper
