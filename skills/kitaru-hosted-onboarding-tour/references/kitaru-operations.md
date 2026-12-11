# Hosted tour operations

Use the installed Kitaru CLI schema and any native Kitaru MCP tool schemas as the authority. This reference records the command forms already verified for the bundled template. Do not rediscover them with help commands, source reads, speculative probe writes, or ad hoc Python scripts.

The hosted runtime contract is fixed: use `kitaru`, `/app/.venv/bin/python`, and `jq`. Never run `uv` or install packages. The project lock belongs to the public example and may not match the hosted server; the shared `/app/.venv` is the tour runtime.

## Keep the first read bounded

`prepareOnboardingRunner` already establishes the runner, selected cloud workspace, template directory, and worker. Do not repeat those checks unless its result reports a blocker.

Use the status returned by `prepareOnboardingRunner`; rerun it only when that result is missing, failed, or stale. The runner installs Kitaru at the workspace's version when the sandbox is created, but an existing sandbox is not upgraded with its workspace. Retain both `compatibility.client_version` and `compatibility.server_version` from `kitaru status`: the client version decides which commands and flags exist, and the server version decides server contracts such as deduplication scope. If the runner result does not establish the server’s deduplication contract, report that missing capability before proposing an import. Do not run separate version, adapter-import, provider-import, credential, or worker probes. Then make one targeted Kitaru state read:

1. Resolve the `returns-resolver` parent and exact version whose entrypoint and source identity match the bundled template.
2. Read only relevant active or completed imports and the sessions they produced, including expected provider/external-ID occupancy in the applicable server scope below. A version, task, or tag filter alone cannot establish that an import is missing.
3. Confirm that usable sessions belong to the resolved version and retain full trace payloads.

Do not list all workspace resources as a substitute for this targeted read. Do not run discovery loops that try several speculative commands. If a verified form fails because the installed version rejects it, inspect that command's installed help once. If the correction is not clear from that one help result, stop and report the exact command and error rather than creating probe objects.

## Choose the transport

Prefer a native Kitaru MCP tool when the hosted agent exposes a suitable bounded operation. Otherwise use the CLI through `runOnboardingCommand`. Do not use direct REST calls or raw database access.

For CLI calls, request structured JSON and non-interactive behavior only when the installed command exposes those flags. Keep each command bounded and return only the fields needed for the next decision.

| Need | CLI family | Native MCP family |
|---|---|---|
| Selected server and worker | `kitaru status` | bounded registry/activity read |
| Agent and version | `kitaru agent get`; `kitaru agent version get` | `kitaru_registry_read` |
| Sessions and nodes | `kitaru session list`; `kitaru session get`; `kitaru session read` (0.27.7 and newer); `kitaru session nodes SESSION_ID --include-payloads` | `kitaru_session_read` (0.27.7 and newer, up to ten sessions); `kitaru_activity_read` |
| Annotations and investigation | `kitaru annotation`; `kitaru investigation` | `kitaru_review_read`; `kitaru_review_manage` |
| Cohort and evaluator | `kitaru cohort`; `kitaru evaluator`; `kitaru session evaluate` | cohort, registry, and workflow tools |
| Experiment | `kitaru experiment`; `kitaru experiment run` | experiment and workflow tools |
| Bug report draft | `kitaru feedback` (offline; sends nothing) | `kitaru_feedback_draft` (read-only; sends nothing) |

Use exact IDs once resolved. Pass a fresh `--idempotency-key` (MCP `idempotency_key`) to each logical create that accepts one, and reuse that same key only to retry that write after a lost response. `kitaru agent register` and `kitaru evaluator register` take no key: never retry them until a read proves the write did not land. A resumed chat cannot know earlier keys, so read state before any retry there too.

Offer a prefilled issue draft with `kitaru feedback` or `kitaru_feedback_draft` only when a verified command disagrees with the installed schema or Kitaru hits an unexpected failure; pass `--target skills` (`target: "skills"`) when exposed for stale skill guidance, show the exact draft first without unapproved trace content, and never treat it as sending anything automatically.

