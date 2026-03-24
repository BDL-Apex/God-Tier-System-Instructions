# Backlog Snapshot (2026-03-24)

## Purpose
A new additive-only snapshot of outstanding work for this repository.

## Command Inventory (Creation & Validation)
The following commands are the standard baseline used in this repo workflow:
- `rg --files`
- `nl -ba README.md | sed -n '1,220p'`
- `nl -ba CONTRIBUTING.md | sed -n '1,260p'`
- `nl -ba core-frameworks/PRINCIPLES.md | sed -n '1,260p'`
- `nl -ba xml-templates/template.xml | sed -n '1,260p'`
- `python3 scripts/validate_metadata.py`
- `python3 -m py_compile scripts/validate_metadata.py`
- `git status --short`

## Open Backlog (Simple PM View)

### P0 — Must do first
1. Define a single canonical naming convention for new prompt filenames.
2. Add lightweight PR template for prompt contributions.

### P1 — High priority
1. Add more role-based prompts for common use cases (coding, planning, writing, support).
2. Add bilingual contributor examples (TH/EN) using the XML template.
3. Add quick-start matrix: "Task type -> Recommended prompt/set".

### P2 — Medium priority
1. Add small helper script to check duplicate `<Title>` names across prompts.
2. Add docs page with minimal "how to contribute in 5 minutes".

### P3 — Nice to have
1. Add changelog file dedicated to prompt additions.
2. Add optional quality rubric score per prompt.

## Management Rules (Easy Version)
1. Add new files first; avoid legacy edits unless requested.
2. Each new prompt must pass metadata validation.
3. Each contribution must include at least one concrete example.
4. If unsure, write `Insufficient Data` and ask for missing context.
5. Keep outputs short, structured, and reusable.

## Next Action
- Create 2-3 additional role-based prompt files that follow the same XML metadata standard.
