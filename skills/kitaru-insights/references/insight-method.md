# Insight method

Use this reference to choose a level, pick sessions, turn notes into patterns, measure them, and decide what a card may claim.

## Contents

- [Choose a level](#choose-a-level)
- [Estimate the budget](#estimate-the-budget)
- [Agree the focus](#agree-the-focus)
- [Build the context brief](#build-the-context-brief)
- [Count cheaply first](#count-cheaply-first)
- [Pick the sample](#pick-the-sample)
- [Read and take notes](#read-and-take-notes)
- [Group notes into patterns](#group-notes-into-patterns)
- [Deep waves](#deep-waves)
- [Measure with Jev](#measure-with-jev)
- [Tally and state confidence](#tally-and-state-confidence)
- [Explain with code](#explain-with-code)
- [What a good finding says](#what-a-good-finding-says)
- [Compare with earlier runs](#compare-with-earlier-runs)
- [Compare agent versions](#compare-agent-versions)
- [Compare time windows](#compare-time-windows)
- [Experiment-run comparisons](#experiment-run-comparisons)

## Choose a level

| Level | What runs | Reads | Can claim |
|---|---|---|---|
| Quick | `kitaru session analyze` with a server analyzer over the pinned scope (`kitaru import analyze` for a single import on older Kitaru) | No session text by the user's models; `kitaru/openai-session-findings` sends it to OpenAI | What the analyzer's fixed counters found, or that analyzer's per-session verified findings |
| Standard | Cheap counts, then readers over about 40 sessions, then grouping | About 40 sessions | Patterns with examples; a rough rate from the random slice only |
| Deep | Standard, then checker, measurement, and first-failure waves | About 40, then every pattern measured on a fresh random sample of 100 to 200, or on every session in scope with Jev | Patterns that survived a refutation attempt, with a measured rate, and exact first-failure nodes |

Default to Standard. Propose Deep when the user wants numbers they can act on, the scope is large, or Standard found patterns whose rates matter for prioritizing. Propose Quick alone when the user wants a cheap first look or no session text should leave Kitaru; in the second case, leave out `kitaru/openai-session-findings`.

Scale the Standard sample down for a small scope: `pick_sample.py` picks every session when the scope is no larger than the targeted plus random budget (40 by default), and the tally then reports exact counts. Deep's measurement wave adds nothing in that case; skip it.

## Estimate the budget

Before approval, estimate from the scope's session sizes: about 6,000 condensed tokens per ordinary session is a starting guess. After condensing, use the `estimated_tokens` total that `condense_sessions.py` reports, plus about 1,500 tokens of brief per subagent. Name the reader and measurement model tiers, and say the estimate covers input only.

Report the number of sessions read, the estimated tokens, the subagent count, and what will be written: for example, "Deep: reads 40 sessions in full, then checks 5 patterns against 150 more; about 1.3M input tokens across 30 subagents; writes one structured insight report with up to 8 primary findings."

## Agree the focus

Ask two questions in the same message as the level and budget, so the user answers once:

- **What do you already monitor?** Dashboards, alerts, or eval reports the user already reads, such as tool failure counts in an observability tool. What they already see is background: a card about it must say why it happens, narrow it to a cohort, or show a clear change, or it is dropped.
- **What do you care about most?** For example tools and loops, cost, wrong answers, user frustration, or a release. The answer steers the reader brief and breaks ties when ranking cards.

Record both in `run.json` under `focus`, with the user's words. When the user does not answer, continue with the full lens checklist and say so in the report. When the user names a time comparison ("this week against last week"), plan the windows now ([Compare time windows](#compare-time-windows)).

## Build the context brief

When the agent's repository is reachable, follow the `kitaru-investigation` context-brief method, then add two lists the lenses need ([insight-lenses.md](insight-lenses.md#lenses-from-the-users-own-material)):

- **Rules:** every instruction, policy, and guard the agent is given, with its file and line, written to `RUN/rules.json`.
- **Eval coverage:** the user's existing evals and what each one checks, with file paths.

Keep both short and literal: quote the rule, do not paraphrase it into something stricter. Continue without them when the repository is unavailable, and say which lenses that disables.

## Count cheaply first

Over the whole pinned scope, collect what the server can count without reading text:

- `python3 scripts/scope_counts.py RUN/scope/*.json --out RUN/scope_counts.json` reports status, origin, cost concentration, duration and token distributions, cache reads, and the same per agent version, from the saved session list pages;
- the analyzer's resource cards when the installed analyzer produced them: cost concentration, where time goes, context growth, prompt cache use, and common paths;
- failed tool and model nodes per session through the node `node_type` filter;
- `kitaru_failure_matrix` over the scope, when MCP is available, for where failures first appear by tool or step;
- `python3 scripts/tool_stats.py RUN/export --out RUN/tool_stats.json --table-out RUN/tool_table.md` for per-tool calls, failures, retries, identical repeats, loops, and cycles, with example sessions and nodes. Run it on the exported sample after [Pick the sample](#pick-the-sample), or on a whole-scope export when the user's focus is tools ([kitaru-operations.md](kitaru-operations.md#count-cheaply) gives the export). Say which sessions it counted: counts from a sample describe that sample, not the scope.

Use these to aim the sample and to give each pattern a countable proxy when one exists. Report them as counts over the full scope; they need no sampling caveat. Uniform counts, including zero tool calls, are not findings by themselves. Check whether the recorded behavior matters for the agent's task. Distinguish observed absence from missing instrumentation: a trace with no recorded tool calls does not prove the agent used no tools when tool activity was not captured.

## Pick the sample

Run `scripts/pick_sample.py` over the saved session list pages:

```bash
python3 scripts/pick_sample.py RUN/scope/*.json --targeted 25 --random 15 --out RUN/sample.json --ids-out RUN/population_ids.txt --picks-out RUN/picked.txt
```

It records a fresh seed unless `--seed` is given. It draws two parts and records why each session was picked:

- **Targeted picks** aim at likely trouble and extremes: failed sessions, shuffled with the seed so later failures are as likely as early ones, fill up to half, and the rest rotate through the highest and lowest cost, the most tool calls, and the longest and shortest duration. They find patterns fast but overrepresent failure.
- **A random slice**, drawn with a recorded seed from the whole scope, independent of the targeted picks. Only this slice supports a rate.

A session can be both targeted and random; keep both reasons. The default for Standard is 25 targeted and 15 random. Record the seed in `run.json` so the same sample can be redrawn.

## Read and take notes

Give each reader subagent five to eight condensed transcripts and the reader brief from [subagent-briefs.md](subagent-briefs.md), which carries the read-lens checklist from [insight-lenses.md](insight-lenses.md#read-lenses). Include the context brief and `rules.json` when they exist. Each reader writes one note per session, so the main agent never needs the transcripts.

Without subagents, read the transcripts yourself in batches of five to eight, write the same notes, and clear each batch from working memory before the next. Tell the user that reading was sequential.

## Group notes into patterns

Read all notes, then propose up to eight supported patterns, including none. A pattern is an observable behavior, not a cause:

- **Definition:** one or two sentences a reader could apply to a new session with a yes or no answer.
- **Members:** the session IDs whose notes show it, with node IDs.
- **Counterexample:** a session that looks similar but does not show it, and why.
- **Proxy:** a countable signal over the full scope, if one exists (for example a tool's error count).

Merge notes that describe the same behavior in different words. Keep a pattern that appears once only when its impact is severe, and label it as a single observation. Include one notably good behavior when the notes support it; users act on what works too.

If no useful patterns remain after grouping or checking, report what scope was read and any coverage gaps, then finish without card validation or write calls. A run with no useful patterns is a complete outcome.

For surviving patterns, write `patterns.json` in the format the tally script expects; see [subagent-briefs.md](subagent-briefs.md).

## Deep waves

Run these after grouping. Each wave reads condensed transcripts from disk and writes JSON lines to disk.

1. **Checker wave.** One checker per pattern. It did not write the pattern, so it judges it more fairly. It reads the members and the counterexample, then tries to refute the pattern: members that do not fit, a definition too vague to apply, or a simpler explanation. Narrow or drop patterns it refutes, and record what changed.
2. **Measurement wave.** Measure every surviving pattern with Jev over the whole scope when available (see [Measure with Jev](#measure-with-jev)); otherwise use measurement subagents on a sample. For subagents, draw a fresh random sample of 100 to 200 sessions that were not read yet, from the same saved scope pages: `python3 scripts/pick_sample.py RUN/scope/*.json --targeted 0 --random N --exclude RUN/sample.json --out RUN/measure/sample.json --picks-out RUN/measure/picked.txt`. The rate then describes the sessions not already read, which keeps the sessions that defined each pattern from confirming it. Export and condense them into `RUN/measure/`. Measurement subagents judge each session against every surviving definition: `yes`, `no`, or `unclear`. When a pattern has an exact proxy, count the proxy over the full scope instead and skip judging it.
3. **First-failure wave.** For each failed or pattern-member session, find the node where things first went wrong and the last node that went right. Use node IDs from the transcript. These feed `step_strip`, `failure_matrix`, and `evidence` artifacts, and support `kitaru_failure_matrix` comparisons.

Keep checker and measurement subagents separate from the readers that found the pattern where the host allows it.

## Measure with Jev

Jev, TypeSafe's System One model, answers a fixed question about a session with a probability, fast and cheaply. It cannot discover patterns, because it only answers what it is asked; readers discover, Jev measures. Use it in Deep when the user has TypeSafe access, the `kitaru-typesafe-evaluator` package is available to a worker, and the user agrees to send session content to TypeSafe. Otherwise use measurement subagents.

1. **Write one question per pattern.** Turn each surviving definition, and each rule in `rules.json` worth measuring, into a Noul question named `insights.PATTERN_ID`: does this session show the behavior? Put the boundary, exceptions, and the counterexample's distinction in `instructions`. Leave `pass_when` unset, so results stay descriptive probabilities rather than pass or fail verdicts.
2. **Check agreement first.** Run the questions on the sessions already read. Compare Jev with the reader-based members using the tally's agreement table. Agreement shows two models are consistent, not that either is right. Revise a question whose disagreements reveal a vague definition, and drop one that stays inconsistent.
3. **Run over the whole scope.** Evaluate every pinned session with the frozen questions; [kitaru-operations.md](kitaru-operations.md#measure-with-the-typesafe-evaluator) gives the command. All questions about one session share one request, so cost scales with total session size, not with the number of patterns. TypeSafe listed Jev at $0.042 per million input tokens, with output free, in October 2026; check current pricing before quoting a cost.
4. **Convert and tally.** `scripts/evaluations_to_judgments.py` turns the evaluation rows into judgment lines: `yes` when p(yes) is at least 0.8, `no` when at most 0.2, `unclear` between, and `unavailable` when the session exceeded Jev's input limit. Tally them as a measurement over the whole scope.

Jev sees the session through the evaluator's `outcome` or `full` view, not the condensed transcript. Choose the smallest view holding the evidence a question needs, and check a few `yes` answers against their transcripts. A Jev rate has no sampling error when every session is judged, but it still carries model error; say so on the card.

## Tally and state confidence

Run `scripts/tally_notes.py`:

```bash
python3 scripts/tally_notes.py --sample RUN/sample.json --patterns RUN/patterns.json --notes RUN/notes --out RUN/tally.json
```

For Deep, add `--measure-sample RUN/measure/sample.json --judgments RUN/measure/judgments`. For a Jev measurement over the whole scope, pass the main `RUN/sample.json`'s scope as the measurement sample by drawing it with `pick_sample.py RUN/scope/*.json --targeted 0 --random POPULATION_COUNT --out RUN/measure/sample.json`, and add `--by-version RUN/scope` for per-version rates. For each pattern it reports members among targeted picks, members among the random slice, and, for Deep, `yes` judgments over the measurement sample. It computes a 95% Wilson interval only for measurement judgments, where every session was judged against the final definition. It rejects a measurement sample drawn from a different scope.

Phrase confidence from what was measured:

- every session in scope read (`census`): "noticed in 3 of the 10 sessions in scope", with no range, because nothing was sampled; readers record what they notice, so a judged measurement, when one exists, replaces this count;
- exact proxy count: "31 of 400 sessions (8%) had `lookup_order` fail twice in a row";
- Deep measurement on a sample: "about 18% of sessions (95% interval 13 to 25%, from 150 random sessions)";
- Jev over every session: "Jev judged 72 of 400 sessions yes, 310 no, and 18 unclear", with no range, plus the agreement result and a note that model error remains;
- Standard random slice: "noticed in 4 of 15 randomly picked sessions", a floor rather than a rate, because readers note what they see instead of judging every session against the final definition;
- targeted picks only: "seen in 9 of 25 sessions picked for failures or extremes; not a rate".

Report `unclear` judgments separately; never fold them into `yes` or `no`.

## Explain with code

When the context brief exists, read the code behind the strongest patterns: the prompt section, tool implementation, or routing rule involved. Add at most one likely cause per finding as a `text` artifact with `style: "hypothesis"`, `file_path`, and `revision`. Do not claim a cause from traces alone.

For each pattern that becomes a finding, also say why it happens as far as the evidence goes. Start from the members' reader notes: `first_failure.before` records what the agent saw just before it went wrong (an empty result, an error, a misread tool output, an ambiguous request). When the same trigger recurs across members, state it as the observed trigger. When the code then explains why the agent reacts that way, add it as the hypothesis artifact below. A finding that can only say *that* something happens, about a behavior the user already monitors, is not news.

## What a good finding says

Choose which candidates become findings with the ranking rule in [insight-lenses.md](insight-lenses.md#choose-which-findings-to-include). A good finding lets someone act without opening the run folder:

- a title naming the behavior, not the metric ("Refunds skip the policy check when the order was edited");
- a plain-text `summary` sentence and a concise `body` stating what happens, what triggers it, how common it is (phrased per the confidence rules above), and what it costs;
- the right typed lead artifact from [presentation.md](presentation.md#choose-the-right-chart) (for example `rate`, `step_strip`, `tool_cycle`, `categorical`, `comparison`, `time_series`, `binned`, or `table`), respecting all 11 chart limits;
- concrete sessions in an `evidence` artifact (with a passing counterexample when one exists), plus optional `step_story` or `session_comparison` when showing the exact flow makes the failure obvious;
- a `text` (`style: "hypothesis"`) artifact with `file_path` and `revision` when code supports a likely cause;
- `check_first`, an `action` handoff prompt for `kitaru-investigation`, and 2–3 follow-up `suggested_questions`.

## Compare with earlier runs

When an earlier `kitaru-insights` run covered the same or an overlapping scope, match patterns by definition, not by name. Set `change_status` (`new`, `recurring`, `narrowed`, or `resolved`) on each finding and say so in the report. A pattern absent from a later Standard sample is not proven fixed; only a measured rate supports that.

## Compare agent versions

Every session records its `agent_version_id`. When the scope spans versions, compare them: `scope_counts.py` breaks the cheap counts down per version, and `tally_notes.py --by-version RUN/scope` does the same for measured patterns. A pattern that appears or grows after a version change is a strong finding, because it points at a specific release; visualize 2 versions with `comparison` (`side_by_side`, `slopegraph`, or `dumbbell`) and 3–12 versions with `time_series` (`ordered_columns`). Name each version's session count, and treat a version with few sessions as too small to compare.

## Compare time windows

Use windows when the user asks what changed recently ("this week against last week"), or when the scope spans enough time that a trend matters. Pin one scope covering every window, then split it by session start time; never pin each window separately with a moving "last 7 days" selector.

1. Choose consecutive windows with explicit timezone-aware bounds, in time order: `--window last=2026-11-02T00:00:00Z/2026-11-09T00:00:00Z --window this=2026-11-09T00:00:00Z/2026-11-16T00:00:00Z`. The start is inclusive and the end exclusive.
2. Run `scope_counts.py` with the windows. Its `window_changes` compares each window with the one before: failure share (flagged when the two 95% ranges do not overlap), median tool calls, model calls, and duration, and mean cost (flagged when one moves by at least 1.5 times). Nothing is flagged when either window has fewer than 20 sessions.
3. Run `tool_stats.py` with the same windows over the same export for per-tool changes. Treat a per-tool change from a sample as a lead to read, not a measured change.
4. For whole-scope analyzer cards per window, run Quick once per window ([kitaru-operations.md](kitaru-operations.md#run-quick-analysis)).
5. Read from both windows. The default sample draws from the whole pinned scope, so it already covers both; when grouping notes, compare members by the window their session started in, and treat the split as examples rather than a rate.

A flagged change becomes a card when it matters for the agent's purpose. Say what moved, by how much, between which dates, with each window's session count, and what the readers found behind it. Check whether the agent version changed between windows: when it did, the version comparison usually explains the change better than the calendar.

## Experiment-run comparisons

When the scope is one Kitaru experiment run (`experiment_run_id`), analyze the paired baseline-versus-candidate comparison rather than treating the replayed sessions as an ordinary unlinked pool:

1. **Pull the pinned run evidence first.** Read `kitaru experiment run get RUN_UUID --aggregate` (CLI or SDK; MCP run reads omit aggregates) and page through `kitaru replay list --filter '{"field":"experiment_run_id","op":"eq","value":"RUN_UUID"}'` so every case's `baseline_session_id`, `result_session_id`, `status`, and `error` are accounted for.
2. **Pair baseline and result sessions when reading.** Export and read both sides of each replay pair (for small cohorts up to the Standard budget, read every pair as a `census` with no sampling interval; for larger runs, sample paired replays with a recorded seed). Group notes around what actually changed between baseline and candidate: cases that improved, cases that regressed, trade-offs across evaluators, and any new failure mode introduced by the change.
3. **Keep `kitaru-replay-experiment` denominator and claim rules.** Keep failed, canceled, and missing replays outside quality denominators, report raw counts beside every rate, record missing restored state and any candidate run-spec drift in `coverage.caveats`, and never turn directional experiment evidence into a winner, statistical-significance, or deployment verdict.
4. **Link at write time, not through Quick.** Quick mode (`kitaru session analyze`) does not attach `experiment_run_id` to its analyzer insights. Use Standard or Deep and publish with `--experiment-run RUN_UUID` (CLI) or `experiment_run_id` (MCP `kitaru_review_manage`), omitting `source_provider`.
