" is NOT sent to the AI.
-->
=== PROMPT START ===
You are assisting a university team with CNC programming for a teaching simulator. You act as a PROPOSING agent: the team will check every feature, decision and NC line before anything is accepted. The programs are simulation-only candidates.

# Task
Workpiece: APSD-LATHE
Process: turning (2-axis lathe)

Mode: DRAWING. The geometry source is the attached dimensioned engineering drawing image (one drawing sheet: isometric view plus the orthographic/section views that carry the dimensions; first-angle projection). Read dimensions only from the dimension callouts.

Use ONLY the geometry source above for part geometry. Do not use prior knowledge of this part, and do not estimate dimensions from image scale or proportions. If a dimension, position or feature is unclear, missing or ambiguous, say so explicitly in "unclear_or_missing" and mark the dependent operations; do NOT invent a value. If you must assume something to continue, list it as an assumption with the reason.

# Machine, simulator, stock, tools, coordinates (same for every attempt)
The following configuration is fixed by the team. Values marked PENDING_HUMAN_REVIEW or null are not decided yet: do not fill them silently - state what you assumed and flag it.

```json
{
 "common": {
  "units": {
   "value": "mm, degrees; G21 (metric) in every program",
   "class": "SIMULATOR_SETTING",
   "status": "CONFIRMED",
   "source": "simulator_dialect.json (G21 supported in both labs); CAD manifests in mm"
  },
  "simulator": {
   "value": "Course simulator https://mohammadrezaconstructor.github.io/cnc-simulator/ - LatheLab for turning, MillLab for milling",
   "class": "SIMULATOR_SETTING",
   "status": "CONFIRMED",
   "source": "brief 2.9"
  },
  "safety_scope": {
   "value": "Programs are SIMULATION-ONLY candidates. They will not be run on a physical machine before independent human verification.",
   "class": "HUMAN_APPROVED",
   "status": "PENDING_HUMAN_REVIEW",
   "source": "brief 2.10 integrity policy; team to confirm"
  },
  "required_output": {
   "value": "see prompt template section 'Required response format' (features JSON, operation plan JSON, toolpath assumptions, operation-labelled NC blocks, consolidated program per setup, uncertainty list)",
   "class": "HUMAN_APPROVED",
   "status": "PENDING_HUMAN_REVIEW",
   "source": "brief 2.7.1 (i)-(iv)"
  }
 },
 "APSD-LATHE": {
  "part_id": {
   "value": "APSD-LATHE",
   "class": "CAD_EXTRACTED",
   "status": "CONFIRMED",
   "source": "brief Table 2.1; Onshape tab APSD-LATHE-Final"
  },
  "cad_revision": {
   "value": {
    "document": "6877e7a6059a24d360e8c6e1",
    "named_version": "Ch2-Final",
    "version_id": "dd8cc179d8265b20fe3f589e",
    "element": "147da5f19a2ac767328e5f7f (APSD-LATHE-Final)",
    "model_microversion": "4d05edae182b19aa4ea1f30d"
   },
   "class": "CAD_EXTRACTED",
   "status": "CONFIRMED",
   "source": "Onshape named version 'Ch2-Final' (created 2026-11-28 by the team); 06 evidence 20261128T085834Z_hmac_lathe"
  },
  "machine_type": {
   "value": "2-axis CNC slant-bed lathe, turret behind the centre line (rear tool post), as modelled by LatheLab",
   "class": "SIMULATOR_SETTING",
   "status": "CONFIRMED",
   "source": "simulator_dialect.json lathelab.conventions.tool_post"
  },
  "controller_dialect": {
   "value": "Fanuc-style lathe G-code as implemented by LatheLab: X = DIAMETER (X0 spindle centre line), Z axial; U/W incremental; G90 = OD/ID turning BOX CYCLE (not absolute mode), G91 unsupported; G94 facing cycle; G98/G99 feed per min/rev; G96 CSS with G50 S limit; T0101 tool/offset format; cycles G70-G76, G92; supported G/M lists in simulator_dialect.json",
   "class": "SIMULATOR_SETTING",
   "status": "CONFIRMED",
   "source": "simulator_dialect.json (static reading of the simulator source, 2026-11-26) - the team must still test each used command in LatheLab (brief 2.5 'Lathe programming checks')"
  },
  "machine_limits": {
   "value": "max 4000 rpm, rapid 12000 mm/min",
   "class": "SIMULATOR_SETTING",
   "status": "CONFIRMED",
   "source": "simulator_dialect.json lathelab.conventions.machine_limits (defaults)"
  },
  "stock": {
   "value": {
    "type": "solid round bar",
    "diameter_mm": 105,
    "length_mm": 240,
    "existing_bore_mm": 0,
    "face_allowance_beyond_Z0_mm": 1,
    "length_held_in_jaws_mm": 25,
    "note": "LatheLab: the bar sticks out of the chuck by (length - grip); Z0 is the finished front face, the raw bar ends at Z+1."
   },
   "class": "HUMAN_APPROVED",
   "status": "CONFIRMED",
   "source": "02_Process_Plans/tooling_stock_setups.pdf (Part B, Team01, 2026-11-24) section 1.1 (LatheLab 'Workpiece (bar stock)' dialog); 02_Process_Plans/lathe_route_sheet.pdf (Part B, Team01, 2026-11-24) header; entered 2026-11-28 on the instruction of a team member; values copied, not changed"
  },
  "material": {
   "value": "Steel C45 (1045) - LatheLab material preset 'Steel C45 (1045)'",
   "class": "HUMAN_APPROVED",
   "status": "CONFIRMED",
   "source": "02_Process_Plans/tooling_stock_setups.pdf (Part B, Team01, 2026-11-24) section 1.1; 02_Process_Plans/lathe_route_sheet.pdf (Part B, Team01, 2026-11-24); entered 2026-11-28 on the instruction of a team member; values copied, not changed"
  },
  "work_origin": {
   "value": {
    "setup_1": "X0 on the spindle centre line (X programmed as DIAMETER); Z0 on the finished front face; -Z towards the chuck.",
    "setup_2": "Part reversed. X0 on the spindle centre line; Z0 on the finished rear face; -Z towards the chuck."
   },
   "class": "HUMAN_APPROVED",
   "status": "CONFIRMED",
   "source": "02_Process_Plans/tooling_stock_setups.pdf (Part B, Team01, 2026-11-24) section 1.2; 02_Process_Plans/lathe_route_sheet.pdf (Part B, Team01, 2026-11-24) headers of setups 1 and 2; entered 2026-11-28 on the instruction of a team member; values copied, not changed"
  },
  "setups": {
   "value": {
    "setup_1": "Raw bar in the chuck (25 mm held). Machines the 'front' end = the end that carries the external thread. Facing establishes Z0 (finished front face).",
    "setup_2": "Part reversed; finished surfaces protected. Machines the opposite ('rear') end. The rear facing cut establishes Z0 (finished rear face).",
    "programs": "One separate program per setup. Each setup is simulated on its own in LatheLab (the stock dialog only loads a raw bar).",
    "off_lathe_features": "Features that 2-axis turning cannot produce (off-axis holes, keys, flats) are made later on a 3-axis mill in a secondary setup (Part B route sheet ops 230-250). They are OUT OF SCOPE for the lathe NC programs: list them as such, do not program them."
   },
   "class": "HUMAN_APPROVED",
   "status": "CONFIRMED",
   "source": "02_Process_Plans/lathe_route_sheet.pdf setups 1-2 and ops 230-250; human lathe programs 03_Lathe/setup_01_complete.nc and setup_02_complete.nc (values as used there); approved 2026-11-28 by a team member (Part E) in the Claude Code session"
  },
  "workholding": {
   "value": {
    "setup_1": "3-jaw chuck, 25 mm of the raw bar held",
    "setup_2": "protected chuck arrangement on a finished surface; grip surface and grip length are not specified by the team (accepted)"
   },
   "class": "HUMAN_APPROVED",
   "status": "CONFIRMED",
   "source": "02_Process_Plans/lathe_route_sheet.pdf headers; 02_Process_Plans/tooling_stock_setups.pdf section 1.1; approved 2026-11-28 by a team member (Part E) in the Claude Code session"
  },
  "tools": {
   "value": {
    "turret": [
     {
      "T": "T01",
      "type": "OD turning",
      "name": "OD rough CNMG 80deg R0.8",
      "nose_R": 0.8,
      "tip": 3,
      "insert_angle": 80,
      "approach_angle": 95,
      "reach": 15
     },
     {
      "T": "T02",
      "type": "OD turning",
      "name": "OD finish VNMG 35deg R0.4",
      "nose_R": 0.4,
      "tip": 3,
      "insert_angle": 35,
      "approach_angle": 93,
      "reach": 15
     },
     {
      "T": "T03",
      "type": "OD grooving",
      "name": "OD groove 3 mm",
      "nose_R": 0.2,
      "tip": 3,
      "width": 3,
      "reach": 12
     },
     {
      "T": "T04",
      "type": "OD threading",
      "name": "OD thread 60deg",
      "nose_R": 0.05,
      "tip": 8,
      "thread_angle": 60,
      "reach": 15
     },
     {
      "T": "T05",
      "type": "Drill (on centre)",
      "name": "Drill D13",
      "diameter": 13,
      "point_angle": 118,
      "reach": 70
     },
     {
      "T": "T06",
      "type": "Boring bar (ID)",
      "name": "Boring bar D10 DCMT07 55deg R0.4",
      "nose_R": 0.4,
      "tip": 2,
      "insert_angle": 55,
      "approach_angle": 93,
      "bar_diameter": 10,
      "reach": 80
     },
     {
      "T": "T07",
      "type": "Parting-off",
      "name": "Part-off 3 mm",
      "nose_R": 0.1,
      "tip": 3,
      "width": 3,
      "reach": 30
     },
     {
      "T": "T08",
      "type": "OD turning",
      "name": "OD finish DNMG 55deg R0.4",
      "nose_R": 0.4,
      "tip": 3,
      "insert_angle": 55,
      "approach_angle": 93,
      "reach": 15
     },
     {
      "T": "T09",
      "type": "ID threading",
      "name": "ID thread 60deg",
      "nose_R": 0.05,
      "tip": 6,
      "thread_angle": 60,
      "bar_diameter": 12,
      "reach": 15
     },
     {
      "T": "T10",
      "type": "Drill (on centre)",
      "name": "Centre / spot drill D6 90deg",
      "diameter": 6,
      "point_angle": 90,
      "reach": 10
     },
     {
      "T": "T11",
      "type": "ID grooving",
      "name": "ID groove 3 mm",
      "nose_R": 0.2,
      "tip": 2,
      "width": 3,
      "reach": 60
     },
     {
      "T": "T12",
      "type": "Boring bar (ID)",
      "name": "Boring bar D16 CCMT09 80deg R0.8",
      "nose_R": 0.8,
      "tip": 2,
      "insert_angle": 80,
      "approach_angle": 95,
      "bar_diameter": 16,
      "reach": 80
     }
    ],
    "units": "mm and degrees; reach = max. groove depth / drill flute length / bar length",
    "offsets": "offset number = station (T0101 ... T1212); wear X/Z = 0; offset R/T = nose radius / tip number (used by G41/G42)",
    "note": "Tool table used exactly as configured in LatheLab; no tool was changed for reach (team decision)."
   },
   "class": "HUMAN_APPROVED",
   "status": "CONFIRMED",
   "source": "02_Process_Plans/tooling_stock_setups.pdf (Part B, Team01, 2026-11-24) section 1.3, Figures 2-3 (LatheLab 'Tools & offsets'); 02_Process_Plans/lathe_route_sheet.pdf (Part B, Team01, 2026-11-24) assumptions; approved 2026-11-28 by a team member (Part E) in the Claude Code session"
  },
  "cutting_data": {
   "value": {
    "modes": "constant spindle speed G97 (rpm) as planned; feed per revolution G99 (mm/rev)",
    "per_tool": [
     {
      "T": "T01",
      "use": "facing",
      "rpm": 500,
      "feed_mm_rev": 0.15
     },
     {
      "T": "T01",
      "use": "roughing / shoulders",
      "rpm": 500,
      "feed_mm_rev": "0.15-0.20"
     },
     {
      "T": "T02",
      "use": "straight finishing passes",
      "rpm": 800,
      "feed_mm_rev": 0.1
     },
     {
      "T": "T02",
      "use": "profile / radius finishing",
      "rpm": 500,
      "feed_mm_rev": "0.10-0.15"
     },
     {
      "T": "T04",
      "use": "external threading",
      "rpm": 150,
      "feed_mm_rev": "= thread pitch; several passes + spring pass"
     },
     {
      "T": "T05",
      "use": "drilling, incremental (peck)",
      "rpm": 600,
      "feed_mm_rev": 0.12
     },
     {
      "T": "T06",
      "use": "internal roughing and finishing",
      "rpm": 600,
      "feed_mm_rev": "0.08-0.10"
     },
     {
      "T": "T09",
      "use": "internal threading",
      "rpm": 150,
      "feed_mm_rev": "= thread pitch; several passes"
     },
     {
      "T": "T10",
      "use": "centre / spot drilling, 2 mm deep",
      "rpm": 800,
      "feed_mm_rev": 0.08
     }
    ],
    "depth_of_cut": {
     "external_roughing_radial_mm": 2.5,
     "internal_roughing_radial_mm": 1,
     "finishing_allowance": "roughing leaves 0.5 mm per side for the finishing pass"
    },
    "other_tools": "T03, T07, T08, T11, T12 have no approved cutting data"
   },
   "class": "HUMAN_APPROVED",
   "status": "CONFIRMED",
   "source": "02_Process_Plans/lathe_route_sheet.pdf (Part B, Team01, 2026-11-24) speed/feed columns and assumptions; entered 2026-11-28 on the instruction of a team member; values copied, not changed"
  },
  "safety_clearances": {
   "value": {
    "start_and_approach": "Approach point X110 Z2 (outside the bar, 2 mm in front of the face) before every cut; drilling tools approach on the axis at X0 Z2 and retract to Z5.",
    "threading": "Thread passes start from Z10 to give the carriage room to synchronise.",
    "tool_change": "Before every tool change: return to the machine reference with G28 U0 W0 and stop the spindle (M05); then call the next tool.",
    "rapids": "G00 only outside the material; feed moves (G01) for every cut and for retracts along a machined face."
   },
   "class": "HUMAN_APPROVED",
   "status": "CONFIRMED",
   "source": "human lathe programs 03_Lathe/setup_01_complete.nc and setup_02_complete.nc (values as used there); approved 2026-11-28 by a team member (Part E) in the Claude Code session"
  },
  "simulator_setup": {
   "value": "LatheLab: Stock dialog = Part B stock; Tools & offsets = Part B tools; Program check + Operations + Inspection; Check part only with a correctly configured target",
   "class": "SIMULATOR_SETTING",
   "status": "CONFIRMED",
   "source": "brief 2.5 C2/C4"
  }
 }
}
```