## Use the bundled-template forms

Run these from `/opt/kitaru/examples/python/pydantic_ai_ticket_resolver`. The runner supplies the active Kitaru connection. Use `kitaru`. Replace the identity placeholders with the resolved route; keep the template runtime arguments unchanged:

- `PARENT_NAME` is `returns-resolver` only when absent or source-matched. After a collision, use the user-approved distinct demo name throughout registration and all later operations.
- `AGENT_ID` is that parent's returned UUID. Use it for parent-scoped reads, investigations, and navigation.
- `AGENT_VERSION_REF` is the source-matched version's exact `PARENT_NAME@INTEGER` reference. Retain its returned UUID too; do not assume version 1 or use a version UUID where the CLI requires this reference.

```text
kitaru status
kitaru agent get PARENT_NAME
kitaru session list --agent AGENT_ID --tag returns-baseline --origin imported --size 20 -o json
```

Keep this population listing payload-free. After the user returns from the required sessions-page handoff, select the three candidate session IDs from the retained bounded JSON listing, then read only those sessions. When the client version is 0.27.7 or newer, read all three in one compact transcript call; it returns each step's node ID and zero-based position, and `--node N --full` shows one cut node whole:

```text
kitaru session read SESSION_ID SESSION_ID SESSION_ID -o json
```

Request full node payloads only when a highlight or annotation selector needs an exact payload field, or when the client version predates `session read`:

```text
kitaru session nodes SESSION_ID --include-payloads -o json
```

For an absent template agent, the one approved setup write is the documented registration followed by this import:

```text
kitaru agent register PARENT_NAME --command "/app/.venv/bin/python -m returns_agent.agent" --description "Resolve one synthetic returns or delivery request, execute one mock action, and draft the customer reply." --display-version baseline-v1 --working-dir . --timeout-seconds 180 --tool lookup_order --tool get_return_policy --tool check_shipping --tool issue_refund --tool create_replacement --tool escalate_to_human -o json

kitaru session import traces/langfuse-traces.jsonl --importer kitaru/langfuse@latest --agent AGENT_VERSION_REF --tag returns-baseline --params '{"source_instance":"kitaru-quickstart-example"}' --media-type application/x-ndjson --wait
```

Read the registration receipt before constructing the import command. After the import receipt reports ten created sessions and no failures, do exactly one filtered session listing. The `--agent` filter is parent-scoped: keep only sessions belonging to the retained agent-version UUID and matching import provenance. Do not inspect any nodes or fixtures in this turn. Navigate to the sessions page and end the turn. Apply the same boundary when the first durable-state read establishes a reusable population. Only after the user returns may you select candidates from the retained session metadata and read the three chosen sessions as above; do not repeat the population listing.

For ordinary agent observations, `--value` and `--selector` are JSON values. JSON-encode the text and selector rather than hand-escaping an inline shell command:

```text
kitaru annotation create --session SESSION_ID --selector '{"node_id":"NODE_ID"}' --value '"Agent observation: Concise, trace-grounded evidence."'
```

Create one real investigation with a machine-safe name. Each question belongs to its exact session UUID and each highlight is JSON:

```text
kitaru investigation create returns-baseline-review --agent AGENT_ID --session SESSION_ID --session-question 'SESSION_ID:acceptability=Direct question grounded in this session.' --session-highlights 'SESSION_ID:acceptability=[{"selector":{"node_id":"NODE_ID"},"description":"What this evidence shows."}]' -o json
```

Repeat the three session options for each of the other selected sessions in the same create command. For this CLI path, keep each teaching question within 220 characters and use one highlight per question with a description within 60 characters. Use the compact questions in the tour-method reference after confirming their facts. Put additional explanation in the separately approved ordinary annotations, not in the command. Omit the optional investigation description.

