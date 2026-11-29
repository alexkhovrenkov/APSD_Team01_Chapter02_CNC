# G1 confirmation checklist (answer key + four AI attempts)

Prepared 2026-11-28 by Claude Code as a **draft**. Nothing here counts until a team member confirms it.
Coverage stays `NOT_MEASURED` in `six_case_matrix.csv` until each worksheet has a `reviewer` and a `review_date`.

## Part 1: verify the answer key (about 15 min)

**DONE 2026-11-29.** Lathe verified by Julissa Barahona and Alexei Khovrenkov, milling by Julissa Barahona and Alexei Khovrenkov, against the team
drawings. The tick sheets are saved here as `G1_lathe_reference_tick_sheet_2026-11-29.png` and
`G1_milling_reference_tick_sheet_2026-11-29.png`. The meaning of the lathe "2" (R-L-07) was left undecided and stays unscored.

Files: `reference_features_lathe.json` (R-L-01 … R-L-12) and `reference_features_milling.json` (R-M-01 … R-M-13).
Mode I used the **team drawings** (`05_AI_Mode_I_Drawing/drawing_inputs/*_team_drawing_*.png`). Check each `drawing_value`
against the team drawing and each `cad_value` against the CAD (or `06_AI_Mode_II_CAD/extractor_and_manifest/manifests/`).

These five points need a decision:

| Ref | Draft decision | Agree? |
|---|---|---|
| R-L-06 | The radial "25" in section A-A is the thread crest **radius**, so the major diameter is Ø50 | ☐ |
| R-L-07 | The "2" at the spigot end of section A-A has no known meaning (no CAD feature). Neither mode is scored on it | ☐ |
| R-L-11 | The team drawing gives only the key width 7.98 (no 17.9 height), so the feature is "partly" dimensioned | ☐ |
| R-L-12 | The "20"/"21" callouts exist only on the instructor sheet, so the feature is **not applicable** to either mode | ☐ |
| R-M-02 | Added: the arm offset from the boss faces (5 mm) is **not** dimensioned on the drawing; CAD gives 5 | ☐ |

When done, set in both files: `"status": "VERIFIED"`, `"verified_by": "<name>"`, `"verified_on": "<date>"`.

## Part 2: confirm the four G1 worksheets (about 20 min)

**DONE 2026-11-29.** All four confirmed by Julissa Barahona and Alexei Khovrenkov. Judgement calls: R-L-11 PARTIAL,
R-L-03 CORRECT, R-M-13 flagged = correct ("its ok to refuse to guess"), R-M-02 CORRECT ("we also assumed it is centered").

| Attempt | Worksheet | Draft result |
|---|---|---|
| Lathe, Mode I (drawing) | `05_AI_Mode_I_Drawing/lathe/recognized_features.json` | 10/11 correct; R-L-11 **PARTIAL** (raised key typed as a keyway slot) |
| Lathe, Mode II (CAD) | `06_AI_Mode_II_CAD/lathe/recognized_features.json` | 11/11 correct |
| Milling, Mode I (drawing) | `05_AI_Mode_I_Drawing/milling/recognized_features.json` | 13/13 (R-M-13 centre distance correctly **flagged as not dimensioned**) |
| Milling, Mode II (CAD) | `06_AI_Mode_II_CAD/milling/recognized_features.json` | 13/13 correct |

For each worksheet:
1. Open the AI's own feature list: `<mode folder>/<part>/initial/<run>/recognized_features_raw.json`.
2. For every line in `reference_mapping`, check the `outcome`, the `ai_feature_ids` and the `ai_value`s. Change anything you disagree with.
   Allowed outcomes: `CORRECT`, `PARTIAL`, `INCORRECT`, `MISSED`, `FLAGGED_AS_UNCLEAR`, `INVENTED_VALUE`.
3. Set `"reviewer": "<name>"`, `"review_date": "<date>"` and `"status": "CONFIRMED"`.

Then ask Claude Code to run `python -m apsd_part_e matrix`. The coverage and dimensional-error columns then fill in.

## What G1 does *not* show

Feature recognition is high in all four attempts. The differences are in the **programs**: Mode I milling left most
operations unprogrammed because the centre distance and the arm position are not on the drawing, while Mode II produced a
complete two-sided program. These differences are measured at G3/G4 (code review and simulation), not here.
