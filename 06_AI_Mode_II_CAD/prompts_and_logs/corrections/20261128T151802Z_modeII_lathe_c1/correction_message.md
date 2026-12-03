# Correction round 1 – team review of 2026-11-29

The text above is your original task (2026-11-28) and below is your original reply, unchanged. The team (Team01)
reviewed the programs at four gates (geometry, process, code, LatheLab/MillLab simulation). Please correct them.
Everything else in the original task stays the same (machine, stock, tools, coordinates, dialect).

**A. Internal thread and Ø13 through-hole (setup 2), review issues: G2 I01 (major).** Your setup 2 header says: NOT PROGRAMMED: OP140 BORE D12, OP150 INTERNAL THREAD, OP160 D13 REMAINDER.
The team checked the tool table: T09 (ID threading, bar Ø12, reach 15) and T05 (drill Ø13, reach 70) are too short
for these depths. The team has **not** decided how to solve this, so we ask you:
1. Say which part, if any, can be made with the current tools, and program that part in `setup_02_complete.nc`.
2. For the rest, propose the smallest tool change that makes it possible. For each new or changed tool give the
   LatheLab tool-table fields (type, diameter or bar diameter, reach, insert/point angle, nose radius) and the cutting
   data. Program it in a **separate** file `setup_02_proposed_tools.nc` (block header
   `gcode file=setup_02_proposed_tools.nc setup=S2 op=PROPOSED`). Never use a proposed tool in `setup_02_complete.nc`.
3. Thread size: you reported that the CAD data conflict (Ø12 core vs the Ø14 hole feature). The team's Part B route sheet lists **M14×1 as provisional** (not final). Use it if you find it consistent with the CAD data; otherwise say what you need.

**B. Setup 2 grip (minor).** Your setup 2 assumes the grip on the finished Ø50 thread (review G2 I02). Keep it if you think it is right, but name the protection (soft jaws, split sleeve) explicitly. State the grip surface and its protection in the program header.

## Required response format for this correction
1. `## Changes`: a numbered list. For every change give the review point (A, B, C, ...), what you changed, and why.
2. `## NC programs`: the **complete** corrected setup programs, each in its own block, exactly like this:
   ```gcode file=setup_02_complete.nc setup=S2 op=ALL
   ...
   ```
   Only the tools in the tool table above may appear in `setup_0X_complete.nc` files.
3. `## Open points`: anything still unclear. Do not invent values: mark them UNKNOWN and say what you need.
Do not repeat the feature list or the operation plan unless they changed.
