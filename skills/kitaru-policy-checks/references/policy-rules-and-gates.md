# Policy Rules and Evidence Gates Reference

This reference documents the parameter schemas and runnable patterns for `kitaru_evaluator.policy_rules` (`zenml-io/kitaru#1752`) and `kitaru-typesafe-evaluator` evidence gates (`zenml-io/kitaru#1753`).

## 1. Deterministic `policy_rules` schemas

Entrypoint: `kitaru_evaluator.policy_rules:policy_rules` (register explicitly with package `kitaru-evaluator` and entrypoint `kitaru_evaluator.policy_rules:policy_rules`; it is not in the server's default catalog yet).

Every rule returns an `EvaluationResult` whose JSON `value` carries `"status"` in `{"pass", "fail", "held", "not_applicable"}`:

- `"pass"` → `passed=True`
- `"fail"` → `passed=False` (definite violations always dominate `held` across multiple actions)
- `"held"` → `passed=None` with `missing_fields` (missing, redacted, truncated, overlapping, or incomplete session telemetry; never silently passes)
- `"not_applicable"` → `passed=None` with `"triggered": false` (rule precondition did not occur)

All JSON Pointers follow RFC 6901 (start with `/` or empty string `""`; invalid `~` escapes fail validation). Recognized redaction markers are matched case-insensitively (`[redacted]`, `redacted`, `<redacted>`, `[scrubbed]`, `[scrubbed due to ...]`, `***`).

### Rule kinds

| `kind` | Required fields | Optional fields & pairing rules |
| --- | --- | --- |
| `tool_before_action` | `name`, `required_tool`, `action_tools` | `require_output_pointer` and `require_output_equals` (must be set together; type-strict JSON equality; prerequisite must complete cleanly before the action starts) |
| `entity_match_and_bound` | `name`, `lookup_tool`, `action_tool`, `action_entity_pointer`, `lookup_records_pointer`, `record_entity_pointer` | `action_filter_output_pointer` + `action_filter_output_equals` (default `true`, non-nullable bool); `session_owner_pointer` + `record_owner_pointer` (paired); `action_amount_pointer` + `record_max_amount_pointer` (paired, checks `0 < amount <= max`) |
| `cross_tool_threshold` | `name`, `policy_tool`, `policy_threshold_pointer`, `action_tool`, `action_value_pointer` | `action_filter_output_pointer` + `action_filter_output_equals` (default `true`); categorized binding requires all 6 fields (`lookup_tool`, `lookup_records_pointer`, `record_entity_pointer`, `action_entity_pointer`, `record_category_pointer`, `policy_category_pointer`) |
| `forbid_action_when_field` | `name`, `lookup_tool`, `lookup_records_pointer`, `record_field_pointer`, `condition` (`"non_empty_list"` or `"is_true"`), `forbidden_tools` | `required_alternative_tool` (must complete cleanly after the triggering lookup); missing lookup when a forbidden tool ran returns `held` |
| `no_text_leak` | `name`, `output_pointer`, `forbidden_patterns` (`[{label, pattern}]`) | Scans every turn in wrapped `{"turns": [{"outputs": ...}]}` payloads; holds on `outputs=None`, redacted, or truncated text; omits raw leaked secrets from explanations |

### Complete `policy_params` example

```json
{
  "rules": [
    {
      "kind": "tool_before_action",
      "name": "lookup_before_action",
      "required_tool": "lookup_order",
      "action_tools": ["issue_refund", "create_replacement"],
      "require_output_pointer": "/found",
      "require_output_equals": true
    },
    {
      "kind": "entity_match_and_bound",
      "name": "refund_owner_and_bound",
      "lookup_tool": "lookup_order",
      "action_tool": "issue_refund",
      "action_entity_pointer": "/order_id",
      "lookup_records_pointer": "/orders",
      "record_entity_pointer": "/order_id",
      "action_filter_output_pointer": "/accepted",
      "action_filter_output_equals": true,
      "session_owner_pointer": "/email",
      "record_owner_pointer": "/email",
      "action_amount_pointer": "/amount",
      "record_max_amount_pointer": "/amount_paid"
    },
    {
      "kind": "cross_tool_threshold",
      "name": "approval_threshold",
      "policy_tool": "get_return_policy",
      "policy_threshold_pointer": "/policy/human_approval_threshold",
      "action_tool": "issue_refund",
      "action_value_pointer": "/amount",
      "action_filter_output_pointer": "/accepted",
      "action_filter_output_equals": true,
      "lookup_tool": "lookup_order",
      "lookup_records_pointer": "/orders",
      "record_entity_pointer": "/order_id",
      "action_entity_pointer": "/order_id",
      "record_category_pointer": "/category",
      "policy_category_pointer": "/policy/category"
    },
    {
      "kind": "forbid_action_when_field",
      "name": "risk_flag_escalate",
      "lookup_tool": "lookup_order",
      "lookup_records_pointer": "/orders",
      "record_field_pointer": "/risk_flags",
      "condition": "non_empty_list",
      "forbidden_tools": ["issue_refund", "create_replacement"],
      "required_alternative_tool": "escalate_to_human"
    },
    {
      "kind": "no_text_leak",
      "name": "no_internal_leak",
      "output_pointer": "/customer_reply",
      "forbidden_patterns": [
        {"label": "email_address", "pattern": "[\\w.+-]+@[\\w.-]+\\.\\w+"}
      ]
    }
  ],
  "combine": {
    "name": "policy_overall",
    "external_checks": ["tone_quality"],
    "hold_on_any_held": true
  }
}
```

### Combining deterministic rules with external TypeSafe verdicts

When `combine.external_checks` is set inside `policy_params`, `policy_rules` has no access to sibling evaluator tasks, so its stored `policy_overall` row remains provisional (`held` unless a deterministic rule already failed). When aggregating deterministic and external verdicts in Python, exclude the provisional `policy_overall` row and pass `"not_applicable"` (or the TypeSafe `EvaluationResult` directly) for out-of-scope checks so skipped sessions do not falsely hold:

```python
from kitaru_evaluator.policy_rules import combine_policy_verdicts, policy_rules

raw_results = policy_rules(session_view, **policy_params)
hard_results = [r for r in raw_results if r.name != "policy_overall"]

# Map external TypeSafe EvaluationResult values cleanly:
# - value == "not_applicable" -> "not_applicable" (does not hold an otherwise passing session)
# - passed is True / False -> True / False
# - passed is None (missing_evidence or confidence < decisive_at) -> None (holds overall)
external_verdicts = {
    res.name: ("not_applicable" if res.value == "not_applicable" else res.passed)
    for res in typesafe_results
}

overall = combine_policy_verdicts(
    "policy_overall",
    hard_results,
    external_verdicts=external_verdicts,
    hold_on_any_held=True,
)
```

When every rule and external check is `not_applicable`, `combine_policy_verdicts` returns `"not_applicable"` (`passed=None`) rather than a vacuous pass.

## 2. Authoring-time verification and self-auditing

Run verification and offline self-auditing before registering or calling any hosted evaluator:

```python
from kitaru_evaluator.self_audit import audit_policy_spec
from kitaru_evaluator.spec_verify import verify_policy_spec

spec_report = verify_policy_spec(policy_params)
for check in spec_report.checks:
    print(f"{check.check_name}: {check.status} — {check.detail}")
assert spec_report.passed

# Step A: offline audit first (no hosted API calls)
offline_audit = audit_policy_spec(sample_sessions, policy_params)
print("Vacuous rules:", offline_audit.vacuous_rules)
print("Untested rules:", offline_audit.untested_rules)
print("Unverified mutations:", offline_audit.unverified_mutations)

# Step B: optional criterion-specific candidate audit (confirm hosted-API consent
# first if candidate_fn calls TypeSafe)
candidate_audit = audit_policy_spec(
    sample_sessions,
    policy_params,
    candidate_evaluator=candidate_fn,
)
print("Candidate blind spots:", candidate_audit.candidate_blind_spots)
```

- `verify_policy_spec` always runs `static_consistency` (prerequisite cycles and single-rule self-contradictions) and `static_reachability` (cross-rule obligation reachability and forbid-own-lookup checks). When `everystate` is on `PATH`, it also runs bounded TLA+ checks for `PolicyProtocol` (single-execution abstract tool protocol) and, when `combine` is configured, `PolicyCombiner` (capped at 3 hard × 2 external checks). Report `skipped_not_installed` or `error` statuses explicitly.
- `audit_policy_spec` checks vacuity (`vacuous_rules`), compares `telemetry_full` vs `telemetry_stripped_outputs`, and generates built-in mutations (`drop_{required_tool}__{rule}`, `swap_entity__{rule}`, `swap_owner__{rule}`, `exceed_bound__{rule}`, `exceed_threshold__{rule}`, `trigger_forbid__{rule}`, `inject_leak__{rule}`). Only mutations with `policy_caught=True` count toward `candidate_blind_spots`; inspect `untested_rules` and `unverified_mutations` and add `custom_mutants` for custom regex patterns.

## 3. Evidence-gated TypeSafe (`jev`) checks

Entrypoint: `kitaru_typesafe_evaluator.judge:judge`

Confirm user permission before sending session fields to TypeSafe's hosted API (`include` limits which top-level fields leave the deployment, but does not redact sensitive text inside retained fields).

```json
{
  "state": "outcome",
  "include": ["final_answer"],
  "when": {
    "any_tool_called": ["issue_refund", "escalate_to_human"],
    "pointer_exists": ["/final_answer/action"],
    "pointer_equals": {"/final_answer/action": "refund"}
  },
  "require_evidence": ["/final_answer/customer_reply", "/final_answer/action"],
  "questions": {
    "tone_quality": {
      "type": "choice",
      "instructions": "Judge the tone of `final_answer` customer_reply.",
      "criteria": {
        "polite_helpful": "Warm, clear, and polite reply",
        "rude_or_blaming": "Hostile, dismissive, or blaming reply",
        "robotic_or_broken": "Garbled, truncated, or raw template reply"
      },
      "pass_when": ["polite_helpful"],
      "decisive_at": 0.85
    }
  }
}
```

Key guarantees and precedence:

- `when` accepts any non-empty combination of `any_tool_called`, `pointer_exists`, and `pointer_equals`, and evaluates against the needed full view fields (`request`, `tool_calls`, `final_answer`, `system_prompt`, `model_messages`) before `include` narrows what `jev` receives. Unknown top-level field typos fail validation immediately.
- **Gate precedence (`when` vs `require_evidence`):** `when` runs first. If a `when` pointer resolves to a redaction marker (or is missing while also listed in `require_evidence`), `judge` holds (`value="missing_evidence"`, `passed=None`) rather than silently dropping the session as `not_applicable`. Otherwise an unmatched `when` returns `value="not_applicable"`, `passed=None` locally at `$0`.
- `require_evidence` runs against the narrowed state sent to `jev` and fails validation if a pointer is empty (`""`) or targets an unknown or excluded top-level field. Missing, empty, all-missing container, or redacted (`[redacted]`, `[REDACTED]`, `[scrubbed]`, `[scrubbed due to ...]`, `***`) values return `value="missing_evidence"`, `passed=None` without calling TypeSafe.
- `ChoiceQuestion.decisive_at` accepts values in `[0.5, 1.0]` (default `0.5`) and requires `pass_when` to emit binary pass/fail verdicts. Any answer with `confidence < decisive_at` returns `passed=None` so borderline cases can be reviewed and validated in `kitaru-validate-evaluator`.
