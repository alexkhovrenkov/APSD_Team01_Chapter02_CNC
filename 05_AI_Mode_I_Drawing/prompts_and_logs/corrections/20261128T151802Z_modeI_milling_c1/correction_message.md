# Correction round 1 – team review of 2026-11-29

The text above is your original task (2026-11-28) and below is your original reply, unchanged. The team (Team01)
reviewed the programs at four gates (geometry, process, code, LatheLab/MillLab simulation). Please correct them.
Everything else in the original task stays the same (machine, stock, tools, coordinates, dialect).

Your reply correctly flagged missing dimensions and left OP50-OP90, OP110, OP120 and all of setup 2
unprogrammed (review G2 I01 major, setup 2 critical). The team now answers your questions. These answers come from
the team, not from the drawing:

**A. Boss centre distance:** the axes of the Ø60 and the Ø42 boss are **105 mm** apart.
**B. Arm height:** the arm (10 thick) is **centred** in the 20 mm boss height: its faces are 5 mm below the boss top
faces and 5 mm above the boss bottom faces.
**C. Arcs R115 and R60:** both arcs are **tangent to both bosses**, as drawn (R115 encloses the bosses, the concave
R60 touches them from outside). With A, this fixes their centres.
For any other open point, keep your stated assumptions and label them as assumptions.

**D. Below the block bottom (minor, G2 I02):** the Ø30 bore and the keyway are cut to Z-24.5, 0.5 mm below the
24 mm block. Fix this, or state the support/clearance that makes it safe.
**E. Entry moves (minor, G2 I03):** flat end mills plunge straight into solid material. Use ramp or helical entries
where the tool cuts solid.

Now deliver the **complete** `setup_01_complete.nc` (all setup 1 operations, including those you already wrote) and
`setup_02_complete.nc`.

## Required response format for this correction
1. `## Changes`: a numbered list. For every change give the review point (A, B, C, ...), what you changed, and why.
2. `## NC programs`: the **complete** corrected setup programs, each in its own block, exactly like this:
   ```gcode file=setup_02_complete.nc setup=S2 op=ALL
   ...
   ```
   Only the tools in the tool table above may appear in `setup_0X_complete.nc` files.
3. `## Open points`: anything still unclear. Do not invent values: mark them UNKNOWN and say what you need.
Do not repeat the feature list or the operation plan unless they changed.
