# Server calibration

Newer Kitaru servers store expected results on the evaluator itself, score evaluator versions against them, and track draft versions through a lifecycle. Check the installed command schema for `evaluator expectation`, `evaluator calibration`, `evaluator version draft`, `evaluator root-cause`, and `evaluator auto-calibrate`, or the MCP operations named below, before using this route. When calibration is absent, use the investigation route in [kitaru-contracts.md](kitaru-contracts.md). When drafts or calibration runs are absent, fall back to the older behavior noted in each section and say which one the server supports.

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
| List an evaluator's root causes | `evaluator root-cause list EVALUATOR` | `kitaru_registry_read`: `list_root_causes` |
| Assign a run's disagreements to root causes | `evaluator root-cause assign EVALUATOR RUN_ID --title TITLE\|--root-cause ID --expectation ID ... --source agent` (one root cause per call) | `kitaru_evaluators_manage`: `assign_root_causes` (several groups per call; `unassign_expectation_ids`, `replace`) |
| Rename or describe a root cause | `evaluator root-cause create\|update\|delete`; pass `--source agent` to `create` | `kitaru_evaluators_manage`: `update_root_cause` |
| Write a draft's change line per root cause | `evaluator root-cause set-change EVALUATOR VERSION --title TITLE\|--root-cause ID --change TEXT` (`--clear` removes it) | `kitaru_evaluators_manage`: `set_version_changes` |
| Read a version's change lines | `evaluator root-cause changes EVALUATOR VERSION` | `kitaru_registry_read`: `get_version_changes` |
| Check start conditions and cost of auto-calibrate | `evaluator auto-calibrate preflight EVALUATOR [--version N] [--max-rounds N]` | `kitaru_registry_read`: `preflight_auto_calibration` |
| Start, step, pause, resume, or finish auto-calibrate | `evaluator auto-calibrate start\|next\|pause\|resume\|finish` | `kitaru_evaluators_manage`: `start_auto_calibration`, `next_auto_calibration`, `pause_auto_calibration`, `resume_auto_calibration`, `finish_auto_calibration` |
| Read an auto-calibrate run | `evaluator auto-calibrate get EVALUATOR AUTO_RUN_ID`, `evaluator auto-calibrate list EVALUATOR` | `kitaru_registry_read`: `get_auto_calibration` (omit `auto_run_id` for the newest) |

## Expected results and sets

Each expected result belongs to one set, `train`, `validation`, or `test`, which maps onto the method's examples/development, development, and test splits. Each set has one job: read `train` disagreements to write a draft, compare versions on `validation` by its counts as many times as needed without reading its rows, and leave `test` for the person's final decision.

For a first batch, propose up to 100 sessions: 60 `train`, 30 `validation`, 10 `test`. With fewer sessions, still set 10 aside for `test`, then divide the rest two to one. Propose the test ones first, because the person labels those by hand, and let them show the different answers as evenly as possible: both verdicts, every label (the most common first when there are many), and low, middle, and high numbers. Name the set with `split` (`--split`). When it is omitted, the server uses the session's existing set, or picks one by the same shares. Where the MCP `create_expectation` schema has no `split`, use the CLI to name it.

Choose the set before a session's first label and keep related-case groups from the method in one set. On releases where `evaluator expectation update --help` does not list `--split`, the first expected result for a session fixes its set, and later results for that session join it. Naming a different set for that session is rejected with HTTP 422, and a session's set cannot be changed after its first label. Do not delete and recreate expected results to move a session; report the misplaced session to the user instead. On older releases, which assign a set per expected result, pass the same `--split` for every result of a session and do not change it later.

Only a `confirmed` expected result is a human label. An agent may propose results for a person to review, but must never confirm its own proposals or set `--status confirmed` for them. Skip numeric measurements that a person would not judge, such as latency or token counts; they have nothing to calibrate.

Test-set proposals are hidden from people (`proposal_hidden`): their verdict, label, score, and note are withheld so the person labels the session independently, and bulk confirm rejects the whole request if it includes one. Do not tell the person what you proposed for a test session, and do not ask them to confirm it as is; they replace it by labeling. You never see anything from the test set either: no labels, rows, agreement, or label changes. MCP does not list test expected results and refuses test calibration reads and test runs, and the CLI refuses `--split test` on reads because test results are only shown in the Kitaru UI. The person reads the final test result there. Do not work around this through exports, the REST API, or the UI.