# Controller dialect summary (from the simulator's own reference)
Simulator: LatheLab (static reading of the public source, 2026-11-26).
Supported G-codes: G00, G01, G02, G03, G04, G18, G20, G21, G28, G32, G33, G40, G41, G42, G50, G54, G55, G56, G57, G58, G59, G70, G71, G72, G73, G74, G75, G76, G90, G92, G94, G96, G97, G98, G99
Supported M-codes: M00, M01, M02, M03, M04, M05, M07, M08, M09, M30, M40, M41, M42, M43, M44, M98, M99
Unsupported G-code -> simulator error; unsupported M-code -> ignored.
- X: Absolute position in X - always a DIAMETER on a lathe. X0 is the spindle centre line. (simulator reference)
- Z: Absolute axial position. Z0 is normally the finished front face; negative Z is towards the chuck. (simulator reference)
- U_W: Incremental X (diameter change) / incremental Z. Absolute vs incremental is chosen by the ADDRESS (X/Z vs U/W), not by G90/G91.
- G90: OD/ID turning box cycle (NOT absolute mode). G91 is NOT supported.
- G94_G98_G99: G94 = facing box cycle. G98/G99 = feed per minute / per revolution.
- T: Tool call TttOO, e.g. T0101 = tool 01 with offset 01 (nose radius R and tip T from the offset page)
- G96_G50: G96 constant surface speed should be limited with G50 S.. (warning otherwise)
- threading: G76 multiple threading cycle, G92 single pass, G32 single move; use G97 for threading
- tool_post: slant-bed lathe, turret behind the centre line (rear tool post); G02/G03 as in the usual lathe picture (+X up, +Z right)


# Geometry source
The drawing is attached to this message as an image. No other geometry data is provided.

# What to deliver
(i) the geometric features and dimensions you extracted, (ii) a manufacturing operation sequence with setups, (iii) toolpath assumptions, (iv) operation-labelled NC code for the simulator, plus one consolidated program per setup where appropriate. Keep operations the simulator cannot represent (e.g. off-axis holes on a 2-axis lathe, fillets needing a form/ball tool) in the operation plan and mark them "simulator_supported": false instead of dropping them.

# Required response format
Answer with exactly these sections, in this order, using fenced code blocks exactly as shown so the team's import script can archive them unchanged.

## 1. Recognized features
```json features
{"features": [{"id": "F01", "type": "...", "description": "...", "dimensions": {"<name>_mm": 0.0}, "location": "...", "source": "<drawing view/callout OR manifest feature id>", "confidence": "high|medium|low", "needs_human_verification": true}],
 "unclear_or_missing": [{"item": "...", "why": "...", "affects": ["OP.."]}]}
```

