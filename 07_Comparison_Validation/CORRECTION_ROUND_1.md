# Correction round 1: re-sending the failed AI attempts

Prepared 2026-12-03 by Claude Code from the team's review records (2026-11-29). You send the messages and save the
replies. Claude Code then stores the corrected programs as **revisions** (`revisions/v01_…`). The original AI files in
`initial/` are never changed.

## What gets corrected and what we tell the AI

| # | Attempt | What went wrong (review) | What the message tells the AI (team decisions 2026-12-03) |
|---|---|---|---|
| C1 | Lathe, drawing (Mode I) | Raised key read as a keyway, spigot turned away; Ø13 hole not through; internal thread missing | The key is **raised**, its top is **17.9 mm** from the axis. The tools are too short for the thread and hole, so the AI should **propose** a fix (separate file for proposed tools). Thread: route sheet says **M14×1, provisional** |
| C2 | Lathe, CAD (Mode II) | Ø12 bore, internal thread and Ø13 remainder missing | Same tool problem: the AI should **propose** a fix. Thread: **M14×1, provisional**. Name the grip protection |
| C3 | Milling, drawing (Mode I) | Stopped: no centre distance, no arm height. Setup 2 empty | Team answer: centre distance **105 mm**, arm **centred** (5 mm from each boss face), R115/R60 **tangent** to both bosses. Also fix the Z-24.5 depth and the plunges |
| – | Milling, CAD (Mode II) | Passed all gates | Nothing to correct |

The answers in the messages are **human interventions**. They are recorded in each `correction_meta.json` and counted
in the results.

## Progress

| # | Sent | Reply saved | Imported (revisions) | Re-simulated | Team review |
|---|---|---|---|---|---|
| C1 | 2026-12-03 09:02–09:11, "Claude Opus 5.5 High" | yes | yes: `v01_setup_02_complete.nc`, `v01_setup_02_proposed_tools.nc` (static check: 0 issues) | R1 **PARTIAL**; R2 **FAIL** (crash at the internal thread; tool numbers edited by the team) | G4 done 2026-12-03; G1–G3 to do |
| C2 | 2026-12-03 10:06–10:13, "Claude Opus 5.5 High" | yes | yes: `v01_setup_02_complete.nc`, `v01_setup_02_proposed_tools.nc`, `v01_setup_01_proposed_tools.nc` (static check: 0 issues each) | R5 **PARTIAL**, R6 **PASS**, R7 **FAIL** (crash at the internal thread); R6/R7 tool numbers edited by the team | G4 done 2026-12-03; G1–G3 to do |
| C3 | 2026-12-03 09:27–09:50 (+ `continue`, ~1 min), "Claude Opus 5.5 High" | yes (2 parts) | yes: `v01_setup_01_complete.nc` (static: 2 minor, from a nested comment on line 5), `v01_setup_02_complete.nc` (0 issues) | R3, R4 **FAIL** (program check, nested comments); after the team's own comment fixes R3b **PASS**, R4b **PASS** | G4 done 2026-12-03; G1–G3 to do |

## The original chats are gone, so each correction goes to a NEW chat

Each paste file rebuilds the conversation: **original prompt + the AI's original reply (unchanged) + the correction**.
The AI sees its own earlier work, so this is still a correction of that attempt.

| # | Paste this file (whole file, one message) | Attach | Save the reply as |
|---|---|---|---|
| C1 | [05_AI_Mode_I_Drawing/prompts_and_logs/corrections/20261128T151802Z_modeI_lathe_c1/paste_this_into_new_chat.md](../05_AI_Mode_I_Drawing/prompts_and_logs/corrections/20261128T151802Z_modeI_lathe_c1/paste_this_into_new_chat.md) | [APSD_LATHE_team_drawing_vdd8cc179_300dpi.png](../05_AI_Mode_I_Drawing/drawing_inputs/APSD_LATHE_team_drawing_vdd8cc179_300dpi.png) | `reply.txt` in that same folder |
| C2 | [06_AI_Mode_II_CAD/prompts_and_logs/corrections/20261128T151802Z_modeII_lathe_c1/paste_this_into_new_chat.md](../06_AI_Mode_II_CAD/prompts_and_logs/corrections/20261128T151802Z_modeII_lathe_c1/paste_this_into_new_chat.md) | **nothing** (no drawing in Mode II) | `reply.txt` in that same folder |
| C3 | [05_AI_Mode_I_Drawing/prompts_and_logs/corrections/20261128T151802Z_modeI_milling_c1/paste_this_into_new_chat.md](../05_AI_Mode_I_Drawing/prompts_and_logs/corrections/20261128T151802Z_modeI_milling_c1/paste_this_into_new_chat.md) | [APSD_MILLING_team_drawing_vdd8cc179_300dpi.png](../05_AI_Mode_I_Drawing/drawing_inputs/APSD_MILLING_team_drawing_vdd8cc179_300dpi.png) | `reply.txt` in that same folder |

