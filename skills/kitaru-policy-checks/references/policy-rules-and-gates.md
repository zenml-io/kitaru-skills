# Policy Rules and Evidence Gates Reference

This reference documents the parameter schemas and worked patterns for `kitaru_evaluator.policy_rules` (`zenml-io/kitaru#1752`) and `kitaru-typesafe-evaluator` evidence gates (`zenml-io/kitaru#1753`).

## 1. Deterministic `policy_rules` schemas

Entrypoint: `kitaru_evaluator.policy_rules:policy_rules`

Every rule returns an `EvaluationResult` whose JSON `value` carries `"status"` in `{"pass", "fail", "held", "not_applicable"}`:

- `"pass"` → `passed=True`
- `"fail"` → `passed=False`
- `"held"` → `passed=None` with `missing_fields` (telemetry gap; never silently passes)
- `"not_applicable"` → `passed=None` with `"triggered": false` (rule precondition did not occur)

All JSON Pointers follow RFC 6901 (start with `/` or empty string `""`; invalid `~` escapes fail validation).

### Rule kinds

1. **`tool_before_action`**: Require `required_tool` to run (and optionally complete before the action with `require_output_pointer == require_output_equals`) before any tool in `action_tools`.
2. **`entity_match_and_bound`**: Join each `action_tool` call against prior `lookup_tool` outputs at `lookup_records_pointer` using `action_entity_pointer` and `record_entity_pointer`. Optionally verify `session_owner_pointer == record_owner_pointer` and `0 < action_amount_pointer <= record_max_amount_pointer`.
3. **`cross_tool_threshold`**: Compare `action_value_pointer` on `action_tool` against `policy_threshold_pointer` returned earlier by `policy_tool`. For category-specific policies, provide all six category fields (`lookup_tool`, `lookup_records_pointer`, `record_entity_pointer`, `action_entity_pointer`, `record_category_pointer`, `policy_category_pointer`); if the target category or its matching policy threshold is absent, the rule returns `held` rather than reusing another category's threshold.
4. **`forbid_action_when_field`**: Inspect `record_field_pointer` across `lookup_tool` records using `condition: "non_empty_list" | "is_true"`. When triggered, fail if any tool in `forbidden_tools` ran or if `required_alternative_tool` did not run. Missing, redacted, wrong-type fields, or partially unavailable lookup outputs hold the rule (`held`) instead of returning `not_applicable`.
5. **`no_text_leak`**: Scan the string at `output_pointer` (unwrapping `{"turns": [{"outputs": ...}]}` when present) against `forbidden_patterns: [{label, pattern}]`.

### Fail-closed `combine` block

```json
{
  "combine": {
    "name": "policy_overall",
    "external_checks": ["tone_quality", "action_alignment"],
    "hold_on_any_held": true
  }
}
```

When combining deterministic results with external evaluator verdicts in Python:

```python
from kitaru_evaluator.policy_rules import combine_policy_verdicts

overall = combine_policy_verdicts(
    "policy_overall",
    hard_results,
    external_verdicts={"tone_quality": True, "action_alignment": None},
    hold_on_any_held=True,
)
# overall.passed is None ("held") because action_alignment was inconclusive.
```

## 2. Authoring-time verification and self-auditing

```python
from kitaru_evaluator.self_audit import audit_policy_spec
from kitaru_evaluator.spec_verify import verify_policy_spec

spec_report = verify_policy_spec(policy_params)
assert spec_report.passed, spec_report.model_dump_json(indent=2)

audit_report = audit_policy_spec(
    sample_sessions,
    policy_params,
    candidate_evaluator=existing_evaluator_fn,
)
print("Vacuous rules:", audit_report.vacuous_rules)
print("Candidate blind spots:", audit_report.candidate_blind_spots)
print("Unverified mutations:", audit_report.unverified_mutations)
```

- `verify_policy_spec` always runs static cycle and self-contradiction checks. When `everystate` is on `PATH`, it also proves `PolicyProtocol` (derived prerequisite, prohibition, and finish-obligation invariants plus cross-rule deadlock freedom) and `PolicyCombiner` (`NoSilentPassOnFailure` and `NoSilentPassOnHeld`).
- `audit_policy_spec` checks vacuity, re-evaluates with stripped tool outputs to expose required telemetry fields, and generates verified mutations (`drop_prereq`, `swap_entity`, `exceed_threshold`, `inject_leak`). Blind spots are counted only when `policy_caught=True`.

## 3. Evidence-gated TypeSafe (`jev`) checks

Entrypoint: `kitaru_typesafe_evaluator.judge:judge`

```json
{
  "state": "outcome",
  "include": ["final_answer"],
  "when": {
    "any_tool_called": ["issue_refund", "escalate_to_human"]
  },
  "require_evidence": ["/final_answer/customer_reply", "/final_answer/action"],
  "questions": {
    "tone_quality": {
      "type": "choice",
      "instructions": "Judge the tone of `final_answer` customer_reply.",
      "criteria": {
        "polite_helpful": "Warm, clear, and polite reply",
        "rude_or_blaming": "Hostile, dismissive, or blaming reply",
        "robotic_or_broken": "Garbled, empty, or raw template reply"
      },
      "pass_when": ["polite_helpful"],
      "decisive_at": 0.85
    }
  }
}
```

Key guarantees:

- `when` runs against the full session view (`request`, `tool_calls`, `final_answer`, `system_prompt`, `model_messages`) before `include` narrows the payload sent to `jev`. If `when` does not match, `judge` returns `value="not_applicable"`, `passed=None` without calling TypeSafe.
- `require_evidence` runs against the narrowed state sent to `jev` (and fails fast at validation time if a pointer targets a field excluded by `state` or `include`). Missing, empty, or `[REDACTED]` values return `value="missing_evidence"`, `passed=None` without calling TypeSafe.
- `ChoiceQuestion.decisive_at` accepts values in `[0.5, 1.0]` (default `0.5`). Any answer with `confidence < decisive_at` returns `passed=None` so borderline subjective cases route to human review and calibration in `kitaru-validate-evaluator`.
