# Draft text for the report: correction round (sections 6.1, 6.4–6.6, 7.1, 7.2)

Prepared 2026-12-03 by Claude Code from the recorded results (simulation logs, review records, effort log). It is meant
to be copied into `00_Report/Chapter02_Report.pdf` and edited by the team. Table numbers are placeholders ("Table X").
Every number below can be traced to `07_Comparison_Validation/` (see the source line under each part).

---

## 6.1 AI Engine and Experimental Controls (add one bullet at the end)

- On 3 December 2026 we ran a correction round. The original chats had been opened in incognito mode and were lost, so
  Julissa opened three new chats. Each one received the original prompt, the drawing (Mode I only), the model's
  archived reply and a short message from us explaining what was wrong. The selector again showed "Claude Opus 5.5 High".
  We did not send the correction for Mode II milling, because it had already passed all four gates.

*Source: `CORRECTION_ROUND_1.md`, `05|06/prompts_and_logs/corrections/*/correction_meta.json`.*

---

## 6.4 Six-Case Evaluation Matrix (add after Table 9 and its bullets)

- After the first review we asked the model to correct the three attempts that had failed. In each message we told it
  only what the review had found, and we answered the questions it had flagged. For the lathe in Mode I, we said the
  7.98 mm feature is a raised key with its top 17.9 mm from the axis. For both lathe attempts, we said the drill and the
  internal threading tool are too short for the hole and the thread, and asked the model to propose a solution. For the
  milling part in Mode I, we gave the two missing values: the boss centres are 105 mm apart and the arm is centred in the
  boss height. Table X keeps these corrected results separate from the first attempt.

**Table X: Results after one correction round (3 December 2026).**

| Case | AI / human revisions | Correction time | Simulation verdicts | Status after review |
|---|---|---|---|---|
| Lathe I | 2 / 1 | 9 min | S2 PARTIAL; proposed tools FAIL (crash) | key fixed; thread still missing |
| Lathe II | 3 / 2 | 7 min | S2 PARTIAL; S1 + long drill PASS; proposed tools FAIL (crash) | S1 accepted; thread still missing |
| Mill I | 2 / 2 | 24 min | S1 and S2 FAIL at program check, PASS after our fix | **both setups accepted** |
| Mill II | – | – | not needed | accepted (unchanged) |

- The human revisions were small. In the lathe programs we only changed the tool numbers, because LatheLab has twelve
  tool stations and the model had proposed T13, T14 and T15. In the milling programs we only changed comment text (see
  6.6). We did not change any tool path.
- The milling attempt in Mode I improved the most. It was the weakest attempt on 28 November and passed every gate after
  one correction. The model's own assumptions for the window (arc centres and the four R8 corners) matched our CAD model
  exactly. This shows that the first failure came from the missing dimensions on our drawing, not from a wrong reading.
- In total the model needed 25 minutes of chat time for the milling part in Mode I and 29 minutes in Mode II, against
  about 18 hours of manual programming. As before, these minutes do not include our review and simulation time, so they
  do not measure the full saving.

*Source: `six_case_matrix.csv` (column `corrected_programs_simulation`), `effort_log.csv`, `program_revision_log.csv`,
`simulation_evidence/*/simulation_log.json` (runs R1–R7).*

---

## 6.5 Human Approval Gates (add after the two bullets)

- We reviewed the corrected programs with the same four gates (Table X). For the internal thread we had to decide which
  size the part needs. The model gave two different answers depending on its input. In Mode I it used M14×1 from our
  route sheet, which matches the Ø13 hole on the drawing. In Mode II it rejected M14×1, because the CAD data shows a
  2 mm pitch and a Ø12 core, and proposed M14×2. We chose **M14×2**, so only the Mode II proposal passed G1.
- We accepted the long Ø13 drill proposed in Mode II (reach 180 mm), because it drilled the hole as planned in the
  simulation. We have not checked whether a real drill of this length is available.

**Table X: Team review of the corrected programs, 3 December 2026.**

