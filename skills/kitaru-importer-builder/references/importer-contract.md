# Kitaru importer contract

Use this reference to inspect the installed importer surface, implement the parser callable, choose an installation mode, and cross remote-state boundaries safely.

## Contents

- [Authority and capability fingerprint](#authority-and-capability-fingerprint)
- [Parser contract](#parser-contract)
- [Optional API fetching](#optional-api-fetching)
- [Identity and deduplication](#identity-and-deduplication)
- [Local scaffold and test](#local-scaffold-and-test)
- [Installation modes](#installation-modes)
- [Registration and import](#registration-and-import)
- [Remote partial states](#remote-partial-states)
- [Report a Kitaru or skill bug](#report-a-kitaru-or-skill-bug)

## Authority and capability fingerprint

Treat the installed Kitaru SDK version and offline schema as authoritative for local commands and parser types. Determine the selected server version separately before relying on remote deduplication scope; a local SDK version alone does not establish the server contract. Re-check the current installed schema before relying on these parser, API-fetch, and connection contracts.

Inspect read-only before emitting exact commands:

```text
kitaru version
kitaru schema importer scaffold
kitaru schema importer test
kitaru schema importer register
kitaru schema importer version register
kitaru schema session import
kitaru schema connection create
```

Confirm the installed parser import path in the active Python environment. Record this fingerprint:

| Capability | Evidence to record |
|---|---|
| Server identity | Selected server and its reported version, separate from the local SDK version; verified deduplication scope |
| Parser types | `Parser`, `ImportedSession`, `ImportedNode`, and `ImportFailure` import successfully; `Importer` and `FetchingImporter` when an object entrypoint is needed |
| API fetching | Installed provider support, accepted query fields, fetch entrypoint, connection schema, and bounded provider selection |
| Scaffold | Exact destination and overwrite behavior, or that manual file creation is required |
| Local test | Entrypoint, payload, params, timeout, and code-execution warning, or the project-native isolated test path |
| Registration | Script/package choice, entrypoint, provider, and version behavior when remote registration is requested |
| Version registration | Whether an existing importer can receive an immutable new version when that remote action is requested |
| Session import | Exact importer and agent versions, payload, params, optional RFC 6901 `join_on`, `--max-sessions`, durable tags, and wait behavior when a remote import is requested |

Stop only when a capability required by the requested outcome is absent. Parser types are required to author against the installed contract. Missing scaffold or local-test helpers may use explicit file creation and project-native isolated tests when those paths still exercise the installed parser contract. Missing registration or session-import capabilities limit remote actions; they do not prevent completing a locally validated importer. Do not upgrade Kitaru or substitute draft syntax without the user's separate direction.

Before authoring a parser, distinguish a static export from a live provider
entrypoint. Langfuse, Braintrust, LangSmith, Logfire, and Arize Phoenix ship
importer-backed adapters in their importer packages behind an `adapter` extra;
check the installed package's pinned `kitaru` requirement, which newer releases
raise. They wrap an already instrumented Python entrypoint
and use the provider trace after its run; they are neither parser entrypoints
nor standalone adapter distributions. Route that request to
`kitaru-adapter-builder` before scaffolding a custom importer.

### Built-in importer catalog

Kitaru servers register a default importer catalog at startup. On current Kitaru it contains `kitaru/braintrust`, `kitaru/langfuse`, `kitaru/logfire`, `kitaru/langsmith`, `kitaru/mlflow`, and `kitaru/phoenix`, which parse exports and fetch from the provider API through a connection, plus `kitaru/kitaru-jsonl`, which parses the Kitaru JSONL contract only. Older servers may lack entries; `kitaru/mlflow` arrived in Kitaru 0.27.2. Confirm exact versions with `kitaru importer list` or `kitaru importer version list IMPORTER` when a connection is configured. Without one, do not rebuild a parser for these sources; the matching `kitaru-<provider>-importer` package parses their exports locally.

The Kitaru repository also contains `elevenlabs-importer` (parse and API fetch) and `mastra-importer` (parse only) under `plugins/packages/`. Their READMEs describe them as development packages outside the default catalog: the Mastra README registers its single-file parser with `--script`, and the ElevenLabs README registers a locally built wheel with `--package` for a worker that can resolve it. Start from those packages for ElevenLabs Agents or Mastra sources before writing a new parser, and register one only through the gated registration below.

## Parser contract

The reference parser shape is:

```python
from collections.abc import Iterator
from typing import Any

from kitaru.task.importer import ImportFailure, ImportedSession, Parser


def parse(
    payload: bytes, params: dict[str, Any]
) -> Iterator[ImportedSession | ImportFailure]:
    ...


parser: Parser = parse
```

The worker passes the complete payload as `bytes` and one JSON-compatible parameters object. It advances the iterator one item at a time. A parser exception while creating or advancing the iterator is a task-level parser failure; a yielded `ImportFailure` is one isolated failed item.

### Imported session fields

| Field | Meaning |
|---|---|
| `external_id` | Stable source identity used with a nonempty registered provider for deduplication |
| `status` | Installed `SessionStatus` value |
| `name` | Useful source-derived label or `None` |
| `inputs`, `outputs` | JSON-compatible session-level content |
| `input_text_selector`, `output_text_selector` | Optional pointers to session text |
| `error` | Root/session failure, not every failed descendant |
| `started_at`, `ended_at` | Aware timestamps when available |
| `metadata` | Bounded source and fidelity metadata |
| `framework` | Source framework when it can be established |
| `nodes` | Root `ImportedNode` trees, a flat node list linked by `parent_external_id`, or a mix, in deterministic order |

### Imported node fields

Map the installed model rather than copying this list blindly. The reference includes:

- `external_id`, required and unique within the session, which identifies the node;
- optional `parent_external_id`, which names the parent of a top-level node in a flat list;
- optional `links`, a list of `NodeLink(external_id=..., kind=...)` relations to other nodes in the same session;
- `trace_id`, `node_type`, `name`, and `status`;
- `error`, `started_at`, and `ended_at`;
- `input_text_selector`, `output_text_selector`, `system_prompt_selector`, and `reasoning_selectors`, JSON Pointers into `outputs` that select visible reasoning;
- `inputs`, `outputs`, `attributes`, and bounded `metadata`;
- `requested_model`, served `model`, `model_provider`, and `model_params`;
- `tokens`, `cost`, `tool_name`, and `subagent_id`;
- `children`, which Kitaru flattens depth-first; a nested child's parent is the node it is nested under.

Reference node types are `llm_call`, `tool_call`, `subagent_call`, and `span`. Do not infer a semantic type merely from a suggestive name when the provider exposes a stronger field.

Nodes are identified by `external_id`, not by position. Express the primary hierarchy in either form, or mix them:

- nested nodes with `children`; a nested child must leave `parent_external_id` unset, because its parent is the node it sits under; or
- top-level nodes that name their parent with `parent_external_id`.

The server stores `parent_external_id` and `links` as sent and resolves them when reading, so a parent may appear after its children in the list. Order nodes deterministically anyway so repeated parses produce the same projection. Preserve extra source DAG edges, such as a second parent, as `links` entries with a short descriptive `kind` (the Langfuse importer uses `source_parent`). Record a topology limitation in metadata only when a source relation cannot be represented as a parent or a link.

`flatten_nodes` in `kitaru.task.importer` raises `SessionImportError` for a repeated node `external_id` within one session, a cycle in nested `children`, or a nested child that names a parent. That error is not isolated to the item: it fails the whole import task. Deduplicate identical source nodes and yield `ImportFailure` for an item with conflicting duplicates before emitting it. `kitaru importer test` does not run `flatten_nodes`, so call `flatten_nodes(session.nodes)` on every parsed session in a unit test. A node whose `external_id` is empty, or which links to itself, fails model validation inside the parser.

Older Kitaru releases before 0.27.0 used positional `index`, `parent_index`, and `secondary_parent_indexes` fields. They are gone from the importer model, which rejects unknown fields; only the Kitaru JSONL file format still carries `index` fields.

## Optional API fetching

Keep a parser-only callable for uploads when that meets the goal. Parsers may return either `Iterator[ImportedSession | ImportFailure]` or `AsyncIterator[ImportedSession | ImportFailure]`. For API imports, register an object exposing both `parse(payload, params)` and `fetch(query)`. The fetch method returns a sync or async iterator of `bytes`; Kitaru passes each yielded payload to the parser. Register the object attribute, not its class or only its `parse` method.

The task ingests each yielded payload before pulling the next one. When a later payload yields a session `external_id` that this run already created, Kitaru adds its nodes to that session, replacing nodes with the same `external_id`, and counts the item as skipped; the later payload's name, status, inputs, outputs, timestamps, and metadata are not applied. Keep every trace of a session in one payload whenever `parse` derives session fields from all of its traces. The built-in fetchers resolve session keys from the provider listing, hold a session until all of its traces are fetched, and yield complete sessions in batches, oldest first. They use the async helpers `stream_bounded`, `gather_bounded`, and `retry_rate_limited` from `kitaru.task.importer`; bounded concurrency through these helpers requires an async-generator `fetch`. The task closes `fetch` early when the import stops, for example at `--max-sessions`, so put request cleanup in a `finally` block.

The runtime protocols are `Importer` and `FetchingImporter` from `kitaru.task.importer`. The `Fetcher` callable accepts one `dict[str, Any]` query. Keep credentials out of query and parser parameters. Use the resolved connection values made available to the task environment. Read credentials during fetching rather than module import so offline parser tests need none.

Before implementing fetching, inspect the installed provider package and exact registered entrypoint. A known provider name alone does not prove that an older installed version supports API imports. Reuse existing support when it meets the selection and fidelity requirements.

The shared query accepts `trace_ids`, timezone-aware `since` and `until`, positive `concurrency`, and importer-specific fields. Without `trace_ids`, `since` is required; `until` cannot precede `since`. Freeze both time bounds for a reproducible window, or prefer a small exact trace-ID selection. Validate provider-specific fields and impose numeric request, page, payload, concurrency, and retry limits. Do not promise a durable pagination cursor unless the implementation actually persists one.

Declare the provider's JSON connection schema on importer registration with `--connection-schema` when supported. This is parent metadata, not a parser argument or a version-specific credential store. Describe ordinary configuration and secret fields according to the installed schema conventions. Reuse a matching provider connection; create one through `kitaru connection create NAME --importer IMPORTER` when authorized. Connection creation takes the bare importer parent name or ID, without an `@VERSION` suffix. Inspect its schema for secure input options; never place literal credentials in example commands, source, or fixtures.

For a packaged fetching importer, declare fetch dependencies under the `api` extra in `pyproject.toml`. The worker installs the package with `[api]` for API imports and the bare package for uploads. Script importers declare dependencies inline; those dependencies are installed for both source types.

For an object exported as `importer`, use `--entrypoint importer` in script registration or `--entrypoint package.module:importer` in package registration. A bounded API import then has this form:

```text
kitaru session import \
  --importer IMPORTER@VERSION \
  --agent AGENT@VERSION \
  --connection CONNECTION \
  --trace-id TRACE_ID \
  --max-sessions 5 \
  --tag 'kitaru-importer-smoke:provider-unique-id' \
  --wait
```

API import has no FILE argument. FILE cannot be combined with query flags or `--connection`. An omitted API connection resolves the provider default; select an explicit connection when source identity matters. Import creates persistent sessions from fetched data, so obtain authorization for that provider selection before execution. Keep query, connection ID, import and job IDs in the receipt without copying secrets.

## Identity and deduplication

On Kitaru servers 0.24.0 and newer, the deduplication key is `(imported_from, external_id, agent_id)`: the registered importer provider, source session identity, and logical destination agent. Agent version, owner, content, and importer version are not part of the key. Reimporting the same provider/external ID into the same agent skips it even when targeting a new agent version. A different logical agent can receive a separate copy.

Server 0.23.0 uses the global `(imported_from, external_id)` pair, so the same source can collide across agents. Release 0.24.0 introduced the agent-scoped constraint through migration 006. Determine the selected server version, not just the local SDK version. For unknown or other legacy server versions, verify the applicable runtime contract before relying on either scope.

Require a stable nonempty provider before claiming retry or duplicate-skip guarantees. Current registration permits an omitted provider, but provider-less imports are not reliably deduplicated because the stored uniqueness key contains a null value.

Construct a collision-free namespaced external ID from stable encoded components. One readable form is to percent-encode every UTF-8 component as a URI path segment and join the encoded segments with `/`:

```text
<encoded source instance>/<encoded native session or trace id>
```

Use one specified encoding everywhere and test values containing `/`, `%`, `:`, and non-ASCII text. Do not concatenate raw components with a delimiter that may also appear inside a component.

The nonempty registered provider supplies the outer namespace. Include account, workspace, project, collector, or tenant information in `source instance` whenever the source can reuse native IDs across those scopes. Require an explicit `source_instance` parameter when the export cannot establish one safely.

Construct node IDs from separately encoded source-instance, native-trace, and span, run, or event components. Scope them consistently when the source can reuse IDs across accounts.

Consequences:

- rerunning an occupied key in the applicable server scope is expected to count as skipped;
- a conflict with a session from an earlier import skips it without updating its session, nodes, or agent-version provenance;
- a session `external_id` yielded again within the same run adds its nodes to the session created first and counts as skipped, without applying the repeated item's session-level fields;
- changing the agent version or importer version does not repair or replace an occupied key;
- a source instance fallback such as a filename is weaker and must be reported.

Use a deterministic content digest to detect changed content locally before a remote rerun. See [normalization-patterns.md](normalization-patterns.md).

## Local scaffold and test

Use only commands confirmed by the installed schema. The reference forms are:

```text
kitaru importer scaffold NAME --path path/to/provider_importer.py

kitaru importer test path/to/provider_importer.py \
  --entrypoint parse \
  --payload path/to/redacted-export.json \
  --params '{"source_instance":"workspace"}' \
  --timeout 10
```

Scaffolding writes one file and conflicts when the destination exists unless an explicit force option is used. Inspect the existing file and ask before overwriting it.

Local testing validates the script source, imports the entrypoint in a child process, invokes it when a payload is supplied, and checks yielded types and counts. It captures bounded output and enforces a timeout. It does not prove semantic mapping, join correctness, topology, replay readiness, or safety. It is not a sandbox.

Before installing local dependencies, show the user the exact pinned dependencies, their provenance, and the isolated target environment. Ask for explicit approval to install that exact set. Record `none` when the importer uses only the standard library. The remote worker's dependency installation does not make dependencies available locally.

Before running the local importer test, separately show the exact command, importer path, fixture, parameters, and isolation controls. Ask for explicit approval to execute it. Do not treat dependency-installation approval as approval to run importer code.

Run any untrusted importer or importer newly generated in the current task only in a credential-free isolated environment that prevents access to ambient project and cloud credentials. Stop when suitable isolation is unavailable; do not fall back to the normal project shell. The child process used by Kitaru constrains duration and output, but it is not a security sandbox.

## Installation modes

### Script mode: default

Use one script with one top-level attribute entrypoint. Prefer the standard library. When a dependency is necessary, declare minimal exact versions in PEP 723 inline metadata if the installed worker supports it:

```python
# /// script
# dependencies = ["provider-sdk==1.2.3"]
# ///
```

Review the dependency's provenance. Install the exact version only after the local dependency approval described above. Test untrusted or newly generated code in the required credential-free isolated environment. Inline dependencies are executable supply-chain input to the worker, not harmless metadata.

Choose script mode when the importer is private, small, or used by one project. A local script can be a complete deliverable without being copied into Kitaru's OSS repository.

### Package mode: conditional

Use package mode only when the importer already benefits from a maintained distribution route. The reference registration contract requires:

- one exact PEP 508 `==` version;
- no URL, environment marker, wildcard, range, or editable source;
- an entrypoint in `MODULE:ATTRIBUTE` form;
- a trusted package index reachable with the worker's configured credentials.

Do not promise that a local or private package can install remotely until the actual worker route is verified. Prefer script mode when index authentication is uncertain.

## Registration and import

Registration and trace import are separate remote mutations.

Reference first-version commands:

```text
kitaru importer register NAME \
  --script path/to/provider_importer.py \
  --entrypoint parse \
  --provider PROVIDER

kitaru importer register NAME \
  --package 'distribution==1.2.3' \
  --entrypoint package.module:parse \
  --provider PROVIDER
```

Reference new-version command:

```text
kitaru importer version register IMPORTER \
  --script path/to/provider_importer.py \
  --entrypoint parse
```

Registration creates executable remote state. The first registration may create the importer parent, upload a source blob, and then create the first immutable version. Preserve every returned identifier. If the parent exists after a later step fails, resolve it and use version registration rather than blindly recreating it. `kitaru importer version register` accepts `--idempotency-key`: retrying the exact invocation with the same key returns the original result instead of creating a second version. `kitaru importer register` has no such option, so check `kitaru importer get NAME` before repeating it.

Reference bounded import:

```text
kitaru session import path/to/redacted-export.json \
  --importer IMPORTER@VERSION \
  --agent AGENT@VERSION \
  --params '{"source_instance":"workspace"}' \
  --max-sessions 5 \
  --tag 'kitaru-importer-smoke:provider-unique-id' \
  --wait
```

`--max-sessions N` (Kitaru 0.26.0 and newer) stops the import after it creates N sessions; skipped duplicates and failed items do not count toward the limit. An API import stops fetching at the limit (0.27.0 and newer). When the import stops there, `stats.limit_reached` is true and the CLI adds a warning. Items after the cutoff were never ingested, so treat them as untouched rather than failed.

For an eligible per-turn export, add the dedicated join option only when the installed schema exposes it and the mapping establishes a strict conversation key:

```text
  --join-on '/conversation/id'
```

The CLI `--join-on` value is an RFC 6901 JSON Pointer. The CLI only validates the pointer syntax and passes it to the parser as `params["join_on"]`, and it rejects a command that also sets `join_on` in `--params`. Kitaru does not group traces itself, so a custom parser that accepts this option must read `params["join_on"]` and implement the join, for example by resolving it with `kitaru.json_pointer.resolve_json_pointer(record, pointer)`, which returns `(found, value)`. A parser that does not support joining should reject a `join_on` parameter rather than ignore it, because an ignored option silently imports every trace as its own session. Dotted paths, when a particular parser supports them, belong in that parser's documented `--params` instead of this dedicated option; the built-in Braintrust, Langfuse, and LangSmith importers accept a dotted path or a JSON Pointer as `join_on`.

`fetch(query)` never receives `params`, so a fetcher cannot batch traces by a custom join key. A parser can join only traces inside one fetched payload; a session repeated in a later payload keeps the first payload's session fields. The built-in fetchers batch by the provider's default session key, so an API import with a custom `join_on` groups only traces that also share that key.

Use exact importer and agent versions. File import uploads the payload; API import fetches it in the task. Both create a job and may create persistent sessions. A local timeout ends waiting, not the remote job; follow it with `kitaru job watch JOB`, or stop it with `kitaru job cancel JOB`, which requests cancellation without waiting. `kitaru session import` also accepts `--idempotency-key`, so a retried invocation with the same key returns the original job instead of creating another. With `--wait` on Kitaru 0.28.0 and newer, a completed job exits non-zero (`remote_failed`) when items failed and none were created or skipped. A partial failure still succeeds and reports warnings (`N item(s) failed to import.` plus samples) unless you pass `--fail-on-failures`, which requires `--wait`. On older versions, the exit status reflects only the job. Read `stats.created`, `stats.skipped`, `stats.failed`, `stats.limit_reached`, and the warnings rather than relying on the exit code. Use `kitaru import get IMPORT_ID` or `kitaru import list` to re-read an import, and `kitaru session read SESSION...` (Kitaru 0.27.7 and newer) to inspect imported sessions as compact transcripts. Tags may be applied after import and can fail separately; preserve the session and job receipt before attempting follow-on mutations.

Before each action, confirm the active principal, tenant or project, least-privilege permissions, exact source or payload, and expected persistence. Never reuse an earlier approval for the second action.

## Remote partial states

Registration and import are multi-step flows. Possible durable states include:

- importer parent exists without the intended version;
- source blob exists without a completed version;
- payload blob exists without a job;
- job exists and continues after the local waiter times out;
- the server ended the import task at its timeout, which defaults to 1200 seconds since Kitaru 0.27.7 (`KITARU_SERVER_IMPORTER_TASK_TIMEOUT_SECONDS`), and sessions created before the cutoff remain; bound large imports with `--max-sessions` or a narrow time window;
- earlier sessions exist after a later parser item crashes;
- on Kitaru older than 0.27.4, a session exists after its initial node ingestion fails;
- a session repeated within one run kept the first payload's session fields, and a later payload's nodes are missing when their ingestion failed;
- import succeeded but post-import tagging failed.

The reference result counts created, skipped, and failed items, records `limit_reached`, and retains at most 20 failure samples. The sample list is not a complete failure ledger when the failed count is larger.

Always re-read current state before retrying. On Kitaru 0.27.4 and newer, each imported session and its initial nodes are committed in one transaction, so a failed item leaves no session behind and a same-scope rerun retries it while skipping the sessions that were created. On older servers, session creation preceded node ingestion, so an incomplete session could occupy the deduplication key and a whole-payload retry could skip it rather than repair it.

## Report a Kitaru or skill bug

Offer a prefilled GitHub issue draft only when this skill's instructions contradict `kitaru schema` or the installed parser/CLI contract, or when Kitaru fails unexpectedly. Inspect `kitaru schema feedback` or `kitaru_feedback_draft` for `target`: pass `--target skills` (`target: "skills"`) for stale skill guidance (`zenml-io/kitaru-skills`) and leave `"kitaru"` for Kitaru bugs (`zenml-io/kitaru`), or omit `target` on older versions and name `kitaru-importer-builder` in the draft. Neither tool sends anything; show the exact drafted title and body first, exclude raw traces, private endpoints, and secrets unless approved, and let the user review and submit the link.