Keep the complete command within `runOnboardingCommand`'s 2,000-character bound, including actual IDs, JSON, spaces, and shell quoting. Shorten wording if necessary without dropping the rule, material evidence, expected verdict, or invitation to disagree. Do not split the investigation into three objects, write temporary payload scripts, or retry an oversized command unchanged. Retain the returned investigation ID and use its product-owned review link when present.

Before a cohort or evaluator write, read the exact investigation and verify complete verdict coverage. The user’s verdicts establish the behavior; optional written answers do not substitute for verdicts.

For a custom evaluator, use the installed result contract. Every return must contain a stable `name` and either `score` or `value`; `details` is not a valid field. Float results may also carry `min_score`, `max_score`, and `target_score` when the tour needs to display a meaningful scale, but those fields are invalid on boolean, string, or categorical results. Write the complete source once with `writeOnboardingEvaluator`. Never inline evaluator source in `runOnboardingCommand`, use a shell heredoc, or append it in chunks. This avoids the command tool's deliberate 2,000-character input bound.

```python
from kitaru.task.evaluator import EvaluationResult

return EvaluationResult(
    name="accepted_behavior",
    score=passed,
    passed=passed,
    explanation="Short explanation grounded in recorded trace evidence.",
)
```

When `kitaru evaluator register --help` lists `--spec`, the evaluator file must also declare a top-level `SPEC` literal listing every result the code returns, as in the investigation skill's evaluator-authoring reference: for the example above, one result named `accepted_behavior` with `"types": ["bool"]`, `"verdict": "always"` (or `"sometimes"` if a missing-evidence branch leaves `passed` unset), `"method": "code"`, and a one-sentence `"description"`. Registration reads it from the file; results outside it fail the evaluation task.

Test the final local evaluator once with `kitaru evaluator test .kitaru-onboarding/evaluators/evaluator.py --entrypoint evaluate` before creating its first remote version. Test its actual reviewed pass, fail, missing, and malformed-evidence behavior locally, not only the load-and-signature command. Only after all four pass, create one cohort from the confirmed reviewed session IDs and register exactly one evaluator version. Do not create a provisional version. If the registered first version later proves wrong, fix the local script, rerun all four local tests, and register exactly one corrected version with `kitaru evaluator version register EVALUATOR_ID --script .kitaru-onboarding/evaluators/evaluator.py --entrypoint evaluate --idempotency-key KEY -o json`; use that version from then on. That command needs client and server 0.24.0 or newer; on 0.23.x it always fails after uploading the source, so report the blocked repair instead. Run that exact version once over the same resolved agent's imported `returns-baseline` population, account for completed, failed, and missing results, then navigate to the evaluator page and wait for the user to inspect the results.

## Identify matching durable state

A matching template route requires more than the parent name:

- the exact agent version points to the bundled template entrypoint and source identity;
- import provenance points to the checked-in trace file or the known import job;
- sessions belong to that exact version and have complete trace payloads.

A same-name parent without this proof is a collision, not a match.

Sample data loaded from the Kitaru UI (Kitaru 0.23.0 and newer) is one such collision. It creates a `returns-resolver` parent with no agent version, ten imported Langfuse sessions tagged `returns-baseline` whose external IDs start with `kitaru-template:` and whose metadata carries `kitaru_sample_data: true`, and the `returns-discovery` investigation, `returns-regression` cohort, `returns-behavior` evaluator, and `returns-candidate` experiment. The template import uses `kitaru-quickstart-example:` external IDs instead. Never treat sample sessions as the template population or resume the sample investigation, cohort, evaluator, or experiment as tour state.

