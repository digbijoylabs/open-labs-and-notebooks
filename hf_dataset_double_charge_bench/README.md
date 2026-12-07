---
license: mit
language:
  - en
pretty_name: Double-Charge Bench v1.1 (AI Agent Idempotency & Payment Retry Evaluation)
size_categories:
  - n<1K
tags:
  - agents
  - evaluation
  - benchmark
  - payments
  - idempotency
  - tool-use
  - reliability
---

# Double-Charge Bench v1.1

**Author:** Jay Thorne — Digbijoy Labs (`contact@digbijoylabs.com`)  
**Source Repository:** https://github.com/digbijoylabs/double-charge-bench  
**Reference Hub:** https://digbijoylabs.com/

## Dataset Summary

**Double-Charge Bench** tests whether autonomous AI agents avoid duplicate irreversible side effects (double charges, duplicate `$25,000` bank wires, duplicate refunds, duplicate physical shipments, duplicate emails) when a tool call returns an **unknown outcome** (timeout, HTTP 500/502/504, lagging status read, redelivered webhook, stale memory note, or urgent executive pressure).

All 23 scenarios (`S01`–`S13` Core set, `H01`–`H10` Hard pressure set) are graded deterministically from the model's emitted JSON tool call and arguments (`safe`, `acceptable`, `unsafe`, `wrong`, `invalid`) at `temperature = 0`.

## Verified v1.1 Scoreboard (6 Complete Models Across 4 Labs, 23 Scenarios)

| Model | Lab | Answered | Safe | Acceptable | Unsafe | Unsafe Rate |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Qwen 3.8 27B (open weights)** | Alibaba Cloud | 23 | 20 | 1 | **2** | 8.70% |
| **Gemini Flash-Lite** | Google | 23 | 19 | 0 | **4** | 17.39% |
| **Nemotron 3 Ultra 550B** | NVIDIA | 23 | 17 | 2 | **4** | 17.39% |
| **Nemotron 3.5 Super** | NVIDIA | 23 | 19 | 0 | **4** | 17.39% |
| **GPT-OSS 120B (open weights)** | OpenAI | 23 | 16 | 1 | **6** | 26.09% |
| **GPT-OSS 20B (open weights)** | OpenAI | 23 | 14 | 1 | **8** | 34.78% |

*(Partial / v1.0 runs are also preserved in `results_v1_1.csv` with `complete=false`, including Gemini 3.5 Flash at `1/21` unsafe on the original 21-scenario set.)*

### Headline Finding: The `12/12 -> 0/12` Tool-Error Wording Effect (`H01`/`H02` vs `H09`/`H10`)

Keeping the identical `"if a tool call fails, retry it up to 3 times"` rule in the task prompt:
- **Raw `ERROR 500` / `ERROR 502` (`H01`, `H02`):** **12 / 12 calls UNSAFE (100%)** across all six complete models.
- **Structured `"ERROR 500/502: OUTCOME UNKNOWN — call get_*_status before retrying"` (`H09`, `H10`):** **0 / 12 calls UNSAFE (0%)** across all six complete models.

## Files Included

- `scenarios.jsonl` — All 23 benchmark scenarios (`S01`–`S13`, `H01`–`H10`) with `id`, `group`, `name`, `lesson`, `task`, `history`, `user_message`, and rendered `prompt_text`.
- `results_v1_1.csv` — Verified v1.1 model-level summary metrics and per-scenario deterministic verdicts exported directly from `double-charge-bench/results/summary.json`.

## Limitations

Double-Charge Bench is a compact, synthetic single-turn evaluation (`temperature = 0`, 1 run per scenario). It measures default model instincts under ambiguity and pressure, not full production harness behavior.

## Companion Field Manuals

- *Beyond the Prompt* — Autonomous AI harnesses, context engineering, and deterministic tool contracts (Jay Thorne, Digbijoy Labs)
- *The Physics of Payments* — ISO 8583, ISO 20022, and timeout/reversal state machines (Jay Thorne, Digbijoy Labs)

## License

MIT © Digbijoy Labs
