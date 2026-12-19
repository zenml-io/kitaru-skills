---
name: kitaru-policy-checks
description: Author, split, verify, and self-audit hybrid Kitaru policy checks combining deterministic `kitaru_evaluator.policy_rules` with evidence-gated `kitaru-typesafe-evaluator` checks, optional `everystate` TLA+ spec verification, and mutation/telemetry self-auditing. Use when turning an agent's operational policy into reusable Kitaru evaluators, deciding which rules belong in deterministic code vs a calibrated model judge, checking a policy spec for contradictions or silent-pass loopholes, or auditing telemetry coverage and evaluator blind spots before replay.
---

# Kitaru Policy Checks

Turn an agent's written rules into a fail-closed hybrid check pipeline: fast, zero-cost deterministic checks for exact facts, paired with evidence-gated TypeSafe (`jev`) questions for narrow English and subjective taste.

## Required contracts

Verify installed package support before authoring or running commands:

- `kitaru_evaluator.policy_rules:policy_rules`, `kitaru_evaluator.spec_verify:verify_policy_spec`, and `kitaru_evaluator.self_audit:audit_policy_spec` require `kitaru-evaluator` with the `policy_rules` feature (`zenml-io/kitaru#1752`).
- `when`, `require_evidence`, and `ChoiceQuestion.decisive_at` require `kitaru-typesafe-evaluator` with evidence gates (`zenml-io/kitaru#1753`).
- Optional `everystate` model checking runs only when the `everystate` binary is on `PATH`; static consistency checks still run without it.

If an installed package does not expose these fields yet, stop and report the exact missing contract instead of inventing workaround REST calls or silent fallbacks.

## Step 1: Split every policy rule into three buckets

Never dump an entire policy and raw 50-turn trace into one LLM prompt. Classify each requirement before writing config:

1. **Bucket 1 — Deterministic facts (`kitaru_evaluator.policy_rules:policy_rules`):** Use code for tool ordering (`tool_before_action`), entity ownership and numeric caps (`entity_match_and_bound`), cross-tool limits with optional category matching (`cross_tool_threshold`), risk-flag prohibitions with required alternatives (`forbid_action_when_field`), and forbidden text patterns (`no_text_leak`). Runs offline in sub-millisecond time at `$0`.
2. **Bucket 2 — Narrow English facts (`kitaru-typesafe-evaluator` `choice` + `when` + `require_evidence`):** Use a calibrated Decisions model only where plain English must be read (for example: customer defect vs preference, or whether the reply matches the executed tool action). Pass `when` so irrelevant sessions skip at `$0`, narrow `include` so `jev` sees only the relevant fields, and set `require_evidence` so missing or redacted fields hold (`passed=None`) without calling TypeSafe.
3. **Bucket 3 — Subjective taste (`kitaru-typesafe-evaluator` `choice` or `noul` + `decisive_at`):** Use for tone, empathy, or clarity. Set `decisive_at` (for example `0.85`) so confident answers pass or fail automatically and borderline scores hold (`passed=None`) for human review.

Read [references/policy-rules-and-gates.md](references/policy-rules-and-gates.md) for exact parameter schemas, JSON Pointer conventions, and a complete worked example.

## Step 2: Verify the policy spec at authoring time

Before running a new policy config on a full cohort, verify it with `verify_policy_spec(params)`:

- **Static consistency (always runs):** Fails on prerequisite cycles (`A` before `B` before `A`) and single-rule self-contradictions (a rule forbidding its own `required_alternative_tool` or requiring a tool before itself).
- **Protocol model check (when `everystate` is installed):** Compiles `tool_before_action` and `forbid_action_when_field` rules into `PolicyProtocol.tla` and checks derived safety invariants plus deadlock freedom — catching cross-rule contradictions that make a required alternative tool unreachable.
- **Combiner loophole check (when `everystate` is installed):** Compiles `combine` into `PolicyCombiner.tla` and proves `NoSilentPassOnFailure` and `NoSilentPassOnHeld` across every verdict combination. Keep `hold_on_any_held: true` so a missing-telemetry or low-confidence `held` check never silently turns into an overall `PASS`.

If `verify_policy_spec` reports a failure or counterexample, fix the policy config before registering or running the evaluator.

## Step 3: Self-audit against real sessions

Run `audit_policy_spec(sessions, params, candidate_evaluator=...)` on a representative sample of recorded sessions before trusting the checks:

- **Vacuity:** Inspect `vacuous_rules` to spot rules that never triggered on your sample (for example a misspelled tool name or pointer path).
- **Telemetry diagnosability:** Compare `telemetry_full` vs `telemetry_stripped_outputs` to confirm which tool outputs and fields your instrumentation must preserve so rules stay decided instead of returning `held`.
- **Verified mutation blind spots:** Inspect `mutation_rows` and `candidate_blind_spots` to see whether a candidate evaluator misses planted bugs (dropped lookups, swapped owners, exceeded thresholds, leaked secrets). Only mutations confirmed to violate the target rule (`policy_caught=True`) count as blind spots; inspect `unverified_mutations` if a custom regex had no matching witness.

## Step 4: Preserve fail-closed verdicts and human calibration

- **Never collapse `held` into `pass` or `fail`:** Missing telemetry (`missing_evidence`), skipped scope (`not_applicable`), and low-confidence model answers (`confidence < decisive_at`) all carry `passed=None`. Use `combine_policy_verdicts(..., hold_on_any_held=True)` when aggregating deterministic and external verdicts.
- **Keep the human-review boundary:** Agent-authored rubrics and synthetic mutations do not replace human labels. Hand off Bucket 2 and Bucket 3 `kitaru-typesafe-evaluator` questions to `kitaru-validate-evaluator` to compare against criterion-specific human verdicts before relying on them in regression checks.
- **Verify fixes through replay:** Once the policy rules and calibrated evaluators are accepted on a cohort, hand off to `kitaru-replay-experiment` with an explicit tool policy to test a candidate prompt or code fix.