Before proposing a batch of expected results, start a labeling round with the number of sessions you plan to label (`start_labeling_round` with `target`, or `evaluator labeling-round start EVALUATOR --target N`). Before each proposal, read the round (`get_labeling_round`, or `labeling-round get`); when `should_stop` is true the person pressed Stop, so stop proposing and report what you did. When you finish the batch, end the round (`complete_labeling_round`, or `labeling-round done`). Never stop a round yourself; that is the person's call. Calibration needs at least 20 finished sessions from the evaluator's agent, because each result needs 20 confirmed labels. With fewer, the server refuses the round: propose nothing and tell the user how many more sessions they need. On servers without labeling rounds, skip this.

## Version lifecycle

An evaluator has a `current_version`, which runs that name no version (and `EVALUATOR@latest`) use. Registered versions start `accepted`. A draft moves through these states:

- `writing`: being filled in; editable, cannot run.
- `draft`: ready to run; still editable.
- `tested`: a calibration run locked its code; no further edits.
- `accepted` or `rejected`: a person's decision on a tested version.
- `discarded`: a `writing` or `draft` version thrown away before it ever ran; it never runs and can never be accepted.

To change an evaluator after a calibration:

1. Create one draft from the version you are improving (`create_draft`, or `version draft`). It starts in `writing` with that version's source and spec, unless you supply new ones.
2. Fill in code, spec, and description with `update_draft` (or `version edit`). Always write the description: it is the version note people read in the version history, so say in one or two sentences what this version changes and why. Keep `SPEC` in step with any result you add, remove, or change.
3. Mark it ready (`mark_ready`, or `version ready`), then calibrate it on development sets. Calibrating locks it as `tested`.

When the person asks for changes while the draft is `writing` or `draft`, edit the same draft in place. A request made in the UI sends the draft back to `writing` and stores the text as the version's `change_request`; read it, make the changes, and mark the draft ready again, which clears it. Never register a new version (`version register`, `create_version`) or start a second draft to iterate. Once a version is `tested`, it is frozen evidence: a further change needs a new draft from the version the person wants to build on, and the person decides what happens to the tested one.

Accept, reject, and discard are the person's decisions. Do not call them unless the person explicitly tells you to for that exact version. Present the calibration evidence and ask. `accept_version` needs `rollback` (`--rollback`) when the version was not drafted from the current version, for example because a newer registration replaced its base; pass it only after the person confirms that replacing the newer current version is intended.

On servers without drafts, `version register --calibrated-from N` (MCP `create_version` with `calibrated_from: N`, where its schema exposes it) records lineage for a revised version, and registering makes it current immediately; say so before registering. `version get` and `list` with `--output json` return it as `calibrated_from`; the UI shows "Made by calibrating vN". Without the flag, register normally and record N in the run note.

## Calibration runs

Each calibrate call records a run for one version and one set; calibration runs (CLI `evaluator calibration run`, MCP `calibration`) take no params. Agents calibrate only on `train` and `validation`: `kitaru_workflow_start` refuses `calibration` with `split: "test"` (`permission_denied`). A person scores test from the Kitaru UI or CLI, and auto-calibrate scores its best version on test on the server. Do not run the CLI on test for the person; its output does not show test agreement anyway. The run copies the confirmed labels it scored, so its results stay readable against those labels even after someone edits one. Read results from the run rather than from a later recomputation when reporting what a specific calibration measured. `runs changes` (or the `label_changes` in `get_calibration_run`) lists which labels changed since the previous run; inspect them before comparing two runs, because a label change can explain a shift in agreement.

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

## Root causes

A root cause is a short, evaluator-level reason for a group of disagreements, such as "Accepts any policy lookup, not the one for the order". Root causes belong to the evaluator, so later versions are measured against the same groups. When `evaluator root-cause --help` or the `list_root_causes` operation is absent, skip this section and explain disagreements one at a time as before.

Group as its own step, as soon as a `train` calibration run finishes. Do not group or read `validation` rows: they are what the draft is checked on. Do not wait for the person to ask for a draft: the UI shows the groups on its Disagreements step, before any draft exists. Skip it when the run has no disagreements, or when all of them already have a root cause. Grouping does not start a draft; stop after step 4 unless the person asked for one. When you are asked for a draft and the base version's latest train run still has unassigned disagreements, group those first.

1. Read the run's disagreements (`calibration runs get`, or `get_calibration_run`): the rows whose agreement is a mismatch. Never read or group `test` rows; the server rejects assigning a test run's disagreements (HTTP 422), and MCP withholds them anyway.
2. List the evaluator's existing root causes (`root-cause list`, or `list_root_causes`). Reuse one by id or exact title when it fits; create a new one only for a genuinely different reason. Keep the set small, a handful at most, so each one points to one fix.
3. Assign each disagreement to exactly one root cause with `assign_root_causes` (or `root-cause assign --source agent`; MCP records agent-written root causes as `source: agent` by itself). A title reuses a root cause or creates it. Only disagreements of that run can be assigned. Pass `replace: true` to drop the run's other assignments when regrouping, or `unassign_expectation_ids` to remove single ones. Do not leave disagreements unassigned without saying so; the summary reports them as `unassigned_disagreements`.
4. Explain each root cause to the person in one sentence with an example session before changing anything.

