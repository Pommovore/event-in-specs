# Hermes Log — `feat/wait-for-role-and-proposal`

- **Date:** 2026-12-30
- **Session:** `local-5606dfd80d25f1fc7b598248abfc878a9dcd62eeb4e5c49cb9085509bf59b262`
- **Branch:** `feat/wait-for-role-and-proposal` (`b2fc3863c7bba8f7d207d5b2166d858a33d77ea5`)

## Changes
- `src/event_in/models/events.py` & `migrations/versions/0007_wait_for_roles.py`: added `wait-for-event-admin`, `wait-for-attendee`, `wait-for-crew`, `wait-for-volunteer` to `EVENT_ROLES` and PostgreSQL `event_role` enum.
- `src/event_in/services/events.py`, `routers/api_v1/events.py`, `routers/events.py`, `routers/admin.py`, `routers/api_v1/admin.py`: creator receives `wait-for-event-admin` on `pending_approval` proposal; approval converts `wait-for-*` to final role without duplicates; `can_view_event` allows viewing own `pending_approval` events without granting `event-admin` rights before approval.
- `frontend/src/i18n/index.ts`, `EventDetail.tsx`, `Home.tsx`, `skins/modern.css`, `skins/classic.css`: `formatRoleLabel` handles `wait-for-<statut>`, hides registration card on `pending_approval`, displays red chess icon (`.ei-symbol-wait-for`) for `wait-for-*`.
- `tests/test_wait_for_roles.py`: 7 new tests covering proposal -> approval flow, permissions, visibility, and deduplication.

## Verification by Hermes
- `uv run pytest --cov=src/event_in --cov-fail-under=50`: `130 passed`, `66.39 %` coverage
- `uv run ruff check src tests` & `uv run ruff format --check src tests`: OK
- `cd frontend && npm run build`: OK
