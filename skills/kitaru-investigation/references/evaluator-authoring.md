# Custom evaluator authoring

Use this reference only after inspecting the installed evaluator catalog. Continue when no installed evaluator expresses one accepted observable behavior. If the user directly requests custom authoring despite a relevant installed match, show that match first and continue only after they explicitly choose the custom route. Require equivalent reviewed evidence either way. Keep the first result small and useful. Add stronger validation only when the intended decision needs it.

## Preserve the accepted meaning

Start from the accepted behavior and exact cohort version. Separate the criterion into the parts that matter:

- **Outcome:** the independently observable terminal state that establishes success.
- **Protections:** side effects or states that must not occur.
- **Interaction:** required clarification, approval, communication, or handoff.
- **Trajectory diagnostics:** tool choice, arguments, retries, loops, latency, and cost.

Prefer outcome evidence over a preferred tool sequence. Require an exact order only when order is itself part of an approval, security, transactional, or other explicit contract. Otherwise allow materially equivalent successful paths.

Reject or revise the criterion when the agent could pass without exercising the capability, required information is absent, success is ambiguous, or the evidence measures only a dependency failure. If the underlying issue is an obvious prompt ambiguity, missing capability, ordinary bug, or dependency failure, recommend the direct fix and add an evaluator only when a regression check is useful.

## Choose the simplest mechanism

Use deterministic executable code for objective structure, content, limits, models, tools, or workflow rules. Use an LLM judge only when the accepted criterion genuinely requires interpretation. A small hybrid may use deterministic checks for hard protections and a judge for the interpretive outcome.

Before writing judge code, check whether the optional [TypeSafe evaluator](typesafe-evaluator.md) can express the accepted narrow semantic criterion through configuration. Prefer a suitable installed version; if none exists, verify package availability and authorization before registration. Its typed answers do not supply model reasoning, and its Noul decision policy includes an undecided band. Use custom code when the required computation or decision policy does not fit.

Do not explain this taxonomy unless it helps the user decide. State the selected mechanism, the evidence it reads, and what it can establish.

## Show one rubric checksum

Draft one narrow criterion and show one prefilled card:

| Field | Confirmed value |
|---|---|
| Accepted behavior | Exact accepted text and intended use |
| Outcome | Independently observable success |
| Protections | Must-not-happen states, or none |
| Required interaction | Exact requirement, or none |
| Pass | Exact boundary |
| Fail | Exact boundary |
| Equivalent behavior | Valid alternatives |
| Evidence | Required session, node, or external outcome evidence |
| Missing evidence | Unresolved or infrastructure behavior |
| Mechanism | Deterministic, LLM judge, or small hybrid |
| Examples | Representative reviewed session and node references |
| Cohort | Exact cohort-version ID |
| Evaluator scope | Exact agent ID, or global with the portability reason |

Treat this card as a checksum, not a new form. If it preserves the behavior already accepted in investigation, continue without asking the user to accept the same meaning twice. Ask for a decision only when the draft adds or changes a boundary, permitted equivalence, or missing-evidence rule.

Do not require a large labeled dataset before the first result. A deterministic executable rule with explicit meaning can proceed without reviewed Pass and Fail examples. For an interpretive evaluator, use enough reviewed evidence to make the boundary concrete. Pass, Fail, and boundary examples become important before consequential automation.

## Implement the Kitaru contract

Return Kitaru's installed `EvaluationResult` model or a nonempty list of uniquely named results. A binary evaluator needs a stable name and a boolean score or string value, and may also set `passed` and a trace-grounded explanation.

```python
from kitaru.task.evaluator import EvaluationResult

return EvaluationResult(
    name="accepted_behavior",
    score=passed,
    passed=passed,
    explanation="Short trace-grounded explanation.",
)
```

For a float result, set `min_score`, `max_score`, and `target_score` when they define a meaningful display scale or decision target:

```python
return EvaluationResult(
    name="tool_call_coverage",
    score=3.0,
    min_score=0.0,
    max_score=5.0,
    target_score=5.0,
    explanation="Three of five required calls were observed.",
)
```

Scale fields are valid only when the result's data type is float; do not attach them to boolean, string, or categorical results. Keep one scale definition stable within an evaluator result name when its values will be aggregated.

If a judge emits an internal object such as `{reason, verdict}`, validate it and translate it into `EvaluationResult`. Do not return the judge object directly.

Missing evidence, invalid judge output, timeouts, credential errors, and evaluator crashes remain unresolved or infrastructure outcomes. They are not automatic agent failures.

## Run behavioral checks

For every custom evaluator:

1. Invoke it against representative `SessionView` fixtures and assert exact `EvaluationResult` values.
2. Confirm that missing evidence does not silently become a Fail.
3. Confirm that a valid alternate trajectory can pass when exact order is not contractual.
4. Run `kitaru evaluator test` separately as a load-and-signature check. It uses a placeholder object and is not behavioral validation. It executes local code in a bounded child process, not a security sandbox, so review the code and use a credential-free isolated environment.

For an LLM judge, add cheap probes where relevant: reverse pairwise order, remove irrelevant context, present a valid alternate path, pair the expected token or tool call with an incorrect outcome, and verify that missing evidence stays unresolved. These are implementation checks, not a separate product stage.

## Declare the result spec

Kitaru releases whose `kitaru evaluator register --help` lists `--spec` require every evaluator version to declare the results it returns, and the server rejects a run whose results break that declaration. On those releases, add a top-level `SPEC` literal next to `evaluate` that matches the code exactly:

```python
SPEC = {
    "results": [
        {
            "name": "policy_grounded_refund",
            "types": ["bool"],
            "verdict": "always",
            "method": "code",
            "required": True,
            "description": "Every accepted refund follows a matched policy rule.",
        }
    ]
}
```

