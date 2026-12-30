# Hermes Log — `fix/home-symbol-colors`

- **Date:** 2026-12-30
- **Session:** `local-b57b7f49b1b86aafc19b67dfb8c44fa7f29b03f4dde7defca7b02f79c04dda37`
- **Branch:** `fix/home-symbol-colors` (`27759a0679b18e696ab52e268cd664237529a317`)

## Changes
- `frontend/src/pages/Home.tsx`: `toneFor()` helper handling `ei-symbol-public`, `ei-symbol-warn`, `ei-symbol-invited`, `ei-symbol-rejected`, `ei-symbol-ok`.
- `frontend/public/skins/modern.css` & `classic.css`: green for validated, orange for invited, amber for pending payment, red for rejected, white for non-participation (`∅`).

## Verification by Hermes
- `npm run build` (`tsc --noEmit && vite build`): OK
- `uv run ruff check src tests`: All checks passed
- `uv run pytest`: 117 passed in 14.16s
