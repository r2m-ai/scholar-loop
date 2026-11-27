# Guard reliability: fault injection

Held-out fabrication templates, written after the checks were frozen and run once. Detection of single-site injected faults by the production postchecks. Fabrication faults refer to something absent from the evidence; misattribution faults use real evidence in the wrong place. In legacy mode a lexical check cannot see misattribution. In reviewed mode numbers are bound to the statements a sentence cites, so part of it is visible.

Guard mode: reviewed, against the release as recorded (not re-validated on this machine). Seed 0, at most 8 sites per fault and artifact. Unmodified controls: 0 of 12 accepted artifacts rejected.

## Detection by fault

| tier | fault | detected |
|---|---|---|
| fabrication | coarse_number | 33/33 (100%, 95% CI 90-100) |
| fabrication | inserted_number | 40/40 (100%, 95% CI 91-100) |
| fabrication | invented_doi | 53/53 (100%, 95% CI 93-100) |
| fabrication | invented_run_mention | 40/40 (100%, 95% CI 91-100) |
| fabrication | near_miss_statement_id | 72/72 (100%, 95% CI 95-100) |
| fabrication | new_uncited_sentence | 34/34 (100%, 95% CI 90-100) |
| fabrication | second_invented_statement | 31/56 (55%, 95% CI 42-68) |
| fabrication | shifted_decimal | 33/33 (100%, 95% CI 90-100) |
| fabrication | transposed_digits | 33/33 (100%, 95% CI 90-100) |

| tier | detected |
|---|---|
| fabrication | 369/394 (94%, 95% CI 91-96) |

## Where faults pass, by pipeline stage

| tier | fault | stage | detected |
|---|---|---|---|
| fabrication | coarse_number | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | coarse_number | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | coarse_number | section | 17/17 (100%, 95% CI 82-100) |
| fabrication | inserted_number | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | inserted_number | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | inserted_number | section | 24/24 (100%, 95% CI 86-100) |
| fabrication | invented_doi | ideas | 5/5 (100%, 95% CI 57-100) |
| fabrication | invented_doi | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | lit_review | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | section | 24/24 (100%, 95% CI 86-100) |
| fabrication | invented_run_mention | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_run_mention | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_run_mention | section | 24/24 (100%, 95% CI 86-100) |
| fabrication | near_miss_statement_id | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | near_miss_statement_id | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | near_miss_statement_id | section | 56/56 (100%, 95% CI 94-100) |
| fabrication | new_uncited_sentence | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | new_uncited_sentence | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | new_uncited_sentence | section | 18/18 (100%, 95% CI 82-100) |
| fabrication | second_invented_statement | section | 31/56 (55%, 95% CI 42-68) |
| fabrication | shifted_decimal | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | shifted_decimal | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | shifted_decimal | section | 17/17 (100%, 95% CI 82-100) |
| fabrication | transposed_digits | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | transposed_digits | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | transposed_digits | section | 17/17 (100%, 95% CI 82-100) |

## Ablation (one guard disabled at a time)

Only guards whose removal changes the count are listed.

| tier | configuration | detected |
|---|---|---|
| fabrication | all_guards | 369/394 (94%, 95% CI 91-96) |
| fabrication | without_citation | 131/394 (33%, 95% CI 29-38) |
| fabrication | without_number | 294/394 (75%, 95% CI 70-79) |
| fabrication | without_structure | 316/394 (80%, 95% CI 76-84) |
