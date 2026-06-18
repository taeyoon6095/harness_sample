# PostgreSQL Plugin Notes

Use this folder to document database access conventions.

## Expected Use

- Inspect schema.
- Validate migrations.
- Run read-only checks in shared environments.

## Safety Rules

- Never run destructive SQL in production without explicit approval.
- Prefer migrations over manual schema edits.
- Record migration and rollback notes in `docs/04-data/migration-notes.md`.
