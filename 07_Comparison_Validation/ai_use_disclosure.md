# AI-use disclosure – Part E (brief §2.7, §2.10)

## A. AI used to build the Part E workflow (not an experiment attempt)

| Item | Record |
|---|---|
| Provider | Anthropic |
| Model designation | `claude-opus-5-5` (as reported by the tool's own system information) |
| Interface | Claude Code, VS Code extension, operated by a team member on the team member's computer |
| Date of use | 2026-11-26 |
| Input modalities | text; images (rendered drawing sheets and crops, read to draft the evaluation reference) |
| Settings | tool defaults; no fine-tuning, no parameter training |
| What it did | inspected the repository, the brief PDF, the Chapter 1 pipeline and the simulator's public source; ran **read-only** Onshape API extractions with the team's existing keys (loaded from the Chapter 1 `.env` by path, never printed or copied); wrote `apsd_cam` (06), `apsd_part_e` (07), the schemas, configuration, templates, tests and documents; drafted `evaluation_reference/*.json` (status PENDING_HUMAN_REVIEW) |
| What it did **not** do | generate any NC program for the parts; run the four experiment attempts; run LatheLab/MillLab; record any human approval; modify 00–04 or the Chapter 1 repository |
| External scripts and libraries | PyMuPDF (scratch environment, to read the brief PDF and render the drawings), requests, python-dotenv, jsonschema, pytest; curl (simulator HTML) |
| Human verification | pending: the team must review the code, the reference draft and every statement in these documents before submission |

Because this assistant has seen the drawings, the CAD data and the reference draft, **it must not be used as the
generating model for the experiment attempts**. Its context is not isolated.

## B. AI used in the experiment (the four attempts)

To be recorded automatically per run in `05|06/prompts_and_logs/runs/<run>/run_meta.json`: provider, model name exactly
as shown in the chat's model selector, interface, date, operator, input modalities (Mode I: text + image; Mode II:
text), settings ("chat defaults"), prompt and reply SHA-256, extracted files.

Status 2026-11-29: **four attempts run on 2026-11-28**, one new claude.ai chat per mode × workpiece, operated by
Julissa Barahona with chat defaults. The model name recorded from the selector is "Opus 5.5 High". The exact model
version behind that name is not shown in the chat and is not guessed here. Inputs: Mode I text + the team drawing PNG;
Mode II text + the filtered CAD manifest. The prompt and reply SHA-256 values are in each `run_meta.json` /
`input_manifest.json`.

| Run | Prompt / reply folder | Generation time |
|---|---|---|
| `20261128T151802Z_modeI_lathe` | `05_AI_Mode_I_Drawing/prompts_and_logs/runs/…` | 9 min |
| `20261128T151802Z_modeI_milling` | `05_AI_Mode_I_Drawing/prompts_and_logs/runs/…` | 1 min |
| `20261128T151802Z_modeII_lathe` | `06_AI_Mode_II_CAD/prompts_and_logs/runs/…` | 12 min |
| `20261128T151802Z_modeII_milling` | `06_AI_Mode_II_CAD/prompts_and_logs/runs/…` | 29 min (reply in 2 parts) |

The generated NC files are archived unchanged in `05|06/<part>/initial/<run>/`. Correction round 1 (2026-12-03): three
more new chats, same model name shown ("Claude Opus 5.5 High"), each receiving the original prompt, the AI's archived
reply and the team's corrections; replies in `05|06/prompts_and_logs/corrections/`, programs as `revisions/v01_*`.
Human edits (tool numbers, nested comments) are separate `v02_*` files.

## A2. Claude Code after the attempts (documentation, not an experiment attempt)

On 2026-11-28/29 Claude Code (same tool and model id as in A) imported the four replies, ran the static checks, drafted
the G1 worksheets and the G2/G3 review text, and wrote the simulation logs and the Part E documents from the
screenshots and verdicts the team gave. Every gate status, simulation verdict and judgement call was decided by the
team (Julissa Barahona, Alexei Khovrenkov, Mario Iraheta, Ezgi Kutlu), and their names are recorded as reviewers. Claude
Code did not run the simulator and did not change any AI or human NC program.

## C. Terminology
Configuring the model through system-like instructions, rules and examples in the prompt is **contextual prompting**,
not fine-tuning. No model weights were changed.
