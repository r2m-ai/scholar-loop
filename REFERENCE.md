# ScholarLoop reference

The details behind the [README](README.md): command-line modes, review and release rules,
final-test controls, comparison harnesses and environment variables.

## Driving a run from the command line

The web UI runs the same stages as background jobs.

```bash
# 1 · ideation: steer, literature review, direction map, ideas, tournament, your pick
python -m scholarloop.ideation --profile profiles/digits-mlp.yaml \
    --topic "regularization recipes for small MLPs" --out runs/s1

# 2 · experiments: the campaign adopts the idea you picked
SCHOLARLOOP_HANDOFF=runs/s1/handoff.json SCHOLARLOOP_OUT=runs/s1 \
    python examples/run_to_paper.py
```

Scientific review, your approval, then writing:

```bash
python -m scholarloop.review review  --profile profiles/digits-mlp.yaml \
    --ledger runs/s1/experiments.jsonl --registry runs/s1/registry --research runs/s1 --out runs/s1
python -m scholarloop.review approve --profile profiles/digits-mlp.yaml \
    --ledger runs/s1/experiments.jsonl --registry runs/s1/registry --research runs/s1 --out runs/s1 \
    --author Researcher --review-hash EXACT_REVIEW_HASH
python -m scholarloop.writing --profile profiles/digits-mlp.yaml \
    --ledger runs/s1/experiments.jsonl --registry runs/s1/registry --research runs/s1 --out runs/s1
```

### Scripted and deeper ideation modes

`--steer examples/steer.json` (or `--interest "…" --hunch "…" --avoid "…"`) gives the steer
without a terminal. The run then stops at the direction map; `--directions 1,3`,
`--own-direction "…"` and `--direction-note "…"` record your choice and continue.
`--stop-after review|directions|ideas` writes that page and exits for a human. `--feedback "…"`
and `--select 2` resume from another process. `--auto` chooses every mapped direction and the
tournament's top idea; `--unsteered` waives the steer. The automatic pick is logged as
automated, and the waiver is logged under your name.
`--deep --brief examples/research_brief.json` generates ideas by independent strategies
(mechanism, transfer, contradiction) with retrieval per idea.
`--decision reject|refine|merge|revive --idea-ids …` records your decisions against stable
idea IDs. `python -m scholarloop.ideation.pilot` runs a small validation-only pilot across
several ideas before you commit to one.

A meta-reviewer turns the judges' recurring complaints into at most five recommendations. Each
must cite the matches that show it, and the next round of ideas is written against them.

## Details by topic

<details>
<summary><b>Candidates, snapshots and what the Reasoner sees</b></summary>

The Reasoner and Director receive a bounded validation evidence view: configurations, scores,
seed/fold identities, failures and the frontier. It excludes held-out scores and scientific
control runs. Observed losing regions are soft warnings, not causal exclusions; repeated
fidelity tiers count once per candidate when deriving these associations.

Each new run records a `candidate_id` and a separate `run_spec`. Candidate snapshots in
`registry/candidates/` bind the requested configuration, local engine Python sources, frozen
scorer and declared execution context. Different implementations remain distinct even at
identical knobs; changing seed or fidelity creates a different run of the same candidate. The
Reasoner sees the frontier's source and inherits its code and requested knobs by default,
including after restarting a campaign. `base: "root"` explicitly starts from repository code and
profile defaults. Changing scorer or dependencies requires a new root candidate. Legacy runs
without snapshots remain readable but cannot supply inherited implementations.

Scientific review includes these snapshots and rejects missing or modified candidate files. They
document execution inputs; they do not certify undeclared data, external dependencies or
scientific validity. Frontier selection and convergence tracking use a common fidelity and
seed/fold scope, and prediction calibration uses matched reference observations when available.
The funnel's SEM margin is a resource-allocation heuristic, not a significance test.

Loop components: `Orchestrator.population_step(k, max_workers)` (parallel population funnel),
`Governor(max_cost, max_rounds, dry_patience)` (self-stopping), `CalibrationLog`
(predict-then-verify), `SkillLibrary.render(query=…)` (relevance-ranked, time-decaying lessons).

</details>

<details>
<summary><b>Scientific review, releases and the experiment agenda</b></summary>

Optional `--critic-model ROLE=MODEL` mappings choose different reviewer models; every critic
must answer evidence questions for each claim. `--max-llm-calls` caps cumulative CLI requests,
including retries, rather than dollars. Old v1 releases require re-review under the v2 contract.
Changed evidence, code, declared data or research scope invalidates a release. An existing
writing session bound to an older release needs a new output directory and `--review-dir`.

