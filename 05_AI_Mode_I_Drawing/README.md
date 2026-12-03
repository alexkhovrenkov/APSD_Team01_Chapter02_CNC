# 05 – Mode I: drawing-driven NC generation (brief §2.7.1)

In Mode I the AI receives **only the dimensioned drawing** of the workpiece, plus the shared configuration (machine, dialect,
units, stock, tools, datum, output format). It receives no CAD manifest, no human baseline and no Mode II output.

| Path | Contents | Status 2026-12-03 |
|---|---|---|
| [drawing_inputs/](drawing_inputs/README.md) | 300 dpi renders of instructor sheets 2 (milling) and 3 (lathe) with SHA-256 and the reason the orthographic/section views are included | used: team drawings of Ch2-Final (decided 2026-11-28); instructor sheets kept for comparison |
| [prompts_and_logs/](prompts_and_logs/README.md) | Run protocol; `runs/<UTC>_modeI_<part>/` = exact prompt, input manifest, isolation check, raw reply, run metadata; `corrections/` = correction round 1 | 2 runs (2026-11-28) + 2 corrections (2026-12-03) |
| `lathe/`, `milling/` | `initial/<run>/` (AI files, write-once), `revisions/` (vNN corrections), `recognized_features.json` (G1 worksheet), `operation_plan.md` | generated, reviewed (G1–G4) and corrected; see 07_Comparison_Validation |

The prompt is built from the same template as Mode II
([07 …/prompt_template.md](../07_Comparison_Validation/experiment_config/prompt_template.md)). It tells the model to read
dimensions only from callouts, never from image scale, and to list unclear or missing dimensions instead of inventing them.

**Known drawing gaps (confirmed at G1 on 2026-11-29).** The following are not dimensioned on the sheets: the milling boss centre
distance, the R115/R60 arc centres, the internal thread pitch, and the meaning of the lathe "2" callout (plus "20"/"21" on
the instructor sheet). The pin and hole pitch circles **are** given as the radius "23" (milling B-B, lathe front view). A
correct Mode I answer must flag the gaps. The results are in Q2.11 (`07_Comparison_Validation/Q2_11_to_Q2_14.md`).

How to run: see [README_Part_E.md](../README_Part_E.md#reproducing-the-four-ai-programming-attempts).