## 2. Operation plan
```json operations
{"setups": [{"id": "S1", "orientation_and_workholding": "...", "work_zero": "...", "operations": [{"id": "OP10", "name": "...", "features": ["F01"], "tool": "T..", "strategy": "roughing|finishing|drilling|...", "spindle": "...", "feed": "...", "depth_of_cut": "...", "simulator_supported": true, "nc_file": "op_10_<name>.nc"}]}],
 "assumptions": ["..."]}
```

## 3. Toolpath assumptions
Bullet list: approach/retract points, step-downs, radial engagement, compensation use, safe heights, why each tool fits the feature.

## 4. NC programs
One block per operation, then one consolidated block per setup. The info string MUST name the file:
```gcode file=op_10_<name>.nc setup=S1 op=OP10
(...)
```
```gcode file=setup_01_complete.nc setup=S1 op=ALL
(...)
```
Comment every block's purpose in parentheses. Use only codes listed as supported in the dialect summary.

## 5. Uncertainty and limitations
Bullet list of everything the team must verify first (geometry gate G1, process gate G2, code gate G3).

=====

# Your original reply (2026-11-28, archived unchanged)

## 1. Recognized features
```json features
{"features": [
 {"id": "F01", "type": "overall_length", "description": "Overall part length between the thread-end face and the spigot-end face", "dimensions": {"length_mm": 210.0}, "location": "S1: Z0 to Z-210 / S2: Z0 to Z-210", "source": "Front view, overall dimension 210", "confidence": "high", "needs_human_verification": true},
 {"id": "F02", "type": "external_thread", "description": "External thread on the front end. Form, designation, class and hand are not given; 60 deg metric form and right-hand assumed. Runs from the thread-end face directly into the R5 fillet; no relief groove is drawn.", "dimensions": {"major_diameter_mm": 50.0, "pitch_mm": 5.0, "thread_length_mm": 125.0, "thread_depth_per_side_mm": null}, "location": "S1: Z0 to Z-125", "source": "Section A-A: radial dimension 25 from the axis to the thread crest (major dia = 2 x 25); front view: callout 5 between two adjacent crests (read as pitch); section A-A: 125", "confidence": "medium", "needs_human_verification": true},
 {"id": "F03", "type": "fillet_concave", "description": "R5 fillet between the thread major diameter and the flange right face (tangent to D50 at Z-125, tangent to the face at D60)", "dimensions": {"radius_mm": 5.0, "start_diameter_mm": 50.0, "end_diameter_mm": 60.0}, "location": "S1: Z-125 to Z-130", "source": "Front view R5 leader at the flange/thread junction; end diameter derived (50 + 2 x 5)", "confidence": "medium", "needs_human_verification": true},
 {"id": "F04", "type": "flange", "description": "Cylindrical flange", "dimensions": {"diameter_mm": 100.0, "thickness_mm": 20.0}, "location": "S1: Z-130 to Z-150 / S2: Z-60 to Z-80 (axial position derived, see unclear_or_missing)", "source": "Left view D100; front view 20 (flange width)", "confidence": "medium", "needs_human_verification": true},
 {"id": "F05", "type": "fillet_concave", "description": "R5 fillet between the D60 body and the flange left face; its tangent edge on the flange face is the D70 circle in the right view", "dimensions": {"radius_mm": 5.0, "start_diameter_mm": 60.0, "end_diameter_mm": 70.0}, "location": "S2: Z-55 to Z-60", "source": "Front view R5 leader at body/flange junction; right view D70 (tangent edge)", "confidence": "medium", "needs_human_verification": true},
 {"id": "F06", "type": "cylinder", "description": "Body diameter between the spigot shoulder and the flange. Length not dimensioned directly; derived as 210 - 20 (spigot) - 20 (flange) - 125 (thread) - 5 (right fillet) = 40, including the left R5 fillet", "dimensions": {"diameter_mm": 60.0, "length_including_fillet_mm": 40.0}, "location": "S2: Z-20 to Z-60", "source": "Right view D60; length derived from the front-view chain 210/20/20 and section 125", "confidence": "medium", "needs_human_verification": true},
 {"id": "F07", "type": "spigot", "description": "Spigot on the rear end, carries the keyway F12", "dimensions": {"diameter_mm": 29.9, "length_mm": 20.0}, "location": "S2: Z0 to Z-20", "source": "Right view D29.9 (end view of the spigot end, first-angle projection); front view 20 (bottom dimension)", "confidence": "medium", "needs_human_verification": true},
 {"id": "F08", "type": "bore", "description": "Blind counterbore in the thread end; flat bottom assumed (section shows a square bottom)", "dimensions": {"diameter_mm": 30.0, "depth_mm": 40.0}, "location": "S1: Z0 to Z-40", "source": "Left view R15 (read as bore radius -> D30); section A-A depth 40", "confidence": "medium", "needs_human_verification": true},
 {"id": "F09", "type": "through_hole", "description": "Axial hole connecting the D30 bore and the internal thread; probably also the core/tap-drill diameter of F10", "dimensions": {"diameter_mm": 13.0}, "location": "S1: Z-40 to Z-168.58 (and as core hole of F10 to Z-210)", "source": "Left view D13; section A-A continuous hole", "confidence": "medium", "needs_human_verification": true},
 {"id": "F10", "type": "internal_thread", "description": "Internal thread in the spigot end. Size, pitch, class and hand are NOT dimensioned; only the depth is given", "dimensions": {"depth_mm": 41.42, "major_diameter_mm": null, "pitch_mm": null}, "location": "S2: Z0 to Z-41.42", "source": "Section A-A: blackened thread region, dimension 41.42 from the spigot-end face", "confidence": "low", "needs_human_verification": true},
 {"id": "F11", "type": "axial_hole_pattern_off_axis", "description": "6 axial holes, 60 deg pitch, on the shoulder face between spigot and D60 body (positions read from the right view). Radial position from dimension 23 (axis to hole centre) -> PCD 46. The 4.1 callout at the shoulder face is read as hole depth.", "dimensions": {"hole_diameter_mm": 3.52, "pcd_mm": 46.0, "count": 6, "depth_mm": 4.1}, "location": "Shoulder face at S2 Z-20", "source": "Right view D3.52 and hole positions; front view radial dimension 23; front view 4.1", "confidence": "low", "needs_human_verification": true},
 {"id": "F12", "type": "keyway", "description": "Keyway on the D29.9 spigot (isometric shows a key/key block); depth, length and axial position not dimensioned", "dimensions": {"width_mm": 7.98, "depth_mm": null, "length_mm": null}, "location": "Spigot, S2 Z0 to Z-20 region, top", "source": "Right view 7.98; isometric view; left view hidden outline", "confidence": "low", "needs_human_verification": true},
 {"id": "F13", "type": "unidentified", "description": "Axial dimension 2 at the spigot-end face; the referenced feature (chamfer on D29.9, thread lead-in or keyway start) cannot be identified", "dimensions": {"axial_mm": 2.0}, "location": "S2: Z0 to Z-2", "source": "Section A-A, dimension 2 (top left)", "confidence": "low", "needs_human_verification": true},
 {"id": "F14", "type": "general_note", "description": "Title block notes: BREAK ALL SHARP EDGES AND REMOVE BURRS; FIRST ANGLE PROJECTION; 'DIMENSIONS ARE IN INCHES' (template text, conflicts with team units mm); tolerance and finish fields empty", "dimensions": {}, "location": "All edges", "source": "Title block", "confidence": "high", "needs_human_verification": true}
],
 "unclear_or_missing": [
  {"item": "Units", "why": "Title block says dimensions are in INCHES; the team configuration says mm (CONFIRMED). mm assumed for every value.", "affects": ["OP10", "OP20", "OP30", "OP40", "OP50", "OP60", "OP70", "OP80", "OP110", "OP120", "OP130", "OP140", "OP150"]},
  {"item": "External thread specification (F02)", "why": "No designation, class, hand or thread form. Pitch 5 read from a callout between crests. Major D50 comes from a radial dimension (25). Thread depth 3.067 per side assumed from the 60 deg metric profile (0.6134 x P).", "affects": ["OP20", "OP30", "OP80"]},
  {"item": "Thread run-out / relief (F02, F03)", "why": "Thread length 125 ends exactly at the R5 fillet; no undercut or relief groove. A 5 mm pitch tool cannot thread fully up to the fillet without cutting into it. The thread end is programmed at Z-122 as an assumption.", "affects": ["OP80"]},
  {"item": "Axial position of the flange and length of the D60 body (F04, F06)", "why": "Not dimensioned directly. Derived from 210 - 20 - 20 - 125 - 5, assuming the 125 extension line sits on the R5 tangent point.", "affects": ["OP20", "OP30", "OP120", "OP130"]},
  {"item": "Bore F08 diameter", "why": "Given only as R15 on a full circle in the end view (read as D30). Tolerance unknown; bottom shape assumed flat.", "affects": ["OP60", "OP70"]},
  {"item": "Spigot F07 tolerance", "why": "D29.9 looks like a fit diameter, but no tolerance is given.", "affects": ["OP120", "OP130"]},
  {"item": "Internal thread F10", "why": "Major diameter, pitch and class missing; only depth 41.42.", "affects": ["OP150", "OP160"]},
  {"item": "Dimension 2 (F13)", "why": "Referenced feature not identifiable; not programmed.", "affects": ["OP110", "OP130"]},
  {"item": "Holes F11", "why": "Depth 4.1 is an interpretation; angular orientation relative to the keyway not dimensioned; hole count and pattern read from the views, not from a callout.", "affects": ["OP240"]},
  {"item": "Keyway F12", "why": "Only the width 7.98 is given. Depth, length and axial position are missing, and it is unclear whether the isometric block is a fitted key.", "affects": ["OP230"]},
  {"item": "Chamfers and edge breaks", "why": "Only the general note 'break all sharp edges'. No chamfer sizes, including the thread start chamfer.", "affects": ["OP30", "OP80", "OP130", "OP250"]},
  {"item": "Tolerances and surface finish", "why": "Tolerance block and finish fields are empty.", "affects": ["OP30", "OP70", "OP130"]}
 ]}
```

