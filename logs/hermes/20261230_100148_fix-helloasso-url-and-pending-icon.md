# Journal Hermes — Fix HelloAsso URL Sandbox & Icône `pending_payment` (`fix/helloasso-url-and-pending-icon`)

- **Date** : 2026-12-30
- **Branche** : `fix/helloasso-url-and-pending-icon` @ `a6b25df515f2ac5dce760f85b03a7d608a0d946c`
- **Correctifs** :
  - `src/event_in/config.py` : `helloasso_base_url` sandbox corrigé vers `https://api.helloasso-sandbox.com`.
  - `src/event_in/routers/payments.py` & `api_v1/events.py` : conversion `HelloAssoError`/`httpx.HTTPError` en HTTP `502` explicite.
  - `frontend/src/pages/Home.tsx` : fallback `attendee` (`♟`) si `my_roles` vide avec inscription active + `.ei-symbol-warn` (doré) sur `pending_payment`.
- **Résultats rapportés par Hermes** : `uv run pytest` (`105 passed`), `ruff` OK, `tsc --noEmit && npm run build` OK.
