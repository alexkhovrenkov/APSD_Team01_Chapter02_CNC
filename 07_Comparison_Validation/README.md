# 07 – Comparison and validation (brief §2.7.3, Q2.11–Q2.14)

| Path | Purpose | Status 2026-11-29 |
|---|---|---|
| [experiment_config/](experiment_config/) | `shared_experiment_config.json` (identical AI-visible inputs for both modes), `simulator_dialect.json` (from the simulator source), `prompt_template.md` | Part B values copied 2026-11-28 and used by all four runs; remaining open items listed in [README_Part_E.md](../README_Part_E.md#outstanding-human-tasks) |
| [evaluation_reference/](evaluation_reference/) | **evaluator only**: reference features (drawing reading + CAD value) defining coverage and dimension errors. The prompt builder rejects any of its content | **VERIFIED** 2026-11-29 (Julissa Barahona, Alexei Khovrenkov); tick sheets and [G1 checklist](evaluation_reference/G1_CONFIRMATION_CHECKLIST.md) |
| [tools/](tools/) | `apsd_part_e`: build-prompt (preflight + isolation), import-response (write-once), revise, nc-check (static), matrix, export; offline tests in `tools/tests` | working |
| [six_case_matrix.csv](six_case_matrix.csv) | Table 2.4, generated from the records | **filled** 2026-11-29 for all six cases (baseline G1 coverage NOT_MEASURED; baseline G2/G3 not reviewed) |
| [program_revision_log.csv](program_revision_log.csv) | append-only log of every AI/human program version | `v00_initial` rows of the four runs (2026-11-28); correction round 1 (2026-12-03): AI `v01` and human `v02` revisions |
| [effort_log.csv](effort_log.csv) | minutes per case and activity | AI generation timed (9 / 1 / 12 / 29 min); manual baselines estimated (240 / 1080 min) |
| [human_review_checklist.md](human_review_checklist.md), [human_review_records/](human_review_records/README.md) | gates G1–G4 | **61 records reviewed** by the team on 2026-11-29 |
| [simulation_evidence/](simulation_evidence/) | `<lathe|milling>/<manual|mode_I|mode_II>/simulation_log.json` + screenshots; [G4 checklist](simulation_evidence/G4_SIMULATION_CHECKLIST.md) | **recorded** 2026-11-29: 7 AI runs + 1 not generated, and the manual runs (incl. the failed lathe internal-thread attempt) |
| [evaluation_methodology.md](evaluation_methodology.md) | definitions of every measure and the severity classes | complete |
| [Q2_11_to_Q2_14.md](Q2_11_to_Q2_14.md), [turning_error_analysis.md](turning_error_analysis.md), [milling_error_analysis.md](milling_error_analysis.md) | answers and failure sequences | **answered** from the recorded results; correction round 1 and re-tests added 2026-12-03 |
| [requirements_traceability.md](requirements_traceability.md) | audit, requirement → file map, rubric status | updated 2026-11-29 |
| [ai_use_disclosure.md](ai_use_disclosure.md) | AI use for this work and for the attempts | complete (tooling, four attempts, documentation) |

Run commands: see [README_Part_E.md](../README_Part_E.md#commands). The PDF versions required by the brief
(`human_review_checklist.pdf`) should be exported from these Markdown sources when the content is final.
