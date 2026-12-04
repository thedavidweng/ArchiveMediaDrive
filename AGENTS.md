# ArchiveMediaDrive

- Run `mise run gate` before every push (`hk.pkl` enforces this on `pre-push`).
- Keep this single root `AGENTS.md`; never add `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.windsurfrules`, or `.clinerules`.
- Standards baseline: `thedavidweng/home` (`docs/standards.md`).

## Writing rules

Use ASD-STE100 Simplified Technical English for prose in glossary definitions, ADRs, and docs. Keep sentences short. Use approved verbs and words. One idea per sentence.

Do not write code comments. Code must explain itself.

## Agent skills

### Issue tracker

Issues and PRDs live as GitHub issues in `thedavidweng/ArchiveMediaDrive` (uses `gh` CLI). See `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.
