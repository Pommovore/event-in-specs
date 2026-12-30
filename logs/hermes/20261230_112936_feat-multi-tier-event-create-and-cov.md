# Hermes Log — `feat/multi-tier-event-create-and-cov`

- **Date:** 2026-12-30
- **Session:** `local-61b16500f6bb3682186325e70d74cc7a6074822a6699f13835e70a39193f6574`
- **Branch:** `feat/multi-tier-event-create-and-cov` (`f4c25e50c96c0ce419ba837eb22e34078a9eaffb`)

## Changes
- `src/event_in/schemas/events.py` & `src/event_in/routers/api_v1/events.py`: `PricingTierCreate` and `pricing_tiers: list[PricingTierCreate] | None` on `POST /api/v1/events` (0 tiers = free, backward compatible with `tier_name`/`tier_price_cents`).
- `frontend/src/pages/EventNew.tsx` & `frontend/src/api/types.ts`: dynamic list of 0, 1, or multiple pricing tiers on `/events/new`.
- `pyproject.toml` & `uv.lock`: added `pytest-cov` in dev group and enforced `fail_under = 50`.
- `tests/test_event_create_tiers.py`: 6 new tests covering 0/1/3 tiers, free registration confirmation, legacy compat, and 422 validation.

## Verification by Hermes
- `uv run pytest --cov=src/event_in --cov-fail-under=50`: `123 passed`, `66.41 %` coverage
- `uv run ruff check src tests` & `uv run ruff format --check src tests`: OK
- `cd frontend && npm run build`: OK
- `uv lock --check`: OK