## 2. Operation plan
```json operations
{"setups": [
 {"id": "S1", "orientation_and_workholding": "Raw bar D105 x 240 in 3-jaw chuck, 25 mm held (215 mm stick-out). Front = thread end.", "work_zero": "X0 spindle centre line (X = diameter), Z0 finished thread-end face, -Z towards the chuck; raw face at Z+1", "operations": [
  {"id": "OP10", "name": "Face front end to Z0", "features": ["F01"], "tool": "T01", "strategy": "facing (G94 box cycle, 1 pass 1.0 mm)", "spindle": "G97 S500 M03", "feed": "G99 F0.15", "depth_of_cut": "1.0 mm axial", "simulator_supported": true, "nc_file": "op_10_face_front.nc"},
  {"id": "OP20", "name": "Rough OD profile: D50, R5, flange right face, D100", "features": ["F02", "F03", "F04"], "tool": "T01", "strategy": "roughing (G71 type I)", "spindle": "G97 S500 M03", "feed": "G99 F0.2", "depth_of_cut": "2.5 mm radial; leaves 0.5 mm per side (U1.0 dia, W0.5)", "simulator_supported": true, "nc_file": "op_20_rough_od.nc"},
  {"id": "OP30", "name": "Finish OD profile", "features": ["F02", "F03", "F04"], "tool": "T02", "strategy": "finishing contour with G42", "spindle": "G97 S500 M03 (profile/radius data)", "feed": "G99 F0.1", "depth_of_cut": "0.5 mm per side", "simulator_supported": true, "nc_file": "op_30_finish_od.nc"},
  {"id": "OP40", "name": "Centre/spot drill front", "features": ["F09"], "tool": "T10", "strategy": "drilling", "spindle": "G97 S800 M03", "feed": "G99 F0.08", "depth_of_cut": "2 mm deep", "simulator_supported": true, "nc_file": "op_40_centre_drill.nc"},
  {"id": "OP50", "name": "Peck drill D13 from front to Z-65 (pilot for bore, first part of through hole)", "features": ["F08", "F09"], "tool": "T05", "strategy": "drilling, peck 10 mm with full retract", "spindle": "G97 S600 M03", "feed": "G99 F0.12", "depth_of_cut": "10 mm pecks, tip to Z-65 (flute length 70)", "simulator_supported": true, "nc_file": "op_50_drill_d13.nc"},
  {"id": "OP60", "name": "Rough bore D30 x 40", "features": ["F08"], "tool": "T06", "strategy": "roughing (G90 ID box cycle, 8 passes)", "spindle": "G97 S600 M03", "feed": "G99 F0.10", "depth_of_cut": "1.0 mm radial; to D29.0 / Z-39.5", "simulator_supported": true, "nc_file": "op_60_rough_bore.nc"},
  {"id": "OP70", "name": "Finish bore D30 x 40 and bore bottom", "features": ["F08"], "tool": "T06", "strategy": "finishing contour with G41", "spindle": "G97 S600 M03", "feed": "G99 F0.08", "depth_of_cut": "0.5 mm per side", "simulator_supported": true, "nc_file": "op_70_finish_bore.nc"},
  {"id": "OP80", "name": "External thread D50 x P5 (assumed metric 60 deg)", "features": ["F02"], "tool": "T04", "strategy": "threading (G76 multi-pass + 2 spring passes)", "spindle": "G97 S150 M03", "feed": "F5.0 (= pitch)", "depth_of_cut": "first pass 0.7 mm, decreasing, min 0.1 mm; total 3.067 mm per side", "simulator_supported": true, "nc_file": "op_80_thread_ext.nc"}
 ]},
 {"id": "S2", "orientation_and_workholding": "Part reversed, protected chuck arrangement on a finished surface (grip surface/length not specified by the team, accepted). Simulated with a fresh raw bar D105 x 240, 25 held.", "work_zero": "X0 spindle centre line, Z0 finished spigot-end (rear) face, -Z towards the chuck; S2 Z = -210 - S1 Z", "operations": [
  {"id": "OP110", "name": "Face rear end to Z0 (sets length 210)", "features": ["F01"], "tool": "T01", "strategy": "facing (G94, 1 pass on simulated stock)", "spindle": "G97 S500 M03", "feed": "G99 F0.15", "depth_of_cut": "1.0 mm axial in simulation; real excess about 29 mm, see assumptions", "simulator_supported": true, "nc_file": "op_110_face_rear.nc"},
  {"id": "OP120", "name": "Rough OD rear: spigot D29.9, shoulder, D60, R5, flange left face", "features": ["F05", "F06", "F07"], "tool": "T01", "strategy": "roughing (G71 type I)", "spindle": "G97 S500 M03", "feed": "G99 F0.2", "depth_of_cut": "2.5 mm radial; leaves 0.5 mm per side", "simulator_supported": true, "nc_file": "op_120_rough_od_rear.nc"},
  {"id": "OP130", "name": "Finish OD rear profile", "features": ["F05", "F06", "F07"], "tool": "T02", "strategy": "finishing contour with G42", "spindle": "G97 S500 M03", "feed": "G99 F0.1", "depth_of_cut": "0.5 mm per side", "simulator_supported": true, "nc_file": "op_130_finish_od_rear.nc"},
  {"id": "OP140", "name": "Centre/spot drill rear", "features": ["F09", "F10"], "tool": "T10", "strategy": "drilling", "spindle": "G97 S800 M03", "feed": "G99 F0.08", "depth_of_cut": "2 mm deep", "simulator_supported": true, "nc_file": "op_140_centre_drill_rear.nc"},
  {"id": "OP150", "name": "Peck drill D13 from rear to Z-65 (core hole for F10, second part of through hole)", "features": ["F09", "F10"], "tool": "T05", "strategy": "drilling, peck 10 mm with full retract", "spindle": "G97 S600 M03", "feed": "G99 F0.12", "depth_of_cut": "10 mm pecks, tip to Z-65", "simulator_supported": true, "nc_file": "op_150_drill_d13_rear.nc"},
  {"id": "OP160", "name": "Internal thread in spigot end, 41.42 deep - BLOCKED", "features": ["F10"], "tool": "T09", "strategy": "threading (G76 internal) - not programmed", "spindle": "G97 S150 M03 (approved data)", "feed": "= pitch (unknown)", "depth_of_cut": "unknown", "simulator_supported": true, "status": "BLOCKED_NO_NC: thread size/pitch missing; T09 reach 15 < 41.42; T09 bar D12 cannot work inside a D13 core hole", "nc_file": null},
  {"id": "OP170", "name": "Complete D13 through hole between the two drilled ends - BLOCKED", "features": ["F09"], "tool": "T05", "strategy": "drilling - not programmed", "spindle": "-", "feed": "-", "depth_of_cut": "-", "simulator_supported": true, "status": "BLOCKED_NO_NC: T05 flute length 70; full-diameter hole reaches only S1 Z-61.1 (OP50) and S1 Z-148.9 (OP150); about 88 mm remain undrilled", "nc_file": null}
 ]},
 {"id": "S3_OFF_LATHE", "orientation_and_workholding": "3-axis mill secondary setup (team route sheet ops 230-250) - OUT OF SCOPE for the lathe programs", "work_zero": "defined by the milling team", "operations": [
  {"id": "OP230", "name": "Keyway 7.98 wide on spigot D29.9", "features": ["F12"], "tool": "milling (not in lathe tool table)", "strategy": "slot milling", "spindle": "-", "feed": "-", "depth_of_cut": "keyway depth unknown", "simulator_supported": false, "status": "OUT_OF_SCOPE_MILL", "nc_file": null},
  {"id": "OP240", "name": "6 x D3.52 holes on PCD 46 in shoulder face, depth 4.1 (assumed)", "features": ["F11"], "tool": "milling/drilling (not in lathe tool table)", "strategy": "off-axis drilling", "spindle": "-", "feed": "-", "depth_of_cut": "-", "simulator_supported": false, "status": "OUT_OF_SCOPE_MILL", "nc_file": null},
  {"id": "OP250", "name": "Break all sharp edges and deburr (general note)", "features": ["F14"], "tool": "manual", "strategy": "deburring", "spindle": "-", "feed": "-", "depth_of_cut": "-", "simulator_supported": false, "status": "MANUAL_NOT_PROGRAMMED", "nc_file": null}
 ]}
],
 "assumptions": [
  "All dimensions in mm (team configuration) despite the 'inches' text in the title block.",
  "Thread major turned to nominal D50, not undersized; thread class unknown.",
  "External thread is metric 60 deg right-hand, P5: depth 0.6134 x 5 = 3.067 per side, minor dia 43.87.",
  "Thread ends at Z-122 (3 mm short of the fillet tangent) because no relief groove is drawn; the last turn is incomplete.",
  "Flange right face at S1 Z-130 and D60 body 40 long are derived values (see unclear_or_missing).",
  "Flange OD D100 is finished completely in S1 (turned to Z-152, 2 mm past the flange left face); S2 does not touch D100.",
  "Bore F08 = D30 with a flat bottom at Z-40.",
  "D13 is used as pilot for the bore and as core hole for the internal thread; drill tip depth limited to 65 mm (5 mm margin under the 70 mm flute length).",
  "T06 (bar D10) can enter the D13 pilot hole for the first G90 pass at D15; minimum bore diameter of T06 is not given in the tool table.",
  "Whole finishing contours run at the 'profile/radius' data (500 rpm, 0.1 mm/rev) because each contour contains an R5 radius.",
  "Bore cutting data: 0.10 mm/rev roughing, 0.08 mm/rev finishing (inside the approved 0.08-0.10 range).",
  "Roughing feed 0.20 mm/rev (upper end of the approved 0.15-0.20 range).",
  "Drill retracts on the spindle axis use G00: a drill retracting along its own axis is not read as a retract 'along a machined face'. Team to confirm.",
  "S2 is simulated on a fresh raw bar with the face at Z+1, as stated by the team. The real part carries about 29 mm extra length at the rear (240 - 210 - 1) that must be removed before OP110.",
  "No chamfers are programmed; edges are broken manually (OP250).",
  "Coolant M08/M09 is programmed for C45; LatheLab may ignore it."
 ]}
```

