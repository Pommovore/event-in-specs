# Hermes Log — `feat/admin-modal-and-proposal-notif`

- **Date:** 2026-12-30
- **Session:** `local-990bfb9651c5418db2bed076d511aa4adca76dce4472304e7c742c67c67d89f2`
- **Branch:** `feat/admin-modal-and-proposal-notif` (`9488407741998a0b5a15451fff3c27743da2c786`)

## Changes
- `src/event_in/services/notifications.py` & `src/event_in/channels/email.py`: notifies all active `admin` and `super-admin` users on their preferred channel (verified email) when a `pending_approval` event is proposed, with links to `/admin/approvals` and `/events/{slug}`.
- `src/event_in/routers/api_v1/admin.py` & `schemas/admin.py`: optional `{comment/reason}` body on `/approve` and `/reject`, logged and returned in `ApprovalDecisionOut.decision_comment`.
- `frontend/src/pages/EventDetail.tsx` & `frontend/src/api/approvals.ts`: **Admin** button left of **Éditer** (visible only to `admin`/`super-admin`), opening a modal with Approve/Reject radio options + `<textarea>`.
- `tests/test_admin_notifications_and_comments.py`: 7 new tests.

## Verification by Hermes
- `uv run pytest --cov=src/event_in --cov-fail-under=50`: `137 passed`, `66.03 %` coverage
- `uv run ruff check src tests` & `uv run ruff format --check src tests`: OK
- `cd frontend && npm run build`: OK