When drafting a fix, record one change line per root cause the draft addresses with `set_version_changes` (or `root-cause set-change`), for example "Require the policy id to match the order's". Write a line only for root causes the draft actually changes. Lines can be edited while the draft is `writing` or `draft` and lock when it runs.

After the draft is calibrated, read the `root_causes` summary of the `train` set in `get_calibration` or `calibration get` with `--compare-to`: each entry has `disagreements` now, `compared_disagreements` in the compared version, `fixed`, and `regressed`. Report regressions first, then fixes, root cause by root cause, then any `unassigned_disagreements`. The draft's own runs are grouped like any other, as soon as they finish and before you report on them, reusing the same root causes. The person still decides whether to accept the version.

## Auto-calibrate

Auto-calibrate repeats the draft, calibrate, compare loop with the agent writing each draft while the server judges it. When `evaluator auto-calibrate --help` or the `*_auto_calibration` operations are absent, skip this section and iterate by hand as above.

### Preflight and consent

Run `preflight_auto_calibration` (or `auto-calibrate preflight`) first. Show any failed `checks` with their `message`, `required`, and `actual`: the start version must already be calibrated on train and validation (`start_version_calibrated`), and the evaluator needs enough validation labels, train disagreements, and test labels, with no other active run (`no_active_run`). Show the `estimate`: `max_rounds`, `scorings_per_round`, `test_scorings`, and `total_scorings`. Each scoring runs the evaluator on one session and may cost model credits. Get the person's explicit OK on that cost before starting, and start only when `ok` is true.

### The loop

1. Start with `start_auto_calibration` (or `auto-calibrate start`), from `version` (default the current version), with optional `max_rounds` and `target_agreement` (`--target`, a validation agreement fraction). Pass an `idempotency_key` so a retry does not start a second run.
2. Ask for the next step with `next_auto_calibration` (or `auto-calibrate next`) and act on its `action`:
   - `continue`: if `pending_version` is set, finish that draft instead of starting another. Otherwise create a draft from `base_version` (`create_draft` with `version` set to it, or `version draft EVALUATOR@BASE_VERSION`). Read the disagreements of the base version's **train** run only and learn from them; do not tune on validation rows. Assign any still unassigned to root causes before creating the draft, write the draft's change lines as above, edit the draft, mark it ready, then calibrate it on `train` and `validation`. When its train run finishes, group that run's disagreements. Call `next_auto_calibration` again with `version` set to that draft.
   - `wait` with `calibration_running`: the reported version's runs are still scoring. Wait, then call `next` again with the same version.
   - `wait` with `calibration_missing` or `calibration_failed`: start the missing or failed train or validation calibration again, then call `next` with the same version.
   - `stop`: the run ended. `reason` names the stop rule (`target_reached`, `no_progress`, `out_of_signal`, `budget`), `finished_by_user`, or `paused`. Stop drafting.
3. Repeat step 2 until `stop`.

The server keeps the best version by validation result and, after a stop rule fires or the run is finished, scores only that version on `test` itself. The agent never scores test and never sees test numbers: through MCP the run's `test` block keeps its status but its `matches`, `labels`, and `agreement` are withheld (`test_results_withheld`), and `generalizes` is null. Do not look them up another way.

### The person's decisions

Pause (`pause_auto_calibration`), resume (`resume_auto_calibration`, which returns the next step), and finish (`finish_auto_calibration`, which stops now and tests the best version so far) are the person's calls. Call them only when the person asks.

The run never accepts a version. On `stop`, read the run (`get_auto_calibration`) and present its `rounds` (each version's `description`, validation agreement, and train disagreements, with its change lines from `get_version_changes`), the `best_version`, the `stop_reason`, and the test status; the person sees the test result in the Kitaru UI. If the best version is still the start version (round 0), no draft improved on it; say so. Otherwise let the person choose: **Keep** the current version (`reject_version` on the best version) or **Use** the best version (`accept_version`). Call either only when they say so for that version.

### Resuming in a new session

Read the active run with `get_auto_calibration` without `auto_run_id` (the newest run) or `auto-calibrate list`. If its `status` is `running`, call `next_auto_calibration` with no `version` to reread the current instruction, then continue the loop. If it is `paused`, ask the person whether to resume.