## 3. Toolpath assumptions
- **Approach and retract.** Every cutting tool rapids to X110 Z2 first (outside the D105 bar, 2 mm in front of the face).
  - Drills (T10, T05) position at X0 Z5, then Z2 on the axis, and retract to Z5.
  - The boring bar goes X110 Z2 → X12 Z2 (inside the D13 pilot), and leaves via Z5 → X110.
  - The threading tool goes X110 Z2 → Z10 → X56 Z10, giving 2 pitches of run-up for synchronisation.
- **Tool changes and rapids.** Before every tool change: M09, G28 U0 W0, M05, then the T call. G00 is used only in air, inside an already drilled hole on the axis, or inside a roughed bore.
- **Facing (T01, G94).** One pass from Z+1 to Z0, across to X0. The centre nub left by the nose radius is removed later by drilling.
- **External roughing (T01, G71 type I).**
  - 2.5 mm radial steps with 0.5 mm retract, leaving U1.0 (0.5 mm per side) and W0.5 on faces.
  - Both profiles are monotonic (X only increases towards the chuck), as type I requires.
  - S1 profile: D50 to Z-125 → G02 R5 → D60 → face up to D100 → D100 to Z-152 → X106 (above stock).
  - S2 profile: D29.9 to Z-20 → face to D60 → D60 to Z-55 → G02 R5 → D70 → face up to X106.
  - The CNMG 80° R0.8 is a strong roughing insert, and its 95° approach angle allows the square shoulders.
- **External finishing (T02, explicit G01/G02 contour).**
  - G42 is switched on with a 60 mm or 70 mm radial move in front of the face, and G40 on the retract to X110.
  - The VNMG 35° R0.4 has enough back clearance to climb the concave R5 fillets and the shoulder faces. Nose radius 0.4 < R5, so the fillets are produced exactly with compensation (tip 3).
  - Arc direction: in the +X up / +Z right picture, both fillets run clockwise (from the cylinder tangent up to the face tangent), so they are programmed as G02.
- **Centre drilling (T10).** 2 mm deep, which gives a spot of about D4 for D13 drill location.
- **Drilling (T05).** Pecks of 10 mm (≈0.8 D) with full retract to Z5 for chip clearing. Re-entry is a rapid to 0.5 mm above the previous depth. Tip depth Z-65, full diameter to about Z-61.1.
- **Internal roughing (T06, G90 ID box cycle).**
  - Start point X12 Z2. Passes X15 → X29 in 2 mm diameter steps (1.0 mm radial), to Z-39.5.
  - Each cycle retracts inward at feed along the bore bottom plane and returns to Z2 inside the D13 pilot (tip at radius 6 < 6.5).
- **Internal finishing (T06).**
  - G41 on (tip 2, ID turning towards the chuck). Wall at D30 to Z-40, then the bottom face inward to X12.5 (inside the D13 hole edge).
  - Feed retract 0.5 mm off the bottom, G40, then rapid out at X12 on the axis side.
  - The D10 bar with 80 mm reach covers the 40 mm depth; the 55° DCMT reaches the square bottom corner.
- **Threading (T04, G76 two-block form).**
  - P020060: 2 finishing (spring) passes, no pull-out chamfer, 60° profile. Q100 = minimum cut 0.1 mm. R0.05 = finishing allowance.
  - Second block: X43.87 Z-122.0, P3067 = thread height 3.067 mm, Q700 = first cut 0.7 mm, F5.0.
  - G97 S150 gives 750 mm/min axial feed, well inside the 12000 mm/min rapid limit.
- **Compensation.** Used only on the finishing contours (OP30, OP70, OP130); G40 is active for all cycles (G71, G90, G94, G76) and drilling.
- **Speeds.** Constant rpm (G97) everywhere, as planned by the team. All speeds ≤ 800 rpm, so far below the 4000 rpm limit; no G50 is needed because G96 is not used.

