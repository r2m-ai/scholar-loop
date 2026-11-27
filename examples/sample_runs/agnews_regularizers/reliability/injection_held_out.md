# Guard reliability: fault injection

Held-out fabrication templates, written after the checks were frozen and run once. Detection of single-site injected faults by the production postchecks. Fabrication faults refer to something absent from the evidence; misattribution faults use real evidence in the wrong place. In legacy mode a lexical check cannot see misattribution. In reviewed mode numbers are bound to the statements a sentence cites, so part of it is visible.

Guard mode: reviewed, against the release as recorded (not re-validated on this machine). Seed 0, at most 8 sites per fault and artifact. Unmodified controls: 0 of 15 accepted artifacts rejected.

## Detection by fault

| tier | fault | detected |
|---|---|---|
| fabrication | coarse_number | 70/70 (100%, 95% CI 95-100) |
| fabrication | inserted_number | 49/49 (100%, 95% CI 93-100) |
| fabrication | invented_doi | 63/63 (100%, 95% CI 94-100) |
| fabrication | invented_run_mention | 49/49 (100%, 95% CI 93-100) |
| fabrication | near_miss_statement_id | 102/102 (100%, 95% CI 96-100) |
| fabrication | new_uncited_sentence | 43/43 (100%, 95% CI 92-100) |
| fabrication | second_invented_statement | 50/86 (58%, 95% CI 48-68) |
| fabrication | shifted_decimal | 70/70 (100%, 95% CI 95-100) |
| fabrication | transposed_digits | 70/70 (100%, 95% CI 95-100) |

| tier | detected |
|---|---|
| fabrication | 566/602 (94%, 95% CI 92-96) |

## Where faults pass, by pipeline stage

| tier | fault | stage | detected |
|---|---|---|---|
| fabrication | coarse_number | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | coarse_number | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | coarse_number | section | 54/54 (100%, 95% CI 93-100) |
| fabrication | inserted_number | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | inserted_number | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | inserted_number | section | 33/33 (100%, 95% CI 90-100) |
| fabrication | invented_doi | ideas | 6/6 (100%, 95% CI 61-100) |
| fabrication | invented_doi | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | lit_review | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_doi | section | 33/33 (100%, 95% CI 90-100) |
| fabrication | invented_run_mention | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_run_mention | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | invented_run_mention | section | 33/33 (100%, 95% CI 90-100) |
| fabrication | near_miss_statement_id | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | near_miss_statement_id | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | near_miss_statement_id | section | 86/86 (100%, 95% CI 96-100) |
| fabrication | new_uncited_sentence | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | new_uncited_sentence | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | new_uncited_sentence | section | 27/27 (100%, 95% CI 88-100) |
| fabrication | second_invented_statement | section | 50/86 (58%, 95% CI 48-68) |
| fabrication | shifted_decimal | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | shifted_decimal | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | shifted_decimal | section | 54/54 (100%, 95% CI 93-100) |
| fabrication | transposed_digits | key_points | 8/8 (100%, 95% CI 68-100) |
| fabrication | transposed_digits | outline | 8/8 (100%, 95% CI 68-100) |
| fabrication | transposed_digits | section | 54/54 (100%, 95% CI 93-100) |

## Ablation (one guard disabled at a time)

Only guards whose removal changes the count are listed.

| tier | configuration | detected |
|---|---|---|
| fabrication | all_guards | 566/602 (94%, 95% CI 92-96) |
| fabrication | without_citation | 248/602 (41%, 95% CI 37-45) |
| fabrication | without_number | 371/602 (62%, 95% CI 58-65) |
| fabrication | without_structure | 513/602 (85%, 95% CI 82-88) |
