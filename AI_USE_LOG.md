# Generative-AI Use Log

> If no generative AI was used, write `No generative AI used` in the declaration
> and leave the activity tables empty. Never paste personal, confidential, or
> restricted data here.

## Declaration

**Team:** `Blue Pegasus` (solo: Othman Bouchentouf, ob250990)  
**Generative AI used:** `yes`  
**Declaration:** `Claude Code (Anthropic, Claude Opus) was used as a coding and explanation assistant for TD1. Every retained output was re-run and checked by the student listed below.`

We understand that AI output is neither experimental evidence nor a scientific
source. We verified every retained contribution against submitted code,
configuration, data provenance, primary sources, and result artifacts.

## Material-use record

| ID | Date | Tool/model if visible | Purpose | Input-context description | Output retained or rejected | Verification performed | Affected artifact paths | Student(s) responsible |
|---|---|---|---|---|---|---|---|---|
| AI-01 | `2026-12-23` | `Claude Code (Claude Opus)` | Draft the TD1 notebook: temporal contract, invariants with negative tests, three baselines, leakage/alignment guards, failure period, evidence record | Public course bundle only (TD1 README/rubric, shared/ code, public development CSV); no protected data | Notebook code and outputs retained; AI-written interpretation rejected and replaced by the student's own | Restart-and-run-all in the locked uv environment; scores identical across two runs; data SHA256 matched PUBLIC_RELEASE_SHA256SUMS; negative tests fail as expected | `02_labs/TD1_temporal_data_baselines/TD1_completed.ipynb`, `02_labs/TD1_temporal_data_baselines/outputs/` | `Othman Bouchentouf` |
| AI-02 | `2026-12-23` | `Claude Code (Claude Opus)` | Initialize this portfolio from the course template and pre-fill TD1 records | Course template files only | Retained after review | Paths checked to resolve inside the repository | `CONTRIBUTIONS.csv`, `claims_evidence.csv`, `data/README.md`, `AI_USE_LOG.md` | `Othman Bouchentouf` |
| AI-03 | `2026-12-23` | `Claude Code (Claude Opus)` | Draft the TD2 notebook: rolling-origin protocol, explicit 3x3 fit loop with warnings/convergence capture, summary, Ljung-Box diagnostics, frozen SARIMA selection rule | Public course bundle only (TD2 README/rubric, shared/ code, public development CSV); no protected data | Notebook code and outputs retained; AI-written interpretation replaced by the student's own | Restart-and-run-all in the locked uv environment; result tables identical to the first run (runtimes excepted); 3 origins x 3 models asserted; all fits converged with 0 warnings | `02_labs/TD2_rolling_origin_models/TD2_completed.ipynb`, `02_labs/TD2_rolling_origin_models/outputs/` | `Othman Bouchentouf` |
| AI-04 | `2026-12-23` | `Claude Code (Claude Opus)` | Draft the TD3 notebook: env check, MDP contract, hand-checked reward decomposition and negative tests, random/reorder policies, explicit common-episode evaluator cross-checked against the course evaluator, episode-trace diagnostic | Public course bundle only (TD3 README/rubric, shared/ code); no hidden seeds | Notebook code and outputs retained; AI-written interpretation replaced by the student's own | Restart-and-run-all in the locked uv environment; result CSVs byte-identical to the first run; own evaluator equals shared evaluate_policies (assert_frame_equal); environment source hash recorded | `02_labs/TD3_mdp_reward_baselines/TD3_completed.ipynb`, `02_labs/TD3_mdp_reward_baselines/outputs/` | `Othman Bouchentouf` |
| AI-05 | `2026-12-23` | `Claude Code (Claude Opus)` | Draft the TD4 notebook: explicit epsilon-greedy Q-learning loop, target tests, hand-checked update, training trace, policy map, development comparison on disjoint seeds, Q-table freeze with SHA256 | Public course bundle only (TD4 README/rubric, shared/ code); no hidden seeds | Notebook code, outputs and frozen Q-table retained; AI-written interpretation replaced by the student's own | Restart-and-run-all in the locked uv environment; Q-table and all result CSVs byte-identical to the first run (sha256 61cce191...); course target tests pass; training/development seed sets asserted disjoint | `02_labs/TD4_tabular_q_learning/TD4_completed.ipynb`, `02_labs/TD4_tabular_q_learning/outputs/`, `02_labs/TD4_tabular_q_learning/q_table.npy`, `02_labs/TD4_tabular_q_learning/q_table_config.json` | `Othman Bouchentouf` |

## Corrections and rejected suggestions

When material AI assistance was used, record at least one correction or rejected
suggestion. This shows verification; it is not a penalty.

| AI ID | Problem found | How it was detected | Correction or decision |
|---|---|---|---|
| AI-01 | First run of the notebook used the system Python kernel instead of the locked environment and failed (`statsmodels` missing) | Execution error during restart-and-run-all | Re-ran through `uv sync --frozen` + `uv run`; documented the command in README |
| AI-01 | The generated interpretation cell was not in the student's own words, as required by the AI-use policy | Student review of the notebook before submission | Replaced it with an interpretation written by the student (In [5]); notebook re-run top to bottom |
| AI-03 | The evidence record `td2_evidence.json` did not list itself in its own artifact list | Review of the JSON against the outputs folder | Fixed the record cell to include it; re-ran the notebook |
| AI-03 | The generated interpretation cell was not in the student's own words | Student review before submission | Replaced it with the student's interpretation (In [5]); notebook re-run top to bottom |
| AI-04 | First version of the sign-flip negative test was fragile (could pass for the wrong reason) | Review of the test logic against the declared transition | Replaced with a dedicated `assert_reward_is_negative_cost` check on the hand-computed transition |
| AI-04 | The generated interpretation cell was not in the student's own words | Student review before submission | Replaced it with the student's interpretation (In [5]); notebook re-run top to bottom |
| AI-05 | First draft described Q-learning vs reorder as a "tie within noise", which hid that Q-learning was never cheaper | Seed-by-seed check of the development results | Reworded to "never cheaper: equal on 3 seeds, worse on 2" and verified that the tied seeds never visit the one state where the policies differ |
| AI-05 | The generated interpretation cell was not in the student's own words | Student review before submission | Replaced it with the student's interpretation (In [5]); notebook re-run top to bottom |