## Steps for each one (C1, C2, C3)

1. **Write down the start time** (the clock, e.g. 14:05).
2. Open claude.ai and start a **new chat**. Use no Project, and don't attach anything else.
   Write down the model name **exactly** as the selector shows it. If it is not "Opus 5.5 High" any more, that's fine:
   just write down what it says.
3. Mode I only (C1, C3): attach the drawing PNG from the table.
4. Open the paste file in VS Code, select all (Cmd+A), copy, paste into the chat as **one message**, and send.
   The text is long, and claude.ai may turn it into an attached text file. That's OK.
5. If the reply stops in the middle, type `continue` and write down that you did.
6. **Save the reply immediately**, because incognito chats disappear. Use the copy button under the reply, paste
   everything into a new file `reply.txt` in the same folder as the paste file, and save. If you typed `continue`,
   paste all parts one after the other.
7. **Write down the end time.**
8. Tell Claude Code, in one line per correction, for example:
   > C3 done, model shown as "Opus 5.5 High", start 14:05 end 14:31, typed continue once

## What Claude Code does next

- It archives the reply and extracts the NC files. Each corrected setup program goes to `revisions/v01_setup_0X_complete.nc`
  through `apsd_part_e revise --author-type AI`, the change is logged in `program_revision_log.csv`, and the static checks run.
- It creates a new review record (G1–G4 PENDING) for each revision. The team reviews them, as on 29 Nov.
- It writes a re-simulation checklist with the exact files, like the one below. If the AI proposed new
  tools, you enter them in LatheLab's tool table for the `setup_02_proposed_tools.nc` run only.
- It logs the minutes as `correction` in `effort_log.csv`, then updates the matrix and the error analyses (steps 7–8).

## Do not

- Do not edit the paste files or the AI's reply. If something looks wrong, tell Claude Code.
- Do not paste anything from our own programs (03_Lathe, 04_Mill) or from the other mode into these chats.
- Do not re-send Milling Mode II. It passed.

## Re-simulation (G4) of the corrected programs

