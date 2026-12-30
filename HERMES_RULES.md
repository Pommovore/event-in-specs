# Règles et Conventions du Projet Event-In (Instructions pour Hermes)

Ce document définit les standards de développement, l'architecture et les workflows à respecter pour maintenir la cohérence, la sécurité et la qualité du projet **Event-In**.

---

## 1. Technologies Principales
- **Backend** : Python 3.12+ avec **FastAPI** et Uvicorn (async).
- **Base de données** : **PostgreSQL 16** (Test / Pré-production / Production) via **SQLAlchemy 2.0 (async)** + `asyncpg`.
- **Frontend** : **Jinja2 + HTMX + Tailwind CSS** (HTML5/CSS3).
- **Gestionnaire de dépendances** : **`uv`**. `uv` est utilisé systématiquement pour tous les tests, migrations et exécutions de scripts Python (`uv run ...`).
- **Conteneurisation** : **Docker / Podman (*rootless*)** via `Containerfile` et `compose.yaml`.

---

## 2. Architecture & Organisation du Code

### Backend (`src/event_in/`)
- **Structure Modulaire** : Utiliser les `APIRouter` FastAPI dans `routers/` pour organiser les routes par domaine fonctionnel (`auth.py`, `events.py`, `admin.py`, `registrations.py`, `webhooks.py`).
- **Logique Métier** : Déporter la logique complexe dans des **Services** (`services/`), l'envoi sur les canaux dans `channels/`, et l'intégration HelloAsso dans `payments/` plutôt que de la laisser dans les routes.
- **Modèles & Schémas** : Modèles SQLAlchemy 2.0 dans `models/` et schémas de validation Pydantic v2 dans `schemas/`.
- **Gestion des Erreurs** : Gérer proprement les exceptions métier et HTTP, et retourner des fragments HTMX, pages d'erreur ou réponses JSON appropriés.
- **Éviter les requêtes N+1** : Utiliser `selectinload` / `joinedload` dans les requêtes SQLAlchemy async pour charger les relations efficacement.

### Frontend (`src/event_in/templates/` & `static/`)
- **Framework UI** : **Tailwind CSS + HTMX** est le standard. Ne pas introduire Bootstrap ni de framework JS lourd (React/Vue) sans validation préalable.
- **Icônes** : Icônes SVG sobres (type Heroicons / Lucide en SVG inline ou sprite).
- **Templating** : **Jinja2**. Utiliser l'héritage de templates (`{% extends "base.html" %}`) et des partiels dédiés pour les réponses HTMX.
- **JavaScript** : Privilégier HTMX pour l'interactivité. Si du JS spécifique est nécessaire, écrire du JS moderne (ES6+) et l'externaliser dans `static/js/` (éviter le JS inline dans les fichiers HTML).
- **Décoration des pages d'événements** : Appliquer la personnalisation (`theme_config`) uniquement via des variables CSS sûres, jamais par injection brute de HTML/JS/CSS.

---

## 3. Conventions de Nommage et Langue
- **Code (Variables, Fonctions, Classes)** : **Anglais** (`get_user`, `Event`, `is_event_admin`).
- **Commentaires et Docstrings** : **Français** (pour faciliter la compréhension par l'équipe).
- **Interfaces Utilisateur (UI)** : **Français**.
- **Base de Données** : Noms de tables et colonnes en **Anglais** (`users`, `event_id`, `created_at`).

---

## 4. Base de Données
- **Migrations** : Utiliser **Alembic**.
- Toute modification de schéma **DOIT** passer par une migration versionnée.
- **Commandes** :
  - `uv run alembic revision --autogenerate -m "Description"`
  - `uv run alembic upgrade head`
- **Contraintes** : Définir explicitement les `ForeignKey`, `UniqueConstraint`, `CheckConstraint` et `Index`.

---

## 5. Workflow de Développement & Déploiement (`miniia`)

### Environnement & Qualité
- Synchroniser les dépendances : `uv sync`
- Lancer le serveur de dev : `uv run uvicorn event_in.main:app --reload`
- Lancer les tests et le linter avant chaque commit/livraison :
  - `uv run pytest`
  - `uv run ruff check .`

### Git (Forgejo) & Déploiement Podman *rootless*
- Dépôt Forgejo : `http://192.168.1.33:3001/Pommovore/Event-in`.
- **Ne jamais commiter de secrets** ni de fichier `.env` (maintenir `.env.example` à jour).
- **3 environnements isolés** : `test` (validation QA par le Superviseur), `pre-production` (recette humaine), `production` (uniquement sur **Go** explicite du Décideur).
- **Cloisonnement strict** : Ne manipuler que les conteneurs `event-in-*` (ne jamais toucher à Caddy, Forgejo, `halogen-flash-server` ou à la production sans ordre explicite).
- Utiliser des volumes nommés ou labels SELinux `:Z` compatibles Podman *rootless*.

---

## 6. Bonnes Pratiques & Sécurité
- **Contrôle d'accès (RBAC)** : Utiliser les dépendances FastAPI (`Depends(...)`) pour protéger les routes (`require_user`, `require_admin`, `require_super_admin`, `require_event_admin`) et vérifier la visibilité `public`/`private`.
- **Authentification sans mot de passe** : Aucun mot de passe stocké ; les tokens magiques et sessions sont stockés hashés (SHA-256).
- **Protection CSRF** : Protéger tous les formulaires et requêtes modificatrices (`POST`, `PUT`, `PATCH`, `DELETE`).
- **Export CSV** : Encodage `UTF-8` avec BOM (`utf-8-sig`) et protection contre l'injection de formules CSV (`=`, `+`, `-`, `@`).
- **Logs & Traçabilité** : Tracer les actions critiques (connexions, approbations d'événements, changements de rôles, validations manuelles, webhooks HelloAsso).
- **Code Propre** : Supprimer le code mort et les `print` de debug avant de commiter.
