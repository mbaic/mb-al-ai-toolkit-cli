# Changelog

## 1.0.0 — 2026-08-19

GitHub Copilot CLI plugin for AL development in Microsoft Dynamics 365 Business Central Per-Tenant Extensions.

- 1 specialist agent: `al-fast` (speed-optimized AL development)
- 7 skills:
  - `al-docs-code`, `al-review-code`, `al-refactor-code`, `al-unit-tests` — converted from the original VS Code `.prompt.md` files (Copilot CLI does not support `.prompt.md` directly; prompts become description-matched skills)
  - `al-best-practices`, `al-general-dev` — converted from the original `.instructions.md` files
  - `al-sortrecordref` — RecordRef sorting reference, preserved verbatim
- Tool references in `al-fast` rebuilt for Copilot CLI built-ins (no VS Code extension dependencies).