Same rules as for the first runs ([evaluation_methodology.md](evaluation_methodology.md#simulation-verdicts-g4)): paste the file **unchanged**, use the
team stock and tools, and take a `…_check` and a `…_result` screenshot (plus `…_problem` if something goes wrong).

| Run | File to paste | Before you start | Save screenshots to |
|---|---|---|---|
| R1 (C1) | [05_AI_Mode_I_Drawing/lathe/revisions/v01_setup_02_complete.nc](../05_AI_Mode_I_Drawing/lathe/revisions/v01_setup_02_complete.nc) | Normal tool table. Look at the spigot: it should now be **Ø38**, not Ø29.9. The hole is still not through and there is still no internal thread (expected). | `simulation_evidence/lathe/mode_I/` as `c1_s2_check`, `c1_s2_result` |
| R2 (C1) | [05_AI_Mode_I_Drawing/lathe/revisions/v01_setup_02_proposed_tools.nc](../05_AI_Mode_I_Drawing/lathe/revisions/v01_setup_02_proposed_tools.nc) | **First add 2 tools** in LatheLab's Tools & offsets: **T13** Drill (on centre), Ø13, point 118°, reach 160; **T14** ID threading, bar Ø10, 60°, nose R0.05, tip 6, reach 50. If LatheLab does not allow stations 13/14, **stop** and tell Claude Code (do not renumber the tools yourself, because that would change the program). | `simulation_evidence/lathe/mode_I/` as `c1_proposed_check`, `c1_proposed_result` (+ a screenshot of the tool table with T13/T14) |

| R3 (C3) | [05_AI_Mode_I_Drawing/milling/revisions/v01_setup_01_complete.nc](../05_AI_Mode_I_Drawing/milling/revisions/v01_setup_01_complete.nc) | Long program (667 lines). The small boss, arms and window should now be cut. **Watch the program-check message for line 5**: a comment there has brackets inside brackets, so part of it may be read as code. If you get an error or a strange move, take a `…_problem` screenshot (that is a result, do not fix it). | `simulation_evidence/milling/mode_I/` as `c3_s1_check`, `c3_s1_result` |
| R4 (C3) | [05_AI_Mode_I_Drawing/milling/revisions/v01_setup_02_complete.nc](../05_AI_Mode_I_Drawing/milling/revisions/v01_setup_02_complete.nc) | MillLab starts from a raw block, so you only see the bottom-side cuts (expected). Watch line 15 (same bracket issue). | `simulation_evidence/milling/mode_I/` as `c3_s2_check`, `c3_s2_result` |

| R5 (C2) | [06_AI_Mode_II_CAD/lathe/revisions/v01_setup_02_complete.nc](../06_AI_Mode_II_CAD/lathe/revisions/v01_setup_02_complete.nc) | Normal tool table. Like the 28 Nov run, plus a small centre spot on the axis. Still no bore or thread (expected). | `simulation_evidence/lathe/mode_II/` as `c2_s2_check`, `c2_s2_result` |
| R6 (C2) | [06_AI_Mode_II_CAD/lathe/revisions/v01_setup_01_proposed_tools.nc](../06_AI_Mode_II_CAD/lathe/revisions/v01_setup_01_proposed_tools.nc) | **Setup 1** stock as before. First add **T15**: Drill (on centre), Ø13, point 118°, reach 180. There is an M00 pause (as in the original setup 1); press continue. | `simulation_evidence/lathe/mode_II/` as `c2_s1prop_check`, `c2_s1prop_result` (+ tool table screenshot) |
| R7 (C2) | [06_AI_Mode_II_CAD/lathe/revisions/v01_setup_02_proposed_tools.nc](../06_AI_Mode_II_CAD/lathe/revisions/v01_setup_02_proposed_tools.nc) | First add **T13**: Drill (on centre), **Ø12**, point 118°, reach 70; **T14**: ID threading, **bar Ø8**, 60°, nose R0.05, tip 6, reach 50. There is an **M00 before the thread**: press continue. The S1 hole is absent in the simulation, so the Ø12 hole looks blind (expected). | `simulation_evidence/lathe/mode_II/` as `c2_s2prop_check`, `c2_s2prop_result` (+ tool table screenshot) |

**Careful:** the Mode I (R2) and Mode II (R7) proposals both use the numbers T13/T14, but they are **different tools**. Reset the tool table to the team's T01–T12 before each run and add only the tools that run needs.

Then tell Claude Code one line per run, e.g. *"R1: check OK, ran to the end, spigot Ø38, PASS"*, or the error text.

**Open questions from the AI's C1 reply for the team (G2 review):**
- **Key top shape.** Flat (the AI leaves Ø38) or cylindrical R17.9 (it would leave Ø35.8)?
- **Mill process.** The AI says a 3-axis mill cannot make the round Ø29.9 around an integral key without a rotary axis, and suggests a fitted key in a keyseat. What does our route sheet (ops 230-250) do?
- **Proposed tools.** A Ø13 drill with reach 160 and an ID thread bar Ø10 with reach 50. Are these realistic? The AI asks the team to check catalogues.

**Open questions from the AI's C3 reply for the team (G1/G2 review):**
- **Window shape.** It assumed the arm inner edges are concentric (R107 and R68) and that the window ends are the boss walls with R8 blends. Is that right? Check against the CAD.
- **Holding the part.** The part comes free from the frame in the last contour (OP130). How is it held: tabs or a fixture?
- **Keyway corners.** The keyway corners stay R3 from the D6 cutter. Is a separate sharp-corner operation (OP45) required?

**Open questions from the AI's C2 reply for the team (G1/G2 review):**
- **Thread size.** Mode II **rejected M14×1**: the CAD gives pitch 2.0 and a Ø12 core, which fits **M14×2** (ISO coarse), not M14×1. Mode I accepted M14×1 because the drawing shows Ø13. Which thread does the team want? This is also a Part B route-sheet question.
- **Hole order.** Mode II moved the rest of the Ø13 hole to setup 1 (OP45, proposed T15), so that no Ø13 tool passes through the Ø12 thread zone. It leaves a 0.3 mm cone where the CAD has a flat step. Is that acceptable?
- **Proposed tools.** T13 (Ø12 drill), T14 (thread bar Ø8, reach 50, needs a carbide shank) and T15 (Ø13 drill, reach 180). Are these realistic?