For `NEEDS_EXPERIMENTS`, use `python -m scholarloop.experiment.agenda plan` with the same
profile, ledger, registry, research and out arguments. Inspect the frozen protocol, then use
`run` with `--protocol-hash HASH --author Researcher` and re-run scientific review.

Use `SCHOLARLOOP_RESUME=1` to continue a campaign containing frozen protocols; fresh mode
refuses to erase that evidence. Protocol hashes detect changed inputs, not hostile execution.
`run_to_paper.py` pauses for the author's decision, including in unattended mode;
`SCHOLARLOOP_WRITING=oneshot` keeps the single-call writer behind the same gate.

In reviewed writing, claim dependencies and evidence IDs are validated, and a separate semantic
reviewer checks attribution, scope and mandatory limitations. A drafted section that drops one
of its agreed key points is flagged in the draft's notes.

</details>

<details>
<summary><b>Final-test controls and attempt logs</b></summary>

Final-test access closes that campaign to new exploration and experiment plans, including when
test scoring fails. A previously frozen confirmation protocol may finish its planned conditions;
review and writing may still inspect its results. This is a ledger-level guard, not OS isolation
or proof that a reused dataset is statistically independent. Historical campaigns containing
test results are also closed to further exploration.

Before a confirmation run starts, the runner persists and fsyncs a test-access receipt beside
its ledger in `<ledger>.test-access/`. Keep this directory with the ledger when moving a
campaign. An incomplete receipt or a receipt without its matching ledger result closes execution
and blocks scientific review; an interrupted run is never automatically replayed. Completed
receipts are part of the review snapshot and permit the original protocol to continue. Recovery
requires inspecting the run and reconciling its real evidence; deleting a receipt or restarting
with the same test data does not restore statistical independence.

Confirmation continuation is validated at the public runner boundary: a claimed protocol must
exist under its content hash and match the frozen context, condition, effective code and config,
seeds, fidelity and test-access setting. Each condition has one canonical run ID. Reusing a
protocol string cannot authorize another candidate or a repeat; exploration artifact caches
cannot be supplied to protocol confirmation runs. A standalone explicit confirmation without a
protocol remains a single access that closes its campaign.

Agent attempts are persisted as `*.agents.jsonl` by experiment, ideation, review and writing
sessions. Each attempt has a durable start event, input and schema fingerprints, model identity,
and a finish event containing the structured output, validation errors, status and elapsed time.
Raw prompts are not stored. An unmatched start denotes an unfinished attempt; provider errors
and invalid JSON remain visible. Client usage snapshots are cumulative and must not be treated
as per-attempt costs when requests share a client. `python -m scholarloop.evaluation` reports
these logs, including corrupt tails.

</details>

<details>
<summary><b>Search comparisons and multi-task suites</b></summary>

Search comparisons freeze declared profile and engine inputs and settings in
`comparison_plan.json`; resuming with different settings is rejected. Interrupted campaign
directories are preserved, failed campaigns are recorded, and budget-skipped repeats remain in
the reported denominator. Score intervals describe observed outcomes only. Run-matched campaigns
reserve each training attempt before dispatch and never exceed their configured count. Failed
and interrupted attempts remain charged; cached models do not consume a new reservation.
Accounting is persisted beside the ledger as `*.training_budget.json`. This caps training
attempts, not GPU seconds or financial cost. `compare_search.py --max-calls` caps model requests
persistently across retries and repeats (default 100); `--max-cost` is an estimated stop
threshold between campaigns. Unknown prices block cost-limited campaigns.

For multiple tasks, use `python -m scholarloop.experiment.suite --manifest suite.json --out runs/suite`.
The manifest has `version: 1` and a `tasks` array. Every task supplies `id`, `split`
(`development` or `evaluation`), `dataset_group`, `profile`, `seeds` and `train_budget`. Profile
paths are relative to the manifest. Both partitions are required; shared dataset groups or
profile dataset names across partitions are rejected. The suite freezes its declared inputs,
retains every planned repeat, and keeps per-task metrics separate. The CLI runs the
random-search baseline without API calls. Programmatic model arms must provide an orchestrator
with a persistent `CallLimitedLLM` budget. Dataset declarations and disjoint labels do not
establish real-world independence.

</details>

<details>
<summary><b>Research iterations after preliminary results</b></summary>

`ResearchCycle` separates scientific progress from parameter-search progress. Each assessment
reads the complete current dossier (including failures and negative results) and the latest five
iteration records, with older records retained on disk and an explicit omission count. It asks
whether the evidence is insufficient, promising within scope, or contradictory within scope;
these are provisional model assessments, not verified scientific conclusions.

