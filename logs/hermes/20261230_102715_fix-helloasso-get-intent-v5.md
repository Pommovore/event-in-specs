# Hermes Log — `fix/helloasso-get-intent-v5`

- **Date:** 2026-12-30
- **Session:** `local-45f2211fbfd47a7f188a0e8e6e95b57c1096fe6615043187c1d456a89c1f40dc`
- **Branch:** `fix/helloasso-get-intent-v5` (`62628efcf12ce44f5ec348e623f246001362a9de`)

## Changes
- `src/event_in/payments/helloasso.py`: `get_checkout_intent` normalizes HelloAsso v5 nested `order` (`state`, `paymentDetails`, `amount`, `orderId`).
- `src/event_in/services/payments.py`: `amount_to_cents` supports `{"total": 300, ...}` from `order.amount`.
- `tests/test_helloasso_client.py` & `tests/test_api_v1.py`: added v5 nested intent & end-to-end `payment/status` confirmation tests.

## Verification by Hermes
- `uv run ruff check src tests` -> All checks passed!
- `uv run ruff format --check src tests` -> 69 files already formatted
- `uv run pytest` -> 117 passed in 13.86s
