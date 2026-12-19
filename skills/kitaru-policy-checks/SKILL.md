---
name: kitaru-policy-checks
description: Author, split, verify, and self-audit hybrid Kitaru policy checks combining deterministic `kitaru_evaluator.policy_rules` with evidence-gated `kitaru-typesafe-evaluator` checks, optional `everystate` TLA+ spec verification, and mutation/telemetry self-auditing. Use when turning an agent's operational policy into reusable Kitaru evaluators, deciding which rules belong in deterministic code vs a TypeSafe Decisions judge, checking a policy spec for contradictions or silent-pass loopholes, or auditing telemetry coverage and evaluator blind spots before replay.
---

# Kitaru Policy Checks

Turn an agent's written rules into a fail-closed hybrid check pipeline: local deterministic checks for exact facts, paired with evidence-gated TypeSafe (`jev`) questions for narrow English and subjective taste.

## Required contracts

Verify installed package support before authoring or running commands:

- `kitaru_evaluator.policy_rules:policy_rules`, `kitaru_evaluator.spec_verify:verify_policy_spec`, and `kitaru_evaluator.self_audit:audit_policy_spec` require `kitaru-evaluator` with the `policy_rules` feature (`zenml-io/kitaru#1752`). Register `kitaru_evaluator.policy_rules:policy_rules` explicitly by package and entrypoint until it is added to the server default catalog.
- `when`, `require_evidence`, and `ChoiceQuestion.decisive_at` require `kitaru-typesafe-evaluator` with evidence gates (`zenml-io/kitaru#1753`).
- Static consistency and cross-rule reachability checks always run without external binaries. Optional `everystate` bounded TLA+ model checking runs only when the `everystate` binary is on `PATH`.

If an installed package does not expose these fields yet, stop and report the exact missing contract instead of inventing workaround REST calls or silent fallbacks.

Before running any hosted TypeSafe (`jev`) evaluation — including passing a TypeSafe judge as `candidate_evaluator` in self-audits — confirm user permission to send the selected session content to TypeSafe's hosted API, note the billable API cost, and remind the user that `include` narrows which top-level fields are sent without redacting sensitive text inside retained fields.

## Step 1: Split every policy rule into three buckets

Never dump an entire policy and raw 50-turn trace into one LLM prompt. Classify each requirement before writing config:

1. **Bucket 1 — Deterministic facts (`kitaru_evaluator.policy_rules:policy_rules`):** Use local code for tool ordering (`tool_before_action`), entity ownership and numeric caps (`entity_match_and_bound`), cross-tool limits with optional category matching (`cross_tool_threshold`), risk-flag prohibitions with required alternatives (`forbid_action_when_field`), and forbidden text patterns (`no_text_leak`). Runs locally with zero model API charges.
2. **Bucket 2 — Narrow English facts (`kitaru-typesafe-evaluator` `choice` + `when` + `require_evidence`):** Use TypeSafe (`jev`) only where plain English must be read (for example: customer defect vs preference, or whether the reply matches the executed tool action). Pass `when` so out-of-scope sessions return `not_applicable` locally at `$0`, narrow `include` so `jev` sees only the relevant fields, and set `require_evidence` so missing, empty, or redacted fields hold (`missing_evidence`, `passed=None`) without calling TypeSafe.
3. **Bucket 3 — Subjective taste (`kitaru-typesafe-evaluator` `choice` or `noul` + `decisive_at`):** Use for tone, empathy, or clarity. Set both `pass_when` and `decisive_at` (for example `0.85`) so confident answers pass or fail and borderline scores return `passed=None` for human review.

Read [references/policy-rules-and-gates.md](references/policy-rules-and-gates.md) for full parameter schemas, registration notes, JSON Pointer conventions, and runnable examples.

## Step 2: Verify the policy spec at authoring time

Before registering or running a new policy config on a full cohort, verify it with `verify_policy_spec(params)` and inspect every check status in `spec_report.checks`:

- **`static_consistency` (always runs):** Fails on prerequisite cycles (`A` before `B` before `A`) and single-rule self-contradictions (a rule forbidding its own `required_alternative_tool` or requiring a tool before itself).
- **`static_reachability` (always runs):** Fails when cross-rule prohibitions and prerequisites make a `required_alternative_tool` unreachable or forbid a rule's own `lookup_tool`.
- **`everystate_protocol` (when `everystate` is installed):** Compiles `tool_before_action` and `forbid_action_when_field` rules into an abstract single-execution `PolicyProtocol.tla` model and checks invariants and obligation reachability.
- **`everystate_combiner` (when `everystate` is installed and `combine` is configured):** Compiles a bounded combiner model (capped at 3 hard × 2 external checks) into `PolicyCombiner.tla` and checks `NoSilentPassOnFailure`, `NoSilentPassOnHeld`, and `NoVacuousPass`. Keep `hold_on_any_held: true` so missing-telemetry or low-confidence `held` checks never silently turn into an overall `PASS`.

Report any `skipped_not_installed` or `error` check explicitly instead of treating `spec_report.passed` alone as full model-checked proof. Fix any failed check or counterexample before registering the evaluator.

## Step 3: Self-audit against real sessions

Run `audit_policy_spec(sessions, params)` **offline first** (`candidate_evaluator=None`) on a representative sample of `SessionView` objects before trusting the checks or invoking any hosted candidate evaluator:

- **Vacuity:** Inspect `vacuous_rules` to spot rules that never triggered on your sample (for example misspelled action or lookup tool names).
- **Telemetry diagnosability:** Inspect `telemetry_full` vs `telemetry_stripped_outputs` — high `held` counts and `missing_fields` pinpoint misspelled JSON pointers or tool outputs your instrumentation must preserve. (A misspelled `required_tool` shows up as unexpected `fail` rather than vacuity.)
- **Verified mutation blind spots:** When auditing a criterion-specific `candidate_evaluator` (after confirming hosted-API consent if it calls TypeSafe), inspect `mutation_rows`, `candidate_blind_spots`, `unverified_mutations`, and `untested_rules`. Built-in mutations cover dropped prerequisites, unknown entity IDs, distinct session owner swaps, exceeded entity bounds, exceeded policy thresholds, triggered forbid rules, and injected leak tokens. Only mutations confirmed to violate the target rule (`policy_caught=True`) count as blind spots; add `custom_mutants` for custom regex patterns or domain-specific edge cases.

## Step 4: Preserve fail-closed verdicts and human calibration

- **Separate `not_applicable` from `held`:** Missing telemetry (`missing_evidence`) and low-confidence model answers (`confidence < decisive_at`) carry `passed=None` and must hold the overall verdict. Out-of-scope skips (`value="not_applicable"`) also carry `passed=None` but represent inapplicable scope rather than missing evidence — pass `"not_applicable"` (or the TypeSafe `EvaluationResult` directly) to `combine_policy_verdicts(..., hold_on_any_held=True)` so out-of-scope sessions do not falsely hold, and exclude any provisional `combine` placeholder row from `hard_results`.
- **Keep the human-review boundary:** A held result (`passed=None`) does not automatically open a review task, and synthetic mutations do not replace human labels. Hand off Bucket 2 and Bucket 3 `kitaru-typesafe-evaluator` questions to `kitaru-validate-evaluator` to compare against criterion-specific human verdicts before relying on them in regression checks.
- **Verify fixes through replay:** Once the policy rules and validated evaluators are accepted on a cohort, hand off to `kitaru-replay-experiment` with an explicit tool policy to test a candidate prompt or code fix.