| Case / program | G1 | G2 | G3 | G4 |
|---|---|---|---|---|
| Lathe I S2 | A | C | A | C |
| Lathe I S2, proposed tools | C | R | A | R |
| Mill I S1 (after our comment fix) | A | A | A | A |
| Mill I S2 (after our comment fix) | A | A | A | A |
| Lathe II S2 | A | C | A | C |
| Lathe II S1, long drill | A | A | A | A |
| Lathe II S2, proposed tools | A | R | A | R |

A = Accepted. C = Requires correction. R = Rejected. The two milling programs as written by the model were rejected at
G3 and G4 (see 6.6).

---

## 6.6 Failure-and-Correction Sequences (replace both bullets)

- **Turning, Mode I.** In the drawing, the 7.98 mm measurement corresponds to the width of the raised key. The model read
  the number correctly, but interpreted the feature as a keyway. In Setup 2 it turned the end of the shaft down to
  Ø29.9 mm, which would remove the material needed to machine the key. We found this when we compared the program with
  the drawing; the code passed G3. In the correction we told the model that the key is raised and that its top is
  17.9 mm from the axis. It changed the spigot to Ø38 and explained that the key needs at least Ø36.7. In LatheLab the
  corrected Setup 2 ran to the end with the key material in place (PARTIAL, because the thread and the full hole are
  still missing). The model also proposed a longer drill and a thinner threading bar. With these tools the simulation
  crashed at the first thread pass ("tool holder hit the workpiece"). The key error is solved; the internal thread is not.
- **Milling, Mode I.** The distance between the two boss centres was missing from the drawing, and the height of the arm
  was unclear. The model flagged both and programmed only part of Setup 1, and no motion in Setup 2. In the correction we
  gave it the two values. It then wrote complete programs for both setups. However, the new programs had a different
  error: some comments contained brackets inside brackets, for example `(ARM Z-9 TO Z-19 (CENTRED, TEAM), BOSS BOTTOM
  Z-24 ...)`. MillLab ends a comment at the first closing bracket, so it read the rest of the line as code, including a
  move to Z-24. The program check showed 13 errors in Setup 1 and 12 in Setup 2, and the programs could not run. We
  removed the inner brackets, which changed only the comment text. After this both setups ran to the end and passed all
  four gates.
- **What we learned.** One clear piece of human feedback was enough for the model to fix a geometry mistake and to
  explain its new values. However, correcting is not always a single step: the milling correction fixed the geometry
  but added a syntax error that the model did not notice. The internal thread failed in every attempt, including our own
  manual program, always with the same alarm. We therefore think the problem lies in the small, 41.42 mm deep internal
  thread and the available tools, not in a single program.

*Source: `turning_error_analysis.md`, `milling_error_analysis.md`, `simulation_evidence/lathe/mode_I/` and
`milling/mode_I/` (`c1_*`, `c3_*`), `c3_s1_check_messages.txt`.*

---

## 7.1 Physical Machining and Inspection (replace the "Deep drilling and internal threading" bullet)

- **Deep drilling and internal threading.** The approved drill reaches 70 mm, and the hole is 210 mm long. In the
  correction round a 180 mm drill proposed by the model drilled the hole in the simulation, but we still need to confirm
  that such a drill exists and that the chips can clear at this length. For the internal thread we decided on M14×2. All
  three attempts to cut it crashed in the simulation: our manual program and both AI proposals, with Ø10 and Ø8 bars. A
  real solution would need a threading tool that fits a Ø12 bore and reaches 42 mm, or a different process such as
  tapping.

---

## 7.2 Experimental Improvements and AI-Use Disclosure (add to the second bullet)

- On 3 December we used three new Claude chats for the correction round, and Claude Code helped us prepare the
  correction messages, store the corrected programs separately from the originals, and record our simulation results
  and review decisions.

---

### Notes for the team before pasting
- The report still says in 6.6 "No revised program or re-test was recorded". Remove that sentence.
- "Tapping" in 7.1 is a suggestion added by Claude Code, not something the team tested. Keep or remove it as you prefer.
- Table 9 in 6.4 stays as it is (first attempt only); the new table comes after it.
