# Mode II prompts and logs

Same structure and isolation protocol as [05_AI_Mode_I_Drawing/prompts_and_logs](../../05_AI_Mode_I_Drawing/prompts_and_logs/README.md).
Mode II specifics: the filtered manifest is embedded in `prompt.md` as JSON. Its SHA-256 and the list of removed sections
are in `input_manifest.json`. No file is attached to the chat.

Status 2026-12-03: `runs/` holds the two Mode II runs of 2026-11-28; `corrections/` holds correction round 1 for the lathe (2026-12-03), same layout as in 05.