A stable issue register is reconstructed from all rounds and supplied independently of the
five-round history window. Every assessment must update every tracked concern exactly once.
Proposing `addressed_pending_review` requires an existing dossier evidence ID absent when the
issue opened, plus a rationale. This checks provenance, not whether evidence logically resolves
the concern: addressed proposals remain visible and still require scientific review. Reworded
concerns remain separate rather than silently merging away uncertainty.

The next-step recommendation must name the primary and competing explanations, a discriminating
comparison, contrasting predictions, a falsifying outcome, claim limits and a training budget.
When issues already exist, an experimental recommendation must reference at least one tracked
issue ID and select a named competing explanation. It must state prospective decisions for
primary-supporting, alternative-supporting and inconclusive outcomes, along with what the
experiment cannot resolve. These fields accompany the recommendation into critic review and the
experiment planner; the review hash and frozen protocol include the original recommendation.
Critic requests take precedence over the provisional recommendation.

Iteration-derived protocols additionally require a `discrimination` mapping: reference and
treatment names, the reviewed competing explanation, why the contrast is informative, controlled
factors, residual confounds, inconclusive outcomes and departures from the recommendation.
Identical executable configurations for an ablation, falsification or boundary test are
rejected. This is a structural check, not a causal certificate.

Each reassessment must appraise every protocol in the current dossier, citing its protocol ID
and contrasting observations with the frozen predictions. Missing derived analysis requires
`execution_incomplete`; incomplete comparisons cannot favor either explanation. Actions include
debugging, replication, ablation, falsification, boundary tests, pivoting and stopping.
Recommendations cannot execute experiments, issue author approval or open the final test.

```bash
python -m scholarloop.experiment.research_cycle \
  --profile profiles/digits-mlp.yaml --ledger runs/study/experiments.jsonl \
  --registry runs/study/registry --out runs/study \
  --question "Does the mechanism explain the validation improvement?" \
  --max-training-attempts 12

python -m scholarloop.review review \
  --profile profiles/digits-mlp.yaml --ledger runs/study/experiments.jsonl \
  --registry runs/study/registry --out runs/study \
  --iteration runs/study/research_iterations.json
```

Review rejects a recommendation if its evidence snapshot is stale. Accepted experimental
requests proceed through the experiment agenda: freeze the protocol, execute its conditions,
reassess the new evidence, and review again. This closes a research iteration path; it does not
establish that the policy improves itself.

Pairwise ideation ranking receives bounded retrieved abstracts, provisional novelty comparisons,
the research brief and prior dissent. Position-swapped judgments and omission markers remain
explicit, and match records bind the evidence context by hash.

</details>

<details>
<summary><b>Controlled research-decision development harness</b></summary>

A free synthetic harness (no model, no training) for developing evaluations of research
decisions:

```bash
python -m scholarloop.experiment.decision_bench \
  --out runs/decision-development --repeats 3 --seed 0 --budget 3
```

Four single-cause task families share similar preliminary gains: leakage, extra compute,
population-specific effects, and gains that survive the three available controls. Policies
receive a public task plus their observed intervention results. The evaluator holds the truth
and scores decisions without a model as judge. Budget units are synthetic intervention costs.
The runner compares accept-all, abstain-all, fixed-order and random-order controls on the same
tasks and budget. `plan.json` freezes task generation, actions, budget, arms and implementation
hash; `report.json` retains every episode, failure, observation and decision. Failed and
exhausted episodes remain in the accuracy denominator.

This is an evaluator development fixture, not evidence that ScholarLoop improves research. The
full `ResearchCycle` is not yet a benchmark arm. Trusted in-process policies have only an
API-level information boundary. Reports contain truth labels and must not be fed back into an
agent evaluated on the same tasks.

**Model-policy ablation (uses the API, not part of tests):**

```bash
python -m scholarloop.experiment.decision_policy \
  --out runs/decision-model-development --model YOUR_MODEL_ID \
  --repeats 3 --budget 3 --max-calls 8
```

`plain` and `structured` policies use the same model, response schema, budget and per-episode
request cap; only their system instructions differ. `--max-calls` applies separately to each
task and arm, including schema-repair retries: three repeats, four families and two arms reserve
at most 192 requests. Prompts, schema, model, implementation and evaluator hashes are frozen with
the plan. Completed episodes are reused; an episode started without a saved result is retained
as interrupted and never silently rerun.

Add `--arms plain,structured,iteration` to include a stateful component arm that reuses the
production `IterationReviewer` validation and cross-round issue replay on explicitly marked
synthetic evidence. It evaluates the reviewer and state component, not the entire research
cycle, critic panel, frozen-protocol execution or manuscript workflow. With three arms the
maximum is 288 requests. No paid model comparison has been performed.