- Declare one entry per result `name` the code can return, or a `name_pattern` such as `{question}` when names come from params. Leave out nothing a branch can return, including missing-evidence results.
- `types` lists every data type a branch can produce: `bool`, `float`, `str`, or `categorical` (a label with a score). List `labels` for a `str` or `categorical` result with a fixed label set, and fixed `min_score`/`max_score` only for `float` results whose bounds never depend on the session.
- `verdict` is `always` when every branch sets `passed`, `never` when none does, and `sometimes` otherwise. A missing-evidence branch that leaves `passed` unset makes it `sometimes`.
- `method` is `code` for executable checks and `model` for a judge call; add `provider` and `model` when they are fixed. Kitaru derives the evaluator's method (`deterministic`, `model_judge`, or `hybrid`) from these.
- Set `required: true` only for results every run returns, and give every result a one-sentence `description` of its meaning.

Check the declaration against the same fixtures used above: every returned result must fit it. Registration reads the literal without running the script; pass `--spec FILE` (JSON or YAML) for a package evaluator or to keep the spec in its own file. When a later version adds, removes, or changes a result, update `SPEC` in the same edit. Treat an evaluation task that fails with "do not match the spec" as an implementation or declaration bug to fix locally before registering a corrected version.

## Prepare registration, obtain approval, and report facts

After the checks pass:

1. Resolve the cohort's exact agent ID and choose the evaluator parent scope before creation. Default a custom evaluator derived from one agent's reviewed evidence to that agent. Use a global evaluator only when its criterion, implementation, and intended reuse are deliberately portable across agents.
2. Re-read any evaluator with the intended name before registration. Reuse it when its scope matches the cohort's agent. Reuse a null-scoped parent only when a trusted creation record establishes deliberate global scope or after revalidating its criterion, implementation, and intended reuse for this agent; agent deletion also produces a null `agent_id`, so the field alone is insufficient. Evaluator names remain workspace-unique and scope cannot be updated, so choose a new unambiguous name when an existing parent has the wrong or unverified scope.
3. Tell the user whether registration will create a new parent or add a version to an existing parent, name the exact parent and chosen scope, explain the remote write, and obtain approval once for that complete registration.
4. Register one immutable evaluator version through the path resolved above. For a new scoped parent and local script, use `kitaru evaluator register NAME --agent-id AGENT_ID --script PATH --entrypoint NAME`. For an existing compatible parent, use `kitaru evaluator version register EVALUATOR --script PATH --entrypoint NAME` without an agent-scope option. On releases that take `--spec`, the script's `SPEC` literal supplies the spec; MCP `create_version` takes it as `spec`. When the new version comes from calibrating version N, add `--calibrated-from N` (MCP `calibrated_from: N`) on releases that list it. Use MCP only when the implementation already exists as a server blob or exact package pin and, for a new scoped parent, the installed create schema exposes `agent_id`; otherwise use the CLI or stop with the exact transport limitation.
   When the existing parent's server supports draft versions (`kitaru evaluator version draft`, or MCP `create_draft`) and the new version revises one that was calibrated against human labels, create one draft from that version instead of registering, and follow the `kitaru-validate-evaluator` skill's server-calibration reference. A draft does not become current until the person accepts it.
5. Re-read the evaluator and registered version, and verify the returned `agent_id` before evaluating sessions.
6. Return exact evaluator, evaluator-version, cohort-version, and agent-scope IDs plus exact parameters. Evaluator-produced rows store the parameters they ran with, and later `if_missing` baseline selection reuses a row only when its session, evaluator version, and parameters all match. For a null-scoped parent, also record the evidence that established deliberate global portability.
7. Report the evidence as facts:

```text
Implementation checks: passed
Kitaru load/signature check: passed
Evaluator scope: exact agent ID, or global
Reviewed fixtures: 3, including Pass and Fail
Human agreement: not measured
Held-out evaluation: not run
Judge model and settings: exact identity, or not applicable
Freshness limitations: none observed, or exact change
Supports: exploratory or known-case regression use
Does not support: automated release gating
```

Do not invent product states such as `behavior-tested`, `test-validated`, or `revalidation-due`. Validation evidence and freshness are separate factual dimensions, and Kitaru does not persist those labels.

## Add rigor only for consequential use

When a subjective evaluator will support consequential automation or a user-defined release gate:

- collect independent labels only when authority is genuinely shared;
- keep related trace families together across examples, development labels, and held-out labels;
- freeze the prompt, parser, observation window, and judge model before the held-out run;
- report pass recall, failure recall, raw counts, false passes, false fails, disagreements, and infrastructure errors;
- state whether label isolation was actually enforced.

Do not use Cohen's kappa as a readiness threshold. Do not require multiple annotators when one trusted domain expert defines correctness. Do not apply population corrections or confidence intervals to a deliberately curated regression cohort. If label isolation is unavailable, state that limitation instead of awarding a validation label.

Finish at the exact evaluator-version checkpoint. Do not deploy the evaluator or change the agent automatically. If the user wants to test one candidate, hand the exact cohort, evaluator version, parameters, evidence facts, and limitations to `kitaru-replay-experiment`.

## Optional guided validation

Offer `kitaru-validate-evaluator` when the user wants to measure agreement with human judgments before relying on this evaluator. If available, carry the exact criterion, evidence policy, evaluator version, result name, full params, reviewed session and investigation IDs, and any cases already used for tuning into that skill. It guides criterion-specific investigation verdicts, visual disagreement review, and an untouched final comparison. TypeSafe is optional; the same workflow supports other binary judges. Do not assume an existing overall-quality verdict labels this criterion. If the skill is unavailable, preserve the validation guidance here and offer its installation without making it a setup prerequisite.