Before concluding that no usable sessions exist or proposing the initial import, check the checked-in evidence’s expected provider/external-ID identities in the selected server’s deduplication scope. A hosted server at 0.23.0 uses the global `(imported_from, external_id)` pair, so this check must include other agents. Use the selected server version, not the installed client version: servers 0.24.0 and newer scope the key to the logical agent across all its versions. See the [version contract](../../kitaru-importer-builder/references/importer-contract.md#identity-and-deduplication); verify unknown or other legacy runtime contracts before relying on a scope. Use supported bounded reads and inspect identity metadata rather than assuming the `returns-baseline` listing proves absence. If those reads cannot establish occupancy, preserve the known IDs and report the blocked recovery decision.

An occupied key does not prove a reusable population. Retain the session’s actual agent and version, import provenance, and payload completeness. Another version’s evidence still fails the exact-version match above. For occupied keys with mismatched or incomplete evidence, preserve the IDs and ask for an explicit supported recovery or collision choice before any write. A retry or a new agent version will not repair the evidence; on 0.23.0, even an isolated demo parent still collides with the same global source identities. Keep provider and external IDs stable rather than changing them to bypass the collision.

For downstream recovery, follow relationships outward from the exact session set. A unique investigation with the same ordered sessions and prepared questions can be offered for resumption. A unique cohort version containing the human-reviewed members and evaluator version scoped to the same agent can be resumed. When uniqueness or ownership is unclear, ask rather than choosing by recency or name.

## Keep observations separate from verdicts

Create prepared observations as ordinary annotations. Start each value with `Agent observation:` and anchor it to the smallest useful node or payload field. Before creation, list that session's annotations and reuse an exact selector-plus-value match.

Do not create an investigation answer for the reviewer. The user supplies the whole-session verdict in the frontend; a written answer remains optional.

## Open product pages

Use product-owned links only when Kitaru returns them. Otherwise pass a semantic target, its exact resource IDs, and a concise handoff `message` to `navigateKitaruUi`:

- `agent_sessions` with `agentId`;
- `investigation_review` with `agentId` and `investigationId`;
- `cohort_sessions` with `agentId` and `cohortId`;
- `evaluator` with `evaluatorId`;
- `experiment` with `experimentId` and `runNumber`.

Do not pass a dashboard host, workspace ID, URL, or path. The tool constructs the route for the selected workspace.

Use product navigation only at these checkpoints: imported or reused sessions, investigation review, evaluator with baseline results, and completed experiment run. One navigation call is one handoff, followed by a wait for the user to return. The sessions-page navigation must end its turn: navigation is applied after the assistant turn finishes, and selecting evidence, reading payloads, preparing review material, or navigating again before the user returns would skip the recorded-population lesson.

## Replay boundary

Hand the exact accepted behavior, cohort version, evaluator version, parent and candidate agent-version IDs, prompt override, and explicit tool policy to `kitaru-replay-experiment`.

The hosted template uses deterministic local tools against a fresh in-memory store. Let the replay skill verify adapter support and the appropriate policy. It owns the concise run preview, approval, creation, execution, and result interpretation.

Pass these resolved reference forms to the replay skill so it does not rediscover them:

- CLI: `experiment create --agent` takes the parent `AGENT_ID` or name; `experiment create --evaluator` takes `EVALUATOR@VERSION`, never a UUID; `experiment run start EXPERIMENT_ID` takes `--agent PARENT@INTEGER`, for example `returns-resolver@1`, and `--cohort-version COHORT_VERSION_ID`, the only UUID version input;
- MCP: `kitaru_experiments_manage` create takes `agent_id` and evaluator selections of `evaluator_id` plus integer `version`; `kitaru_workflow_start` `experiment_run` takes `experiment_id`, `cohort_version_id`, and the candidate's `agent_version_id` UUID;
- retain the run ID returned by run start and poll with `kitaru experiment run get RUN_ID` (or `watch RUN_ID`), never the experiment ID;
- poll the run no more often than once after 45 seconds and once after another 60 seconds;
- after the run settles, read `kitaru experiment run get RUN_ID --aggregate -o json` (0.27.3 and newer) once for the pinned baseline and result evaluation aggregates; MCP does not return them.

Before asking for paid replay approval, prove the run specification uses `/app/.venv/bin/python -m returns_agent.agent`. The runner readiness result already proves that interpreter imports the adapter. If an older resumed version uses plain `python` or `uv run`, create a corrected immutable agent version as part of the approved replay setup and use its `PARENT@INTEGER` reference. Never start a replay after a runtime probe has failed.