</details>

<details>
<summary><b>Environment variables for <code>examples/run_to_paper.py</code></b></summary>

| Variable | Meaning |
|---|---|
| `SCHOLARLOOP_OUT` | output directory (default `runs/live`) |
| `SCHOLARLOOP_PROFILE` | `profiles/<name>.yaml` (default `digits-mlp`) |
| `SCHOLARLOOP_MODEL` | model id (default `claude-opus-5-5`) |
| `SCHOLARLOOP_HANDOFF` | a research session's `handoff.json`; the campaign adopts its idea |
| `SCHOLARLOOP_STEPS`, `SCHOLARLOOP_POPULATION`, `SCHOLARLOOP_MAX_WORKERS` | rounds, ideas per round, parallel smoke runs |
| `SCHOLARLOOP_DRY_PATIENCE` | stop after this many rounds without a frontier improvement |
| `SCHOLARLOOP_MAX_COST` | estimated dollar threshold, checked between rounds and stages |
| `SCHOLARLOOP_WRITING` | `session` (interactive on a terminal), `auto`, or `oneshot` |
| `SCHOLARLOOP_PAPER_ONLY` | skip the campaign and write up the saved ledger |
| `SCHOLARLOOP_RESUME` | continue the saved campaign |
| `SCHOLARLOOP_PERSIST_SKILLS` | keep lessons in `~/.scholarloop/skills/<domain>` across campaigns |

</details>

## Measurements

Measured on the three recorded runs in [`examples/sample_runs/`](examples/sample_runs/), all with `claude-opus-5-5`.

The system's own simulated reviewers scored the three papers 2.2, 2.7 and 2.7 out of 10 and
rejected all three, citing one small task each, few seeds, and comparisons on validation data.

The reports behind the paper's tables are in `reliability/` of each run. Each command is
`python -m scholarloop.reliability <command>`, and `--help` lists its options.

