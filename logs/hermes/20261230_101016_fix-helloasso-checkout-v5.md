# Hermes Log — `fix/helloasso-checkout-v5`

- **Date:** 2026-12-30
- **Session:** `local-fac9fb2bfc45be4603ef4968517209f9e58d7e537628a8be9601dcd536af7b64`
- **Branch:** `fix/helloasso-checkout-v5` (`acafa37643f37eb68e4f2e689e5109a7250960fa`)

## Commits
- `16ad264` `fix(payments): payload et réponse conformes HelloAsso API v5`
- `acafa37` `test(payments): payload v5 exact, normalisation {id, redirectUrl} et log d'erreur HTTP`

## Verification by Hermes
- `uv run ruff check src tests` -> All checks passed!
- `uv run ruff format --check src tests` -> 69 files already formatted
- `uv run pytest` -> 111 passed in 14.16s
