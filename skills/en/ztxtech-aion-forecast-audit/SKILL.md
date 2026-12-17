---
name: ztxtech-aion-forecast-audit
description: Use when comparing forecast backtests across different history windows, checking skipped forecasts, or reporting coverage and paired errors.
license: MIT
source: https://github.com/ztxtech/aion/tree/Orca/skills/ztxtech-aion-forecast-audit
metadata:
  author: ztxtech
  category: research
---

# Audit forecast backtests on matched samples

## Overview

Audit forecast comparisons when a change in history window, data availability, or evaluation setup may change which examples get scored. Compare runs on shared forecast origins, recompute the metric with one evaluator, and report coverage separately from paired error. The checklist works by hand or with an agent; no AION setup or extra software is required.

## When to Use

- A run with a longer history appears to win because it skipped early or difficult forecast origins.
- Two forecast runs need comparison on common origins instead of their own-sample scores.
- You need to check whether training labels, features, revisions, or preprocessing used information available at each forecast origin.
- You need counts of missing, non-finite, masked, off-schedule, or unmatched forecast rows before reporting a score.

## Do not use

- Do not use this skill to train models, tune hyperparameters, or pick a forecasting method without row-level data.
- Do not shift origins, fill missing history, or drop valid rows to make runs look comparable.
- Do not report a paired score when the valid intersection is empty or when weights or units differ.
- Do not treat aggregate scores as enough evidence to rank runs; request row-level predictions and the test schedule first.

## Instructions

1. **Fix the evaluation set.** Ask for the planned forecast origins, test split, target observations and each run's predictions. If you have only aggregate scores, request row-level data before ranking runs. Freeze the schedule and target mask before inspecting errors.
2. **Check availability.** At each origin, verify that training labels, features, revisions and preprocessing used only information available then. Flag late inputs and rerun affected forecasts. Record insufficient history as missing coverage. Never shift an origin to fill a window.
3. **Pair one to one.** Within each run, key rows by series, target variable, origin in UTC, horizon and target timestamp. Check that the timestamp agrees with the horizon. List off-schedule keys separately and exclude them from all scores and coverage. Resolve duplicates and conflicting target values, versions or units before scoring. Count missing or nonfinite predictions, missing truth and masked rows separately. Show keys unique to each run and missing from both. If the valid intersection is empty, report no comparison.
4. **Rescore.** Use the same evaluator, units, mask, aggregation and prespecified weights for both runs. For mean absolute error (MAE), divide the sum of weighted absolute errors by the sum of weights on the same keys. Require finite, nonnegative weights and positive total weight for each reported group. Mark groups with no valid comparison explicitly. Report both paired MAEs and their difference by horizon alongside each run's own-sample MAE.
5. **Report coverage.** Give valid counts for each run and their intersection over the same eligible schedule. Describe which cases disappeared. Paired scores apply only to shared cases. For deployment, score the full schedule with the actual fallback or failure cost. If that policy is unknown, leave deployment performance open.

## Examples

Synthetic check: one hourly series, one-hour horizon, equal weights. History begins January 1 at 00:00 UTC. Each cell gives absolute error.

| Origin (UTC) | 24h history | 96h history |
| --- | ---: | ---: |
| Jan 2 00:00 | 10 | Missing history |
| Jan 5 00:00 | 1 | 2 |
| Jan 6 00:00 | 1 | 2 |

Own-sample MAE favors 96h (2 on 2/3 versus 4 on 3/3). On the two shared origins, 24h wins (1 versus 2). The 96h run skipped the hardest case for 24h. Its paired MAE is higher by 1.

## Limitations

- The audit depends on row-level predictions, the planned schedule, and target data supplied by the user; it cannot reconstruct skipped cases from aggregate metrics alone.
- Coverage and paired scores describe the evaluated sample. Deployment performance needs the fallback or failure policy for unforecastable origins.
- The checklist does not judge whether a model or data source is legally or ethically appropriate; verify those separately.

## Provenance

Adapted from the MIT-licensed `ztxtech-aion-forecast-audit` skill in ztxtech/aion. Maintained by ztxtech.