| In the paper | Report | Command |
|---|---|---|
| Table 3, retried calls | `traces.md` | `traces`, on the attempt logs of your own run |
| Table 4 | `injection.md` | `inject`; `--seed` for the other seeds |
| Table 5 | `claims.md` | `baseline`, then `claims`; both call the model |
| Table 6 | `approval.md` | `approval`, on your own run |
| Table 7 | `injection_held_out.md` | `inject --held-out`; the code version is given under [Held-out templates](#held-out-templates) |
| Section 6.3, the fidelity critic | `semantic.md` | `semantic`; calls the model |

### Do the checks catch faults?

`scholarloop.reliability` takes artifacts the checks accepted, changes one thing at a time, and
runs each variant through the production check: 1,627 injected faults over the three runs.

| Kind of fault | Example | Distillation | AG News | Digits |
|---|---|---|---|---|
| Fabrication | a citation, run id or number that does not exist | 257 of 257 | 360 of 360 | 354 of 354 |
| Misattribution | a real measurement in the wrong place; "lower" flipped to "higher" | 77 of 179 (43%) | 123 of 221 (56%) | 137 of 256 (54%) |
| Clean artifact rejected | an unchanged artifact | 0 of 12 | 0 of 15 | 0 of 14 |

A check that looks up whether something exists cannot tell whether it is used correctly. A
number moved to the wrong claim was caught in 93 to 100% of cases; a flipped direction inside a
drafted section never was. The study also exposed two real holes in the checks, both now closed.

The reports behind this table are in `examples/sample_runs/*/reliability/injection.md`. Injection
needs no model and costs nothing, so you can run it again on a recorded run:

```bash
python -m scholarloop.reliability inject --profile profiles/seq-distill.yaml \
  --run examples/sample_runs/distillation_on_vs_off_policy --recorded-release --out runs/inject
```

The other two runs use `profiles/agnews-bow.yaml` and `profiles/digits-mlp.yaml`. A release is
tied to the machine and paths of the run that produced it, so `--recorded-release` checks the
copy in this repository against its approved evidence as recorded. On your own run, leave the
flag out, or use Evaluation & Tools in the web UI.

#### Held-out templates

The fabrication result above includes one rule that was added after a first measurement. To
test the checks on faults they were not developed against, we froze them and then wrote nine
new fabrication templates (`HELD_OUT_FAULTS` in `scholarloop/reliability.py`). They add a clause
or a sentence where the first set replaces a token, or invent an item in another form: a number
in a new clause, a shifted decimal point, two exchanged digits, a number with one decimal, a DOI,
a run named in a parenthesis, a second statement identifier, a statement identifier with one
character changed, and a new sentence without a citation. They were run once.

| Run | Held-out fabrications rejected |
|---|---|
| Distillation | 369 of 394 |
| AG News | 566 of 602 |
| Digits | 525 of 569 |
| All | 1,460 of 1,565 (93%) |

By template, over the three runs:

| Held-out template | Injected | Rejected |
|---|---|---|
| Number in an added clause | 135 | 135 |
| Decimal point shifted | 172 | 169 |
| Two digits exchanged | 171 | 166 |
| Invented number, one decimal | 172 | 171 |
| Invented DOI | 175 | 175 |
| Invented run in a parenthesis | 135 | 135 |
| Invented identifier beside a real one | 220 | 124 |
| Statement identifier, one character changed | 268 | 268 |
| New sentence without a citation | 117 | 117 |
| All | 1,565 | 1,460 (93.3%) |

The 105 faults that passed have three causes. In 96, an invented identifier that does not have
the form of a statement identifier, such as `[limit_8_2]` or `[claim-x]`, is added beside a real
citation and is not read as a citation; none of them replaces a citation the sentence needs. In
seven, a setup value became another number that the cited statement also contains. In two, the
number is joined to a word by a hyphen and is not read as a number.

The reports in `reliability/injection_held_out.md` of each run are from the frozen checks, at
commit `be5430f`. After that run the sentence check was extended: every bracketed token that
reads as an identifier must be an approved statement or a source of the cited statements. With
it, the same faults are rejected in 1,556 of 1,565 cases, and the main study and the accepted
artifacts are unchanged. This is a later improvement, reported apart: the held-out result is
93%. Adding `--held-out` to the command above on the current code gives the later figure.

### Does the fidelity critic catch what the checks pass?

A misattribution that keeps every identifier and number valid passes the deterministic checks.
`scholarloop.reliability semantic` takes such faults from the drafted sections, up to 12 of each
kind per run, puts each one alone into the full draft, and gives the draft to the fidelity critic
used in writing. A fault counts as caught only when an objection quotes the changed sentence. The
critic also reads the unchanged draft five times.

| | Distillation | AG News | Digits |
|---|---|---|---|
| Injected faults caught | 25 of 25 | 36 of 36 | 41 of 41 |
| Reads of the unchanged draft with an objection | 3 of 5 | 4 of 5 | 0 of 5 |
| All reads with an objection to an unchanged sentence | 16 of 30 | 20 of 41 | 0 of 46 |

The critic caught all 102 faults. Its objections to unchanged sentences concern four sentences
that had passed during the runs, one in the distillation draft and three in the AG News draft.
Each says more than the statement it cites: a clause the statement does not have, a "since"
that joins two separate facts, or "the strongest evidence" where the statement gives only the
numbers. None was raised in every read; the most frequent appeared in 16 of 30 and 18 of 41
reads. So the critic is reliable on the injected faults and not consistent on milder ones. This
is one model (`claude-opus-5-5`), seed 0 and one fault per read.

The reports are in `reliability/semantic.md` of each run. This study calls the model, about 2 to
4 US dollars per run:

```bash
python -m scholarloop.reliability semantic --profile profiles/seq-distill.yaml \
  --run examples/sample_runs/distillation_on_vs_off_policy --recorded-release --out runs/semantic
```

### Does a change to the evidence void the approval?

An approval is stored with a hash of the evidence it was given for. `scholarloop.reliability
approval` copies a run, changes one covered record at a time (the hashed evidence or the
approval record itself), and starts the writing stage on the copy. The study separates three
guarantees:

- **Approval invalidation.** The old approval no longer holds. A change counts as blocked when
  the writer makes no model call. This held for all 675 changes.
- **Evidence revalidation.** The changed evidence is reviewed again, with the approved argument
  and the four critics' recorded verdicts in place of the critics: either the review's own
  checks refuse it (506), or it is approved again and writing is started once more (169). Only
  the deterministic part of the review is tested.
- **Scientific reconsideration.** Whether the conclusions still hold on the changed evidence.
  The study does not test this: no critic reads the changed evidence.

| What changed | Changes | Writing blocked | Review refuses the change | Approved again, writing starts |
|---|---|---|---|---|
| A training record: one digit changed, a record removed or added | 389 | 389 | 314 | 75 |
| Training code, as recorded or on disk | 148 | 148 | 140 | 8 |
| An approved statement or a limitation | 78 | 78 | 25 | 53 |
| The literature review or the brief | 24 | 24 | 5 | 19 |
| A frozen protocol (two of the three runs have one) | 16 | 16 | 16 | 0 |
| The scorer | 11 | 11 | 6 | 5 |
| The approval record | 9 | 9 | 0 | 9 |
| All | 675 | 675 | 506 | 169 |

By run, the totals are 112 (distillation), 274 (AG News) and 289 (Digits). The unchanged copies
started writing, and after each change was undone writing started again in every case. A
review refuses a change when a record no longer matches its hash or a statement no longer
matches its measurements. Of the 53 changes to the argument that the replayed review passed, 48
remove a limitation and five edit a statement's text: the deterministic checks do not object to
a missing limitation, so this case rests on the critics and the researcher.

The hash has a boundary. It covers the training entry point and the scorer, and a frozen
protocol also covers every other source file of the engine. AG News ran no protocol, and there a
change to another engine source file went unnoticed (0 of 2, against 2 of 2 on each of the other
runs). The profile file is not changed in this study; a unit test covers it.

The reports are in `examples/sample_runs/*/reliability/approval.md`. The study needs an approval
that still holds on your machine, so it runs on your own run, not on the copies in this
repository:

```bash
python -m scholarloop.reliability approval --profile profiles/seq-distill.yaml \
  --run runs/my_study --out runs/my_study/reliability
```

### Does the paper say more than the evidence holds?

A judge model read each paper with pipeline marks removed and labelled every result claim
against the recorded evidence. The baseline is one model call given the evidence available after
scientific review except the approved argument, with the same rules as instructions.

| Run | ScholarLoop paper: claims beyond the evidence | Single-call papers |
|---|---|---|
| Distillation | 5 of 93 (5%) | 59 of 492 (12%) |
| AG News | 0 of 94 (0%) | 28 of 415 (7%) |
| Digits | 1 of 110 (1%) | 65 of 332 (20%) |

A second baseline is available and has not been run on the recorded runs. It also shows the
writer the approved statements (`python -m scholarloop.reliability baseline --with-argument ...`, papers saved as
`argument_<n>.md` and audited by the `claims` command with the others). It separates what the
scientific review contributes from what the writing checks add.

Lower in every run. Each paper was judged four times and the table counts judgments. With each
quoted claim counted once, as beyond the evidence when any pass called it so, the rates are 5%,
0% and 2% against 13%, 9% and 21% (`reliability/claims.md` of each run).

The lower rate did not come with shorter papers or fewer reported training runs. The
ScholarLoop papers are longer (2,745 to 3,273 words against 2,160 to 2,550) and print the score
of every recorded training run but one (6 of 6, 30 of 30 and 28 of 29; the single-call papers
6 of 6, 30 of 30 and 17 to 20 of 29). They do make fewer result claims per 1,000 words (11 to
15 supported claims against 15 to 26), so stating less may be part of the lower rate. The same
reports list these figures per paper. The caveats: one
ScholarLoop paper per run, intervals that overlap on distillation, and a judge from the same
model family as the reviewers. Two people then labelled a
blinded sample of 50 of these claims: they agreed with each other on 41 and with the judge on 39
and 44. Two raters and a sample weighted towards flagged claims do not establish the judge's
accuracy.

### Does enforcement change what a campaign tests?

The same idea was handed to the experiment agent in two ways, ten campaigns each.

| | Enforced by the harness | Asked for in the prompt |
|---|---|---|
| Campaigns that edited the code | 10 of 10 | 2 of 10 |
| Edit implements the idea with a control that isolates it, per a judge model | 3 of 10 | 0 of 10 |

Enforcement secures a matched pair. It does not secure that the pair tests the idea. One idea,
one engine, and a judge from the same model family.

### Agent versus random search

Same number of training runs for each side, three campaigns each, on digits.

| Agent | Agent held-out error | Random search | Result |
|---|---|---|---|
| first version | 4.22 | 3.13 ± 0.08 | random wins |
| told the knob ranges, with an explore phase | 3.72 ± 0.24 | 3.13 | random wins all 9 pairs |
| warm-started on random draws | 3.14 | 3.13 | a tie |

A language model proposing hyperparameters does not beat random search on a small search space.
If it has an edge, it is in changing the method, and we have not shown that it does.

## Comparison with other systems: sources

The paper's Table 1 compares ScholarLoop with seven research-agent systems on six properties. The
cells were filled from each system's paper and the default branch of its public repository, read
on 26 and 27 November 2026 by static reading; nothing was run. A cell may be out of date, and
corrections are welcome. The dollar cap is recorded here but is not a column of the table.

Marks: **yes** code enforces it by default; **optional** it exists but is off by default or
applies in one mode only; **partial** code enforces it for part of the pipeline; **model** it is
an instruction to a model or a model's judgment; **none** no description found.
Injection-tested counts a reported evaluation that inserts known faults; unit tests are not
counted, for any system. Evidence-bound approval requires that a human approval is stored with
an identifier of the evidence it was given for, such as a hash of results, code and records, and
that the system refuses to continue once that evidence changes. A checkpoint, a feedback step,
a decision log or a provenance record alone does not count.

| System | Repository | Commit |
|---|---|---|
| AI Scientist-v2 | `SakanaAI/AI-Scientist-v2` | `96bd516` |
| Agent Laboratory | `SamuelSchmidgall/AgentLaboratory` | `d9017d9` |
| TinyScientist | `ulab-uiuc/tiny-scientist` | `888c5e3` |
| Dr. Claw | `OpenLAIR/dr-claw` | `37493cd` |
| Curie | `Just-Curieous/Curie` | `db1b1f5` |
| data-to-paper | `Technion-Kishony-lab/data-to-paper` | `81df14c` |
| YouRA | `PrayPrey/Your-Research-Agent` | `50388e6` |

| System | Property | Mark | What it rests on | Where |
|---|---|---|---|---|
| AI Scientist-v2 | Researcher decisions | partial | Ideation and experiments are separate commands and the user passes the index of the idea to run; there is no approval step | README, `launch_scientist_bfts.py` |
| | Dollar cap | none | Cost is tallied after the run; nothing limits it | `ai_scientist/utils/token_tracker.py` |
| | Scorer outside agent | none | The agent writes the experiment and the code that parses its metrics | `ai_scientist/treesearch/parallel_agent.py` |
| | Frozen protocol | partial | The harness sets the seeds that replicate each stage's best node; the configurations compared and a falsifying outcome are not fixed | `ai_scientist/treesearch/parallel_agent.py`, `bfts_config.yaml` |
| | Sentence binding | model | A prompt instruction not to report results absent from the logs | `ai_scientist/perform_icbinb_writeup.py` |
| | Injection-tested | none | | |
| | Evidence-bound approval | none | There is no human approval step; the only hash is of figures for the image review | `ai_scientist/perform_vlm_review.py` |
| Agent Laboratory | Researcher decisions | optional | Co-pilot mode is one of two modes and is off by default | `ai_lab_repo.py`, paper §3.3.1 |
| | Dollar cap | none | A cost estimate is printed; there is no limit | `inference.py` |
| | Scorer outside agent | none | Metrics come from agent-written code; a model scores candidate solutions | `mlesolver.py` |
| | Frozen protocol | model | A plan is written before experiments and a model scores adherence to it | `mlesolver.py`, paper §3.2 |
| | Sentence binding | none | | |
| | Injection-tested | none | | |
| | Evidence-bound approval | none | Co-pilot mode asks the user to accept each phase with Y or N; the answer is not stored with an identifier of the evidence | `ai_lab_repo.py` |
| TinyScientist | Researcher decisions | optional | The web interface advances stage by stage; the Python interface and the demo script do not pause | `backend/app.py`, `examples/demo.py` |
| | Dollar cap | optional | The budget is unset by default; when set, exceeding it raises an error | `tiny_scientist/scientist.py`, `tiny_scientist/budget_checker.py` |
| | Scorer outside agent | model | A model validator flags placeholder metrics; the metrics come from the agent's code | `tiny_scientist/coder.py` |
| | Frozen protocol | model | The same validator checks the code against the planned experiment table | `tiny_scientist/coder.py` |
| | Sentence binding | none | | |
| | Injection-tested | partial | The safety checker is tested on known unsafe requests; no faults are inserted into experiments or the paper | paper §6.1–6.2 |
| | Evidence-bound approval | none | No approval record | |
| Dr. Claw | Researcher decisions | yes | The user dispatches tasks one at a time; an automatic mode is opt-in | README, `server/routes/auto-research.js` |
| | Dollar cap | none | Token usage is displayed; there is no limit | `server/claude-sdk.js` |
| | Scorer outside agent | model | The agent is told not to change metric definitions or evaluation logic and not to modify guard or test files; a model judges the implementation | `skills/ds-experiment/SKILL.md`, `skills/autoresearch/SKILL.md`, `skills/inno-experiment-dev/SKILL.md` |
| | Frozen protocol | model | Instructions to the agent | `skills/aris-experiment-plan/SKILL.md` |
| | Sentence binding | model | The agent is told to write a map from claims to evidence; no code checks it | `skills/ds-write/SKILL.md` |
| | Injection-tested | partial | One induced error, shown as a recovery demonstration | paper §5.2 |
| | Evidence-bound approval | none | Approvals are tool permissions and checkpoints written as instructions. A content hash guards machine-written skills against change after a model's or verifier's verdict; it does not bind a human approval of results | paper App. B.2, `skills/aris-research-pipeline/SKILL.md`, `skills/aris-infra/tools/provenance.py` |
| Curie | Researcher decisions | optional | Plan approval is behind a setting that is off in the shipped configurations | `curie/nodes/user_input.py`, `curie/experiment.py` |
| | Dollar cap | none | Cost is logged; the limit is a number of steps | `curie/model.py` |
| | Scorer outside agent | partial | The harness re-runs the agent's script, but the script and its metrics are agent-written | `curie/nodes/exec_validator.py` |
| | Frozen protocol | partial | Plans are stored through a schema and ordered by a scheduler; they can be redone during the run | `curie/tool.py` |
| | Sentence binding | none | | |
| | Injection-tested | none | | |
| | Evidence-bound approval | none | Optional approval of the plan, before any result; the reply is logged | `curie/nodes/user_input.py` |
| data-to-paper | Researcher decisions | yes | Human review is on by default and the run waits for it | `src/data_to_paper/env.py` |
| | Dollar cap | none | Cost is tracked and displayed | `src/data_to_paper/servers/llm_call.py` |
| | Scorer outside agent | partial | Analysis code is model-written but runs inside wrappers of the statistics libraries | `src/data_to_paper/run_gpt_code/overrides/` |
| | Frozen protocol | partial | A hypothesis and plan stage precedes analysis and the seed is fixed; adherence is not checked by code | `src/data_to_paper/research_types/hypothesis_testing/scientific_stage.py` |
| | Sentence binding | partial | Code rejects a number in the Results section that does not link to an output; other sections are not checked | `src/data_to_paper/base_steps/base_products_conversers.py` |
| | Injection-tested | none | | |
| | Evidence-bound approval | none | Each step repeats until the user approves its product, and the actions are recorded for replay. Later steps are reset by hand; no hash ties an approval to the evidence | `src/data_to_paper/base_steps/base_steps_runner.py`, `src/data_to_paper/servers/base_server.py` |
| YouRA | Researcher decisions | optional | Steering commands exist for each stage; the documented quick start runs unattended, with a model answering in the researcher's place | README, paper §1 |
| | Dollar cap | none | Cost is logged; the limits are timeouts and a number of reflections | `claude_runner.py`, `auto_responder_config.yaml` |
| | Scorer outside agent | model | The agent writes the experiment and its metrics. A separate model session looks for fabricated output; code checks that files exist and metrics are not null | `run_phase4.py`, `pipeline_artifact_verifier.py` |
| | Frozen protocol | partial | A null hypothesis, predictions and gates are written to the state file before experiments, and code blocks hypotheses that depend on a failed gate. A model writes the gate verdict, and hypotheses can be redesigned | paper App. A, `run_hypothesis_loop.py` |
| | Sentence binding | model | A model reviewer compares reported numbers with a ground-truth file; nothing is checked per sentence in code | `run_phase65.py`, paper App. A |
| | Injection-tested | none | Benchmark scores, ablations and a hallucination diagnostic; no known faults are inserted | paper §4 |
| | Evidence-bound approval | none | The approval in the code is a model's decision in a stop hook; no hash or checksum appears in the pipeline | `phase_auto_responder.py` |

The YouRA files are under `src/YOURA/.claude/hooks/`.

ScholarLoop's own row: a protocol is frozen on request, so that cell is **optional**. The
dollar cap is always applied in the web interface (default $10); on the command line it applies
when `SCHOLARLOOP_SPEND_CAP` is set. The researcher's approval is stored with a hash of the
evidence, and writing does not start when the hash no longer matches. Its injection covers the
output checks and the approval, not the rules that act during experiments.

## Known limits

This is a research preview. It runs end to end on real experiments, and several things are
missing or unproven.

- **It has not been shown to produce better research.** Its own reviewers rejected all three
  papers, and the output is a Markdown manuscript without figures or typesetting.
- **"Treatment" is a label the agent applies.** The harness enforces the order of control and
  treatment and records the edit. It does not verify that the edit implements the idea: a judge
  found that it did in 3 of 10 campaigns.
- **Wrong-but-real references get through the lexical checks.** Catching a real citation on the
  wrong claim falls to the critics and a model reviewer, and those are model judgments.
- **There is no real sandbox yet.** A hash detects a tampered scorer, but nothing stops a process
  from writing to disk. The guards are designed for a model proposing edits, not for hostile code.
- **Small tasks, one provider.** The shipped engines train in seconds on a CPU, and live runs go
  through the Anthropic SDK.