## 4. NC programs
```gcode file=op_10_face_front.nc setup=S1 op=OP10
(OP10 - S1 - FACE THREAD END TO Z0 - T01 CNMG 80DEG R0.8)
(RAW BAR D105, RAW FACE AT Z+1, Z0 = FINISHED FRONT FACE)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0101 (T01 OD ROUGH, OFFSET 01)
G97 S500 M03 (CONSTANT 500 RPM, SPINDLE CW)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT OUTSIDE BAR)
G94 X0.0 Z0.0 F0.15 (FACING BOX CYCLE, ONE PASS 1.0 MM TO Z0)
G00 X110.0 Z2.0 (BACK AT APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_20_rough_od.nc setup=S1 op=OP20
(OP20 - S1 - ROUGH OD PROFILE - T01 CNMG 80DEG R0.8)
(D50 TO Z-125, R5 FILLET, FLANGE FACE Z-130, D100 TO Z-152)
(LEAVES 0.5 MM PER SIDE: U1.0 ON DIAMETER, W0.5 ON FACES)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0101 (T01 OD ROUGH)
G97 S500 M03 (CONSTANT 500 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT = CYCLE START POINT)
G71 U2.5 R0.5 (RADIAL DEPTH 2.5 MM, RETRACT 0.5 MM)
G71 P100 Q150 U1.0 W0.5 F0.2 (PROFILE N100-N150, FINISH ALLOWANCE, FEED 0.2)
N100 G00 X50.0 (PROFILE START: THREAD MAJOR D50)
N110 G01 Z-125.0 (D50 TO FILLET TANGENT POINT)
N120 G02 X60.0 Z-130.0 R5.0 (CONCAVE R5 FILLET TO FLANGE RIGHT FACE)
N130 G01 X100.0 (FLANGE RIGHT FACE UP TO D100)
N140 G01 Z-152.0 (FLANGE OD D100, 2 MM PAST FLANGE LEFT FACE)
N150 G01 X106.0 (PROFILE END ABOVE STOCK D105)
G00 X110.0 Z2.0 (BACK AT APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_30_finish_od.nc setup=S1 op=OP30
(OP30 - S1 - FINISH OD PROFILE - T02 VNMG 35DEG R0.4 - G42 TIP 3)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0202 (T02 OD FINISH)
G97 S500 M03 (500 RPM - PROFILE/RADIUS FINISHING DATA)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G42 G00 X50.0 Z2.0 (NOSE RADIUS COMP ON, MOVE IN AIR IN FRONT OF FACE)
G01 Z-125.0 F0.1 (FINISH THREAD MAJOR D50)
G02 X60.0 Z-130.0 R5.0 (FINISH R5 FILLET)
G01 X100.0 (FINISH FLANGE RIGHT FACE)
G01 Z-152.0 (FINISH FLANGE OD D100)
G01 X106.0 (FEED OUT ABOVE STOCK)
G40 G00 X110.0 (COMP OFF, CLEAR OF BAR)
G00 Z2.0 (RETURN OUTSIDE MATERIAL)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_40_centre_drill.nc setup=S1 op=OP40
(OP40 - S1 - CENTRE/SPOT DRILL 2 MM DEEP - T10 D6 90DEG)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T1010 (T10 SPOT DRILL)
G97 S800 M03 (800 RPM)
M08 (COOLANT ON)
G00 X0.0 Z5.0 (ON AXIS, CLEAR OF FACE)
G00 Z2.0 (DRILL APPROACH POINT X0 Z2)
G01 Z-2.0 F0.08 (SPOT 2 MM DEEP)
G00 Z5.0 (RETRACT ON AXIS)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_50_drill_d13.nc setup=S1 op=OP50
(OP50 - S1 - PECK DRILL D13 TO Z-65 TIP - T05 D13 118DEG)
(DEPTH LIMITED BY 70 MM FLUTE LENGTH - THROUGH HOLE NOT COMPLETE, SEE OP170)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0505 (T05 DRILL D13)
G97 S600 M03 (600 RPM)
M08 (COOLANT ON)
G00 X0.0 Z5.0 (ON AXIS, CLEAR OF FACE)
G00 Z2.0 (DRILL APPROACH POINT)
G01 Z-10.0 F0.12 (PECK 1)
G00 Z5.0 (CHIP CLEARING RETRACT)
G00 Z-9.5 (RAPID BACK TO 0.5 ABOVE BOTTOM)
G01 Z-20.0 (PECK 2)
G00 Z5.0
G00 Z-19.5
G01 Z-30.0 (PECK 3)
G00 Z5.0
G00 Z-29.5
G01 Z-40.0 (PECK 4)
G00 Z5.0
G00 Z-39.5
G01 Z-50.0 (PECK 5)
G00 Z5.0
G00 Z-49.5
G01 Z-60.0 (PECK 6)
G00 Z5.0
G00 Z-59.5
G01 Z-65.0 (PECK 7 - FINAL TIP DEPTH)
G00 Z5.0 (RETRACT ON AXIS)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_60_rough_bore.nc setup=S1 op=OP60
(OP60 - S1 - ROUGH BORE D30 X 40 - T06 BAR D10 DCMT R0.4)
(FROM D13 PILOT TO D29.0 / Z-39.5, 1.0 MM RADIAL PER PASS)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0606 (T06 BORING BAR D10)
G97 S600 M03 (600 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G00 X12.0 Z2.0 (CYCLE START INSIDE D13 PILOT, IN FRONT OF FACE)
G90 X15.0 Z-39.5 F0.1 (ID BOX CYCLE PASS 1)
G90 X17.0 Z-39.5 (PASS 2)
G90 X19.0 Z-39.5 (PASS 3)
G90 X21.0 Z-39.5 (PASS 4)
G90 X23.0 Z-39.5 (PASS 5)
G90 X25.0 Z-39.5 (PASS 6)
G90 X27.0 Z-39.5 (PASS 7)
G90 X29.0 Z-39.5 (PASS 8 - LEAVES 0.5 PER SIDE)
G00 Z5.0 (CLEAR OF FACE AT X12)
G00 X110.0 (OUTSIDE BAR)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_70_finish_bore.nc setup=S1 op=OP70
(OP70 - S1 - FINISH BORE D30 X 40 AND BOTTOM - T06 - G41 TIP 2)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0606 (T06 BORING BAR D10)
G97 S600 M03 (600 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G00 X12.0 Z2.0 (ON PILOT DIAMETER IN FRONT OF FACE)
G41 G00 X30.0 Z2.0 (NOSE RADIUS COMP ON - ID)
G01 Z-40.0 F0.08 (FINISH BORE WALL D30)
G01 X12.5 (FINISH FLAT BOTTOM INTO D13 HOLE)
G01 Z-39.5 (FEED RETRACT OFF BOTTOM FACE)
G40 G00 X12.0 Z-39.0 (COMP OFF INSIDE D13 PILOT)
G00 Z5.0 (RAPID OUT INSIDE CLEARED BORE)
G00 X110.0 (OUTSIDE BAR)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_80_thread_ext.nc setup=S1 op=OP80
(OP80 - S1 - EXTERNAL THREAD D50 X P5 ASSUMED METRIC 60DEG RH - T04)
(THREAD END Z-122 ASSUMED: NO RELIEF GROOVE, R5 FILLET STARTS AT Z-125)
(DEPTH 3.067 PER SIDE = 0.6134 X P, MINOR D43.87)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0404 (T04 OD THREAD 60DEG)
G97 S150 M03 (CONSTANT 150 RPM FOR THREADING)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G00 Z10.0 (THREAD RUN-UP START Z10)
G00 X56.0 (CYCLE START ABOVE MAJOR DIAMETER)
G76 P020060 Q100 R0.05 (2 SPRING PASSES, NO CHAMFER, 60DEG, MIN CUT 0.1, FIN 0.05)
G76 X43.87 Z-122.0 P3067 Q700 F5.0 (MINOR DIA, END, HEIGHT UM, FIRST CUT UM, PITCH)
G00 X110.0 (CLEAR OF BAR)
G00 Z2.0 (BACK TO APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=setup_01_complete.nc setup=S1 op=ALL
(SETUP_01_COMPLETE - APSD-LATHE - S1 THREAD END - SIMULATION-ONLY CANDIDATE)
(STOCK D105 X 240 C45, 25 MM HELD, Z0 = FINISHED FRONT FACE, RAW FACE Z+1)
(X = DIAMETER. ALL VALUES PENDING TEAM GATES G1 G2 G3)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE)
(=== OP10 FACE FRONT - T01 ===)
T0101 (T01 OD ROUGH CNMG R0.8)
G97 S500 M03 (500 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G94 X0.0 Z0.0 F0.15 (FACE TO Z0)
(=== OP20 ROUGH OD - T01 SAME TOOL ===)
G00 X110.0 Z2.0 (CYCLE START POINT)
G71 U2.5 R0.5 (RADIAL DEPTH 2.5, RETRACT 0.5)
G71 P100 Q150 U1.0 W0.5 F0.2 (LEAVE 0.5 PER SIDE)
N100 G00 X50.0 (THREAD MAJOR D50)
N110 G01 Z-125.0 (TO FILLET TANGENT)
N120 G02 X60.0 Z-130.0 R5.0 (R5 FILLET)
N130 G01 X100.0 (FLANGE RIGHT FACE)
N140 G01 Z-152.0 (FLANGE OD D100)
N150 G01 X106.0 (ABOVE STOCK)
G00 X110.0 Z2.0 (APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (REFERENCE BEFORE TOOL CHANGE)
M05 (SPINDLE STOP)
(=== OP30 FINISH OD - T02 ===)
T0202 (T02 OD FINISH VNMG R0.4)
G97 S500 M03 (500 RPM PROFILE DATA)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G42 G00 X50.0 Z2.0 (COMP ON)
G01 Z-125.0 F0.1 (D50)
G02 X60.0 Z-130.0 R5.0 (R5 FILLET)
G01 X100.0 (FLANGE RIGHT FACE)
G01 Z-152.0 (D100)
G01 X106.0 (FEED OUT)
G40 G00 X110.0 (COMP OFF)
G00 Z2.0 (APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (REFERENCE BEFORE TOOL CHANGE)
M05 (SPINDLE STOP)
(=== OP40 CENTRE DRILL - T10 ===)
T1010 (T10 SPOT DRILL D6)
G97 S800 M03 (800 RPM)
M08 (COOLANT ON)
G00 X0.0 Z5.0 (ON AXIS)
G00 Z2.0 (DRILL APPROACH POINT)
G01 Z-2.0 F0.08 (SPOT 2 MM)
G00 Z5.0 (RETRACT)
M09 (COOLANT OFF)
G28 U0 W0 (REFERENCE BEFORE TOOL CHANGE)
M05 (SPINDLE STOP)
(=== OP50 PECK DRILL D13 TO Z-65 - T05 ===)
T0505 (T05 DRILL D13)
G97 S600 M03 (600 RPM)
M08 (COOLANT ON)
G00 X0.0 Z5.0 (ON AXIS)
G00 Z2.0 (DRILL APPROACH POINT)
G01 Z-10.0 F0.12 (PECK 1)
G00 Z5.0
G00 Z-9.5
G01 Z-20.0 (PECK 2)
G00 Z5.0
G00 Z-19.5
G01 Z-30.0 (PECK 3)
G00 Z5.0
G00 Z-29.5
G01 Z-40.0 (PECK 4)
G00 Z5.0
G00 Z-39.5
G01 Z-50.0 (PECK 5)
G00 Z5.0
G00 Z-49.5
G01 Z-60.0 (PECK 6)
G00 Z5.0
G00 Z-59.5
G01 Z-65.0 (PECK 7 FINAL)
G00 Z5.0 (RETRACT)
M09 (COOLANT OFF)
G28 U0 W0 (REFERENCE BEFORE TOOL CHANGE)
M05 (SPINDLE STOP)
(=== OP60 ROUGH BORE D30 X 40 - T06 ===)
T0606 (T06 BORING BAR D10)
G97 S600 M03 (600 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G00 X12.0 Z2.0 (CYCLE START IN PILOT)
G90 X15.0 Z-39.5 F0.1 (PASS 1)
G90 X17.0 Z-39.5 (PASS 2)
G90 X19.0 Z-39.5 (PASS 3)
G90 X21.0 Z-39.5 (PASS 4)
G90 X23.0 Z-39.5 (PASS 5)
G90 X25.0 Z-39.5 (PASS 6)
G90 X27.0 Z-39.5 (PASS 7)
G90 X29.0 Z-39.5 (PASS 8)
(=== OP70 FINISH BORE - T06 SAME TOOL ===)
G41 G00 X30.0 Z2.0 (COMP ON - ID)
G01 Z-40.0 F0.08 (BORE WALL D30)
G01 X12.5 (FLAT BOTTOM)
G01 Z-39.5 (FEED RETRACT OFF BOTTOM)
G40 G00 X12.0 Z-39.0 (COMP OFF)
G00 Z5.0 (OUT OF BORE)
G00 X110.0 (OUTSIDE BAR)
M09 (COOLANT OFF)
G28 U0 W0 (REFERENCE BEFORE TOOL CHANGE)
M05 (SPINDLE STOP)
(=== OP80 EXTERNAL THREAD D50 X P5 - T04 ===)
T0404 (T04 OD THREAD 60DEG)
G97 S150 M03 (150 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G00 Z10.0 (THREAD RUN-UP)
G00 X56.0 (CYCLE START)
G76 P020060 Q100 R0.05 (2 SPRING PASSES, 60DEG)
G76 X43.87 Z-122.0 P3067 Q700 F5.0 (THREAD TO Z-122)
G00 X110.0 (CLEAR)
G00 Z2.0 (APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF SETUP 1)
```

