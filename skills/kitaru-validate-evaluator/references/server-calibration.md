# Server calibration

Newer Kitaru servers store expected results on the evaluator itself, score evaluator versions against them, and track draft versions through a lifecycle. Check the installed command schema for `evaluator expectation`, `evaluator calibration`, and `evaluator version draft`, or the MCP operations named below, before using this route. When calibration is absent, use the investigation route in [kitaru-contracts.md](kitaru-contracts.md). When drafts or calibration runs are absent, fall back to the older behavior noted in each section and say which one the server supports.

## Operations

| Operation | CLI route to inspect | MCP route to discover |
|---|---|---|
| Read expected results in one set | `evaluator expectation list EVALUATOR --split SET` | `kitaru_registry_read`: `list_expectations` (`train` or `validation` only) |
| Propose an expected result | `evaluator expectation create` (defaults to `proposed`) | `kitaru_evaluators_manage`: `create_expectation` |
| Confirm proposed results | `evaluator expectation confirm` | not exposed; a person confirms in the UI or CLI |
| Start a draft from a version | `evaluator version draft EVALUATOR@VERSION` | `kitaru_evaluators_manage`: `create_draft` |
| Edit a draft in place | `evaluator version edit EVALUATOR@VERSION` | `kitaru_evaluators_manage`: `update_draft` |
| Mark a draft ready to run | `evaluator version ready EVALUATOR@VERSION` (or `draft --ready`) | `kitaru_evaluators_manage`: `mark_ready` |
| Accept, reject, or discard a version | `evaluator version accept\|reject\|discard EVALUATOR@VERSION` | `kitaru_evaluators_manage`: `accept_version`, `reject_version`, `discard_version` |
| Score a version on one set | `evaluator calibration run` | `kitaru_workflow_start`: `calibration` |
| Read agreement for one set | `evaluator calibration get` | `kitaru_registry_read`: `get_calibration` |
| List calibration runs | `evaluator calibration runs list` | `kitaru_registry_read`: `list_calibration_runs` |
| Read one run and its label changes | `evaluator calibration runs get`, `evaluator calibration runs changes` | `kitaru_registry_read`: `get_calibration_run` |
| Try a local file without registering | `evaluator calibration local` | not exposed |

## Expected results and sets

Each expected result belongs to one set, `train`, `validation`, or `test`, which maps onto the method's examples/development, development, and test splits. The server assigns the set: a session's existing set, or a random one for a new session. An MCP proposal cannot choose it. Keep tuning on `train` and `validation`; read `test` once for the frozen version.

Choose the set before a session's first label and keep related-case groups from the method in one set. On releases where `evaluator expectation update --help` does not list `--split`, the first expected result for a session fixes its set, and later results for that session join it. Naming a different set for that session is rejected with HTTP 422, and a session's set cannot be changed after its first label. Do not delete and recreate expected results to move a session; report the misplaced session to the user instead. On older releases, which assign a set per expected result, pass the same `--split` for every result of a session and do not change it later.

Only a `confirmed` expected result is a human label. An agent may propose results for a person to review, but must never confirm its own proposals or set `--status confirmed` for them. Skip numeric measurements that a person would not judge, such as latency or token counts; they have nothing to calibrate.

Test-set proposals are hidden from people (`proposal_hidden`): their verdict, label, score, and note are withheld so the person labels the session independently, and bulk confirm rejects the whole request if it includes one. Do not tell the person what you proposed for a test session, and do not ask them to confirm it as is; they replace it by labeling. You never see test labels either: MCP does not list test expected results, and test calibration reads return summaries with `rows_withheld: true` and no per-session rows or label changes. Request `test` only for the final summary. Do not work around this through the CLI, exports, or the UI.

## Version lifecycle

An evaluator has a `current_version`, which runs that name no version (and `EVALUATOR@latest`) use. Registered versions start `accepted`. A draft moves through these states:

- `writing`: being filled in; editable, cannot run.
- `draft`: ready to run; still editable.
- `tested`: a calibration run locked its code; no further edits.
- `accepted` or `rejected`: a person's decision on a tested version.
- `discarded`: a `writing` or `draft` version thrown away before it ever ran; it never runs and can never be accepted.

To change an evaluator after a calibration:

1. Create one draft from the version you are improving (`create_draft`, or `version draft`). It starts in `writing` with that version's source and spec, unless you supply new ones.
2. Fill in code, spec, and description with `update_draft` (or `version edit`). Keep `SPEC` in step with any result you add, remove, or change.
3. Mark it ready (`mark_ready`, or `version ready`), then calibrate it on development sets. Calibrating locks it as `tested`.

When the person asks for changes while the draft is `writing` or `draft`, edit the same draft in place. Never register a new version (`version register`, `create_version`) or start a second draft to iterate. Once a version is `tested`, it is frozen evidence: a further change needs a new draft from the version the person wants to build on, and the person decides what happens to the tested one.

Accept, reject, and discard are the person's decisions. Do not call them unless the person explicitly tells you to for that exact version. Present the calibration evidence and ask. `accept_version` needs `rollback` (`--rollback`) when the version was not drafted from the current version, for example because a newer registration replaced its base; pass it only after the person confirms that replacing the newer current version is intended.

On servers without drafts, `version register --calibrated-from N` (MCP `create_version` with `calibrated_from: N`, where its schema exposes it) records lineage for a revised version, and registering makes it current immediately; say so before registering. `version get` and `list` with `--output json` return it as `calibrated_from`; the UI shows "Made by calibrating vN". Without the flag, register normally and record N in the run note.

## Calibration runs

Each calibrate call records a run for one version and one set; calibration runs (CLI `evaluator calibration run`, MCP `calibration`) take no params. The run copies the confirmed labels it scored, so its results stay readable against those labels even after someone edits one. Read results from the run rather than from a later recomputation when reporting what a specific calibration measured. `runs changes` (or the `label_changes` in `get_calibration_run`) lists which labels changed since the previous run; inspect them before comparing two runs, because a label change can explain a shift in agreement.

A run scores only the expected sessions in that set the version has not scored yet, so a rerun after new labels is incremental. A repeat call that would score nothing new against the same labels returns the existing run instead of recording another; treat that as a reuse, not new evidence. Record run IDs in the run note alongside the version and set.

When the `calibration run --output json` receipt includes `in_flight_jobs`, `--wait` also waits for earlier jobs still scoring that set, within the same `--timeout`, and warns when confirmed expected results stay unscored with nothing scoring them. Recover or rerun with `--wait` rather than starting a replacement.

On servers without calibration runs, `calibration get` reflects current labels only; snapshot them as described in [kitaru-contracts.md](kitaru-contracts.md).

## Reading agreement and comparisons

Read agreement from `get_calibration`, `calibration get`, or the run rather than recomputing it. The server's counts replace the local helper for this route; keep the run note, criterion, and split rationale.

Each summary carries `agreement` with a 95% Wilson range, `agreement_low` to `agreement_high`. Report the range with the point value, for example "80% agreement (range 56% to 93%, 16 labels)", so a small set reads as uncertain.

Compare versions with `--compare-to` (MCP `compare_to`; omitted, the server picks the newest earlier version that scored the set). The comparison's `difference` is one of:

- `better` or `worse`: the ranges separate; report the direction.
- `no_difference`: the versions agree on the same labels.
- `inconclusive`: the ranges overlap. Report it as inconclusive, with `labels_needed`: "the draft looks better but the evidence cannot separate them yet; label about N more sessions to tell."
- `needs_too_many_labels`: separating them would take more than 200 more labels. Say the versions are practically indistinguishable on this criterion.

Never describe an `inconclusive` or `needs_too_many_labels` result as an improvement, and do not compute your own significance test. Per-expectation changes (`fixed`, `regressed`, `still_wrong`, `still_right`, `newly_scored`) on development sets help explain a result, not replace the `difference`.

## Root causes (placeholder)

> Not yet shipped. Kitaru is building grouping of development-set disagreements by root cause. Check the installed schema; do not invent operation names.

Intended workflow: read the disagreements of a calibration run grouped by root cause, explain each root cause to the person in one sentence with an example session, and make one small change per root cause on the same draft. Recalibrate after each change, and leave the decision to the person.

## Auto-calibrate (placeholder)

> Not yet shipped. Kitaru is building a server-judged calibration loop. Check the installed schema; do not invent operation names.

Intended workflow: the person starts an automatic loop on an evaluator; the server runs its start checks, proposes changes on drafts, scores them on development sets, and asks whether to continue. The person can pause and resume it. The loop keeps the best version and tests it once on the test set at the end. Report what the loop did and its comparisons; accepting the result stays the person's decision.
