# CLAUDE.md

Shared contributor guidance lives in [`AGENTS.md`](AGENTS.md). Follow it first
for contributor scope, validation, accuracy, distribution, and release rules.

## Claude Code invocation

Claude Code exposes the skills as `/kitaru-hosted-onboarding-tour`,
`/kitaru-guided-tour`, `/kitaru-investigation`, `/kitaru-insights`,
`/kitaru-trace-viewer`, `/kitaru-validate-evaluator`,
`/kitaru-policy-checks`, `/kitaru-replay-experiment`,
`/kitaru-importer-builder`, `/kitaru-adapter-builder`, and
`/kitaru-workspace-push`, and may also select
them automatically from their frontmatter descriptions.

## Additional skill editing guidance

Preserve these details in the published skills when editing them; these are
not instructions to execute the workflows during repository maintenance.

- Keep investigation inspection, sampling, and synthesis detail in
  `skills/kitaru-investigation/references/investigation-method.md`, and exact
  CLI/MCP routing and product gaps in its `references/kitaru-operations.md`.
- Keep how structured insight reports and the chat report are laid out in
  `skills/kitaru-insights/references/presentation.md`: plain-text summaries,
  chart selection and the 11 hard chart limits across the 17 typed artifacts,
  grid-tile `highlight` selection, natural rank order (`findings[0]` first),
  and the ranked chat report table.
- Keep quickstart recognition and idempotent setup in each applicable skill's
  `references/starter-template.md`.
- Keep replay, importer, and adapter orchestration and approval gates in their
  respective `SKILL.md` files; keep detailed contracts and methods in their
  `references/` directories.
- Preserve custom evaluator authoring when no installed evaluator fits, or when
  the user declines a relevant match and requests custom authoring with
  equivalent reviewed evidence.
- Keep the hosted tour's prepared-environment contract and one bounded durable
  state read. Keep the public tour's complete replay run card and approval before
  experiment creation or execution.
- Narrate the public tour for someone who has read neither the sample agent nor
  Kitaru documentation. Explain each meaningful stage and next useful decision.
- Preserve generic first-run routing between a tour, specific-behavior debugging,
  and bounded discovery. Distinguish missing package support, host configuration,
  capability mode, and a pending host restart when choosing MCP or CLI.
- Route unsupported-provider setup to the importer builder, returning to
  investigation after usable sessions exist. A private script importer is a
  complete outcome; publication is optional.
- Check supported adapters, importer-backed adapters, importers, and OTLP before
  custom adapter development. A project-local adapter is a complete outcome.
- Keep the trace viewer's anchor rules and runtime API in
  `skills/kitaru-trace-viewer/references/viewer-contract.md`, and its rule that
  the reviewer, never the assistant, saves notes through the viewer.
- Keep `kitaru-workspace-push` gated on a dry run before writes, explicit user
  confirmation (including raw session upload and missing connection secrets),
  and the rule that the user runs secret-setting commands in their own terminal.
- Keep `kitaru-policy-checks` strict about the three-bucket split (deterministic
  `policy_rules` first, `when`/`require_evidence`-gated TypeSafe checks for
  narrow English and subjective taste), fail-closed `held` routing, and handoff
  to `kitaru-validate-evaluator` for human calibration.

## Local Claude Code testing

```bash
mkdir -p .claude/skills
cp -R skills/kitaru-hosted-onboarding-tour .claude/skills/
cp -R skills/kitaru-guided-tour .claude/skills/
cp -R skills/kitaru-importer-builder .claude/skills/
cp -R skills/kitaru-adapter-builder .claude/skills/
cp -R skills/kitaru-investigation .claude/skills/
cp -R skills/kitaru-insights .claude/skills/
cp -R skills/kitaru-trace-viewer .claude/skills/
cp -R skills/kitaru-validate-evaluator .claude/skills/
cp -R skills/kitaru-policy-checks .claude/skills/
cp -R skills/kitaru-replay-experiment .claude/skills/
cp -R skills/kitaru-workspace-push .claude/skills/
```

For marketplace testing:

```bash
/plugin marketplace add zenml-io/kitaru-skills
/plugin install kitaru@kitaru
```