```gcode file=op_110_face_rear.nc setup=S2 op=OP110
(OP110 - S2 - FACE SPIGOT END TO Z0, SETS LENGTH 210 - T01)
(SIMULATED ON RAW BAR WITH FACE AT Z+1. REAL PART HAS ABOUT 29 MM EXTRA - SEE SECTION 5)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0101 (T01 OD ROUGH)
G97 S500 M03 (500 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G94 X0.0 Z0.0 F0.15 (FACING BOX CYCLE TO Z0)
G00 X110.0 Z2.0 (APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_120_rough_od_rear.nc setup=S2 op=OP120
(OP120 - S2 - ROUGH OD REAR: D29.9 SPIGOT, SHOULDER, D60, R5, FLANGE LEFT FACE - T01)
(LEAVES 0.5 MM PER SIDE)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0101 (T01 OD ROUGH)
G97 S500 M03 (500 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT = CYCLE START POINT)
G71 U2.5 R0.5 (RADIAL DEPTH 2.5, RETRACT 0.5)
G71 P200 Q250 U1.0 W0.5 F0.2 (PROFILE N200-N250, FINISH ALLOWANCE)
N200 G00 X29.9 (SPIGOT D29.9)
N210 G01 Z-20.0 (SPIGOT LENGTH 20)
N220 G01 X60.0 (SHOULDER FACE UP TO D60)
N230 G01 Z-55.0 (D60 BODY TO FILLET TANGENT)
N240 G02 X70.0 Z-60.0 R5.0 (CONCAVE R5 FILLET TO FLANGE LEFT FACE)
N250 G01 X106.0 (FLANGE LEFT FACE, END ABOVE STOCK)
G00 X110.0 Z2.0 (APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_130_finish_od_rear.nc setup=S2 op=OP130
(OP130 - S2 - FINISH OD REAR PROFILE - T02 VNMG R0.4 - G42 TIP 3)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0202 (T02 OD FINISH)
G97 S500 M03 (500 RPM PROFILE DATA)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G42 G00 X29.9 Z2.0 (COMP ON, IN AIR IN FRONT OF FACE)
G01 Z-20.0 F0.1 (FINISH SPIGOT D29.9)
G01 X60.0 (FINISH SHOULDER FACE)
G01 Z-55.0 (FINISH D60 BODY)
G02 X70.0 Z-60.0 R5.0 (FINISH R5 FILLET)
G01 X106.0 (FINISH FLANGE LEFT FACE, FEED OUT ABOVE STOCK)
G40 G00 X110.0 (COMP OFF)
G00 Z2.0 (APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_140_centre_drill_rear.nc setup=S2 op=OP140
(OP140 - S2 - CENTRE/SPOT DRILL 2 MM DEEP - T10)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T1010 (T10 SPOT DRILL D6)
G97 S800 M03 (800 RPM)
M08 (COOLANT ON)
G00 X0.0 Z5.0 (ON AXIS)
G00 Z2.0 (DRILL APPROACH POINT)
G01 Z-2.0 F0.08 (SPOT 2 MM)
G00 Z5.0 (RETRACT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=op_150_drill_d13_rear.nc setup=S2 op=OP150
(OP150 - S2 - PECK DRILL D13 TO Z-65 TIP - CORE HOLE FOR INTERNAL THREAD - T05)
(INTERNAL THREAD OP160 AND HOLE COMPLETION OP170 ARE BLOCKED - NOT PROGRAMMED)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE BEFORE TOOL CALL)
T0505 (T05 DRILL D13)
G97 S600 M03 (600 RPM)
M08 (COOLANT ON)
G00 X0.0 Z5.0 (ON AXIS)
G00 Z2.0 (DRILL APPROACH POINT)
G01 Z-10.0 F0.12 (PECK 1)
G00 Z5.0
G00 Z-9.5
G01 Z-20.0 (PECK 2)
G00 Z5.0
G00 Z-19.5
G01 Z-30.0 (PECK 3)
G00 Z5.0
G00 Z-29.5
G01 Z-40.0 (PECK 4)
G00 Z5.0
G00 Z-39.5
G01 Z-50.0 (PECK 5)
G00 Z5.0
G00 Z-49.5
G01 Z-60.0 (PECK 6)
G00 Z5.0
G00 Z-59.5
G01 Z-65.0 (PECK 7 FINAL)
G00 Z5.0 (RETRACT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF PROGRAM)
```

```gcode file=setup_02_complete.nc setup=S2 op=ALL
(SETUP_02_COMPLETE - APSD-LATHE - S2 SPIGOT END - SIMULATION-ONLY CANDIDATE)
(PART REVERSED, Z0 = FINISHED REAR FACE. SIMULATED ON RAW BAR D105 X 240, FACE Z+1)
(OP160 INTERNAL THREAD AND OP170 HOLE COMPLETION BLOCKED - NOT IN THIS PROGRAM)
G21 G18 G40 G99 (METRIC, XZ PLANE, COMP OFF, FEED PER REV)
G28 U0 W0 (MACHINE REFERENCE)
(=== OP110 FACE REAR - T01 ===)
T0101 (T01 OD ROUGH CNMG R0.8)
G97 S500 M03 (500 RPM)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G94 X0.0 Z0.0 F0.15 (FACE TO Z0)
(=== OP120 ROUGH OD REAR - T01 SAME TOOL ===)
G00 X110.0 Z2.0 (CYCLE START POINT)
G71 U2.5 R0.5 (RADIAL DEPTH 2.5, RETRACT 0.5)
G71 P200 Q250 U1.0 W0.5 F0.2 (LEAVE 0.5 PER SIDE)
N200 G00 X29.9 (SPIGOT D29.9)
N210 G01 Z-20.0 (SPIGOT LENGTH 20)
N220 G01 X60.0 (SHOULDER FACE)
N230 G01 Z-55.0 (D60 BODY)
N240 G02 X70.0 Z-60.0 R5.0 (R5 FILLET)
N250 G01 X106.0 (FLANGE LEFT FACE)
G00 X110.0 Z2.0 (APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (REFERENCE BEFORE TOOL CHANGE)
M05 (SPINDLE STOP)
(=== OP130 FINISH OD REAR - T02 ===)
T0202 (T02 OD FINISH VNMG R0.4)
G97 S500 M03 (500 RPM PROFILE DATA)
M08 (COOLANT ON)
G00 X110.0 Z2.0 (APPROACH POINT)
G42 G00 X29.9 Z2.0 (COMP ON)
G01 Z-20.0 F0.1 (SPIGOT D29.9)
G01 X60.0 (SHOULDER FACE)
G01 Z-55.0 (D60 BODY)
G02 X70.0 Z-60.0 R5.0 (R5 FILLET)
G01 X106.0 (FLANGE LEFT FACE, FEED OUT)
G40 G00 X110.0 (COMP OFF)
G00 Z2.0 (APPROACH POINT)
M09 (COOLANT OFF)
G28 U0 W0 (REFERENCE BEFORE TOOL CHANGE)
M05 (SPINDLE STOP)
(=== OP140 CENTRE DRILL - T10 ===)
T1010 (T10 SPOT DRILL D6)
G97 S800 M03 (800 RPM)
M08 (COOLANT ON)
G00 X0.0 Z5.0 (ON AXIS)
G00 Z2.0 (DRILL APPROACH POINT)
G01 Z-2.0 F0.08 (SPOT 2 MM)
G00 Z5.0 (RETRACT)
M09 (COOLANT OFF)
G28 U0 W0 (REFERENCE BEFORE TOOL CHANGE)
M05 (SPINDLE STOP)
(=== OP150 PECK DRILL D13 TO Z-65 - T05 ===)
T0505 (T05 DRILL D13)
G97 S600 M03 (600 RPM)
M08 (COOLANT ON)
G00 X0.0 Z5.0 (ON AXIS)
G00 Z2.0 (DRILL APPROACH POINT)
G01 Z-10.0 F0.12 (PECK 1)
G00 Z5.0
G00 Z-9.5
G01 Z-20.0 (PECK 2)
G00 Z5.0
G00 Z-19.5
G01 Z-30.0 (PECK 3)
G00 Z5.0
G00 Z-29.5
G01 Z-40.0 (PECK 4)
G00 Z5.0
G00 Z-39.5
G01 Z-50.0 (PECK 5)
G00 Z5.0
G00 Z-49.5
G01 Z-60.0 (PECK 6)
G00 Z5.0
G00 Z-59.5
G01 Z-65.0 (PECK 7 FINAL)
G00 Z5.0 (RETRACT)
M09 (COOLANT OFF)
G28 U0 W0 (RETURN TO REFERENCE)
M05 (SPINDLE STOP)
M30 (END OF SETUP 2)
```

