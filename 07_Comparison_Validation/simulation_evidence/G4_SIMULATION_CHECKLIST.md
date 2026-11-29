# G4 simulation checklist (AI programs in LatheLab / MillLab)

Prepared 2026-11-29 by Claude Code. You run the programs and take the screenshots. Claude Code only writes down what you
report: it never invents a result or a screenshot.

Simulator: <https://mohammadrezaconstructor.github.io/cnc-simulator/> (LatheLab for the lathe, MillLab for the milling part).

## Three rules

1. **Do not change the AI programs.** Open each file, copy all of it, and paste it into the simulator exactly as it is.
   If the simulator shows an error, that error **is the result**. Take a screenshot of it. (Fixes come later, as a separate,
   logged revision. They are never made in the original file.)
2. **Same setup as your own programs.** Stock and tools are the team's (`02_Process_Plans/tooling_stock_setups.pdf`):
   - **Lathe:** bar Ø105 × 240, 25 mm in the jaws, Z0 = finished front face (raw bar ends at Z+1). Tools T01–T10 as in the PDF.
   - **Mill:** block 170 × 85 × 24, Z0 = top of the block, G54 = front-left top corner. Tools T02 (D10), T03 (D6), T10 (D12 R2) as in the PDF.
3. **Two screenshots per run**, plus one more if something goes wrong:
   - `…_check.png`: the simulator's program check message after loading (or the error).
   - `…_result.png`: the finished part after running (a 3D view, turned so the features can be seen).
   - `…_problem.png`, only if the tool crashes, cuts something it shouldn't, or the program stops.

## The 7 runs

Open each file from the folder in the table. Save the screenshots in the folder named in the last column.

| # | Case | File to paste | Notes before you start | Save screenshots to |
|---|---|---|---|---|
| 1 | Lathe, drawing (Mode I), setup 1 | `05_AI_Mode_I_Drawing/lathe/initial/20261128T151802Z_modeI_lathe/setup_01_complete.nc` | | `simulation_evidence/lathe/mode_I/` as `s1_check.png`, `s1_result.png` |
| 2 | Lathe, drawing (Mode I), setup 2 | `…/20261128T151802Z_modeI_lathe/setup_02_complete.nc` | Part turned around. The AI says the inside thread is **not** in this program (on purpose). | `simulation_evidence/lathe/mode_I/` as `s2_check.png`, `s2_result.png` |
| 3 | Lathe, CAD (Mode II), setup 1 | `06_AI_Mode_II_CAD/lathe/initial/20261128T151802Z_modeII_lathe/setup_01_complete.nc` | There is an **M00 (pause)** before the thread. When it stops, press start/continue. | `simulation_evidence/lathe/mode_II/` as `s1_check.png`, `s1_result.png` |
| 4 | Lathe, CAD (Mode II), setup 2 | `…/20261128T151802Z_modeII_lathe/setup_02_complete.nc` | The first facing passes cut **air** in LatheLab (the AI planned for the 29 mm extra length). That is expected. | `simulation_evidence/lathe/mode_II/` as `s2_check.png`, `s2_result.png` |
| 5 | Milling, drawing (Mode I), setup 1 | `05_AI_Mode_I_Drawing/milling/initial/20261128T151802Z_modeI_milling/setup_01_complete.nc` | Only the first 4 operations (top face, bore Ø30, pins, keyway). The AI left the rest out on purpose. | `simulation_evidence/milling/mode_I/` as `s1_check.png`, `s1_result.png` |
| 6 | Milling, CAD (Mode II), setup 1 | `06_AI_Mode_II_CAD/milling/initial/20261128T151802Z_modeII_milling/setup_01_complete.nc` | Long program (389 lines). | `simulation_evidence/milling/mode_II/` as `s1_check.png`, `s1_result.png` |
| 7 | Milling, CAD (Mode II), setup 2 | `…/20261128T151802Z_modeII_milling/setup_02_complete.nc` | MillLab starts from a raw block, so you will only see the **bottom-side** cuts. That is expected. | `simulation_evidence/milling/mode_II/` as `s2_check.png`, `s2_result.png` |

**Do not run:** `05_AI_Mode_I_Drawing/milling/…/setup_02_complete.nc`. It has no movements: the AI refused to write
setup 2 because the drawing is missing the centre distance. It is recorded as "not generated", with no simulation.

## What to tell Claude Code after each run

Just send one line per run, for example:

> run 3: program check OK, ran to the end, thread looks fine, part looks right

or

> run 5: error "unknown code G94" on line 12, stopped

Say **PASS** if it ran to the end and the part looks right, **FAIL** if it crashed, stopped or cut the part wrongly, and
**PARTIAL** if it ran but something is missing or extra. Copy the simulator's message text if there is one.
Claude Code then fills in `simulation_log.json` for each case, with your name as the observer.

## Also needed: your own (manual) programs

The comparison needs the same evidence for the team's own programs (`03_Lathe/setup_0X_complete.nc`, `04_Mill/…`).
If Alexei already has screenshots from his simulations, put them in `simulation_evidence/lathe/manual/` and
`simulation_evidence/milling/manual/` with the same names (`s1_check.png`, `s1_result.png`, …).
For the mill, tell Claude Code which files he actually simulated: the op files or `setup_0X_complete.nc`.
