# Guard reliability: fault injection

Held-out fabrication templates, written after the checks were frozen and run once. Detection of single-site injected faults by the production postchecks. Fabrication faults refer to something absent from the evidence; misattribution faults use real evidence in the wrong place. In legacy mode a lexical check cannot see misattribution. In reviewed mode numbers are bound to the statements a sentence cites, so part of it is visible.

Guard mode: reviewed, against the release as recorded (not re-validated on this machine). Seed 0, at most 8 sites per fault and artifact. Unmodified controls: 0 of 14 accepted artifacts rejected.

## Detection by fault

| tier | fault | detected |
|---|---|---|
| fabrication | coarse_number | 68/69 (99%, 95% CI 92-100) |
| fabrication | inserted_number | 46/46 (100%, 95% CI 92-100) |
| fabrication | invented_doi | 59/59 (100%, 95% CI 94-100) |
| fabrication | invented_run_mention | 46/46 (100%, 95% CI 92-100) |
| fabrication | near_miss_statement_id | 94/94 (100%, 95% CI 96-100) |
| fabrication | new_uncited_sentence | 40/40 (100%, 95% CI 91-100) |
| fabrication | second_invented_statement | 43/78 (55%, 95% CI 44-66) |
| fabrication | shifted_decimal | 66/69 (96%, 95% CI 88-99) |
| fabrication | transposed_digits | 63/68 (93%, 95% CI 84-97) |

| tier | detected |
|---|---|
| fabrication | 525/569 (92%, 95% CI 90-94) |

## Where faults pass, by pipeline stage

| tier | fault | stage | detected |
|---|---|---|---|
| fabrication | coarse_number | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | coarse_number | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | coarse_number | section | 52/53 (98%, 95% CI 90-100) |
| fabrication | inserted_number | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | inserted_number | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | inserted_number | section | 30/30 (100%, 95% CI 89-100) |
| fabrication | invented_doi | ideas | 5/5 (100%, 95% CI 57-100) |
| fabrication | invented_doi | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | lit_review | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | section | 30/30 (100%, 95% CI 89-100) |
| fabrication | invented_run_mention | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_run_mention | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_run_mention | section | 30/30 (100%, 95% CI 89-100) |
| fabrication | near_miss_statement_id | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | near_miss_statement_id | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | near_miss_statement_id | section | 78/78 (100%, 95% CI 95-100) |
| fabrication | new_uncited_sentence | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | new_uncited_sentence | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | new_uncited_sentence | section | 24/24 (100%, 95% CI 86-100) |
| fabrication | second_invented_statement | section | 43/78 (55%, 95% CI 44-66) |
| fabrication | shifted_decimal | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | shifted_decimal | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | shifted_decimal | section | 50/53 (94%, 95% CI 85-98) |
| fabrication | transposed_digits | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | transposed_digits | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | transposed_digits | section | 47/52 (90%, 95% CI 79-96) |

## Ablation (one guard disabled at a time)

Only guards whose removal changes the count are listed.

| tier | configuration | detected |
|---|---|---|
| fabrication | all_guards | 525/569 (92%, 95% CI 90-94) |
| fabrication | without_citation | 231/569 (41%, 95% CI 37-45) |
| fabrication | without_number | 346/569 (61%, 95% CI 57-65) |
| fabrication | without_structure | 474/569 (83%, 95% CI 80-86) |