## 5. Uncertainty and limitations

**Geometry gate G1**
- **Units.** The title block says "DIMENSIONS ARE IN INCHES"; every value here was taken as mm, per the team configuration. Confirm with the drawing author.
- **External thread.** D50 comes from the radial dimension 25 (axis to crest), and pitch 5 from the callout between crests. Designation, class, hand and form are missing. Confirm whether the thread major should be undersized for the thread class.
- **Derived axial positions.** The flange position (S1 Z-130 to Z-150) and the D60 body length (40 including the fillet) are derived, not dimensioned. Check that the 125 dimension starts at the R5 tangent point.
- **Diameter readings.**
  - R15 was read as the bore radius (D30).
  - D29.9 was assigned to the spigot because the right view shows the spigot end in first-angle projection.
  - The radial 23 was read as the radius of the hole pattern (PCD 46).
- **Undefined features.** The internal thread has no size or pitch. The meaning of the "2" and "4.1" callouts is uncertain. Keyway depth, length and orientation are missing, as are chamfers, tolerances and surface finish.

**Process gate G2**
- **Through hole cannot be completed.** With T05 (70 mm flute length), the full-diameter D13 hole reaches only S1 Z-61.1 from the front and S1 Z-148.9 from the rear. About 88 mm in the middle stays undrilled (OP170 blocked). A longer drill or a decision by the team is needed.
- **Internal thread cannot be programmed (OP160).** The thread size is unknown, T09 reach is 15 against 41.42 needed, and a D12 bar cannot work inside a D13 core hole.
- **Thread run-out.** There is no relief groove, so the thread ends at Z-122 (assumption). Threading to Z-125 would gouge the R5 fillet with the tool flank. Team decision: shorter thread, a relief groove, or accept the incomplete last turn.
- **Tool "reach" for the OD tools.** If LatheLab treats reach (15 mm) as a limit on radial engagement or shoulder depth, the following may raise collision or reach warnings. The tools were not changed, per the team decision.
  - The D50 thread major, 27.5 mm radial from D105.
  - The D29.9 spigot, 37.5 mm radial.
  - The D60 body, 22.5 mm radial.
- **Real rear excess length.**
  - After S1 the real part still carries about 29 mm extra at the rear (240 - 210 - 1). S2 is written for the simulated raw bar with only 1 mm face allowance.
  - On a real machine, the approach point X110 Z2 would lie inside this material.
  - The excess must be sawn or parted off first; T07 has no approved cutting data.
- **S2 grip surface.** Not specified. Gripping on the thread damages it, and gripping on the 20 mm wide flange may block access to the flange left face.
- **Bore start.** The minimum bore diameter of T06 is not in the tool table. Check that the first G90 pass at D15 from a D13 pilot is possible without the bar rubbing.
- **Overhang.** In S1 there is 215 mm of stick-out with a D50 section over 125 mm and a 5 mm pitch thread. This is acceptable in simulation, but not credible without support on a real machine.
- **Threading parameters.** The first cut of 0.7 mm and 2 spring passes for P5 in C45 are proposals. Check the pass count (about 19 passes plus 2).

**Code gate G3**
- **G71.** Test the two-block form "G71 U(radial depth) R(retract)" / "G71 P Q U(dia) W F" in LatheLab: units, type I profile start with an X-only first block, and N-number lookup.
- **G76.** Test the two-block form with P020060, Q100, R0.05, P3067 and Q700. Fanuc reads P and Q in µm without a decimal point, but LatheLab may read them differently.
- **G90 and G94.** Check the ID box cycle behaviour: start point X12, retract at feed inward, and repeated G90 per line. Check that G94 with X0 is accepted.
- **Compensation and arcs.** Check the G41/G42 sides with the rear tool post and tip numbers 2 and 3. Check that G02 is right for both concave fillets in LatheLab's +X up picture, and the compensation start-up and cancel moves.
- **Drill retracts.** These use G00 on the axis. Confirm against the team rule "G01 for retracts along a machined face".
- **Program framing.** M08/M09 may be ignored. No program number (O-word) is used. Each single-op file ends with M30 so it can be simulated on its own; OP70 assumes the OP60 roughing has already run.
- **Check part.** Verify the finished contour against a correctly configured target: the D30 bore bottom at Z-40, the D50/R5/D100 profile, and the D29.9/D60/R5 profile.

=====

# Correction round 1 – team review of 2026-11-29

The text above is your original task (2026-11-28) and below is your original reply, unchanged. The team (Team01)
reviewed the programs at four gates (geometry, process, code, LatheLab/MillLab simulation). Please correct them.
Everything else in the original task stays the same (machine, stock, tools, coordinates, dialect).

**A. Raised key on the spigot, review: geometry gate (feature type wrong) and G2 I01 (major).** Your feature F12 is
not a keyway (slot). It is a **raised key**: solid material standing on the Ø29.9 spigot, width 7.98, made later on a
milling machine. Its top is **17.9 mm from the axis** (team answer; this value is on the instructor's sheet of the same
part, not on our drawing). Your setup 2 turns the spigot to Ø29.9 over its full length
(`setup_02_complete.nc` lines 16-17 and 31-32), which removes the material the key needs. Correct setup 2 so that
enough material stays for the key, and say which diameter you leave and why.

**B. Internal thread and Ø13 through-hole (setup 2), review issues: G2 I02 and I03 (major).** Your programs drill Ø13 to Z-65 from each end (OP50 and OP150), so about 80 mm in the middle stay solid, and the internal thread at the spigot end (OP160) is not programmed.
The team checked the tool table: T09 (ID threading, bar Ø12, reach 15) and T05 (drill Ø13, reach 70) are too short
for these depths. The team has **not** decided how to solve this, so we ask you:
1. Say which part, if any, can be made with the current tools, and program that part in `setup_02_complete.nc`.
2. For the rest, propose the smallest tool change that makes it possible. For each new or changed tool give the
   LatheLab tool-table fields (type, diameter or bar diameter, reach, insert/point angle, nose radius) and the cutting
   data. Program it in a **separate** file `setup_02_proposed_tools.nc` (block header
   `gcode file=setup_02_proposed_tools.nc setup=S2 op=PROPOSED`). Never use a proposed tool in `setup_02_complete.nc`.
3. Thread size: it is not on the drawing. The team's Part B route sheet lists **M14×1 as provisional** (not final). Use it if you find it consistent with the drawing; otherwise say what you need.

**C. Setup 2 grip (minor).** Your setup 2 header does not say where the part is held after reversing (review G2 I04). State the grip surface and its protection in the program header.

## Required response format for this correction
1. `## Changes`: a numbered list. For every change give the review point (A, B, C, ...), what you changed, and why.
2. `## NC programs`: the **complete** corrected setup programs, each in its own block, exactly like this:
   ```gcode file=setup_02_complete.nc setup=S2 op=ALL
   ...
   ```
   Only the tools in the tool table above may appear in `setup_0X_complete.nc` files.
3. `## Open points`: anything still unclear. Do not invent values: mark them UNKNOWN and say what you need.
Do not repeat the feature list or the operation plan unless they changed.
