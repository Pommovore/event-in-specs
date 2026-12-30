# Rôles, Canaux de Communication et Architecture de Conception — Event-In

Ce document complète [SPECIFICATIONS.md](SPECIFICATIONS.md) et [HERMES_RULES.md](HERMES_RULES.md) en décrivant la répartition stricte des rôles, la configuration des canaux de pilotage et l'articulation technique entre tous les composants du système de développement agentique.

---

## 1. Vue d'ensemble des acteurs et des flux

```mermaid
flowchart LR
    D["Décideur / Commanditaire<br/>(Poste Windows / Navigateur)"]
    S["Superviseur / QA<br/>(Antigravity sur poste Windows)"]
    H["Développeur / Usine logicielle<br/>(Hermes dans conteneur hermes-agent sur miniia)"]
    F["Dépôt Git Forgejo<br/>(192.168.1.33:3001 / forgejo:3000)"]
    T["Stack Test<br/>(event-in-test :8088)"]
    PP["Stack Pré-production<br/>(event-in-preprod :8089<br/>+ Caddy /event-in-pp)"]
    P["Stack Production<br/>(Caddy /event-in)"]

    D -->|"1. Specs, arbitrages, Go Prod"| S
    S -->|"2. Ordres de mission & amendements<br/>(WSL SSH -> apps@192.168.1.33 -> podman exec hermes-agent)"| H
    H -->|"3. Commits & push branches<br/>(lot-*, feat/*, fix/*)"| F
    S -->|"4. git archive -> build/deploy & QA"| T
    S -->|"5. Merge ff-only sur main -> deploy"| PP
    D -->|"6. Recette humaine HTTPS"| PP
    D -->|"7. Validation finale (Go Prod)"| S
    S -->|"8. Bascule prod"| P
```

**Règle d'or de séparation :**
- Le **Décideur** définit le besoin, fournit les accès/secrets externes et valide la pré-production.
- Le **Superviseur / QA (Antigravity)** pilote, vérifie et déploie sans jamais éditer directement le code applicatif.
- Le **Développeur (Hermes)** écrit, teste et versionne le code sur des branches dédiées dans Forgejo.

---

## 2. Les Rôles et Responsabilités

### 2.1 Décideur / Commanditaire (Propriétaire du projet)
- **Périmètre :** Maîtrise d'ouvrage, arbitrages fonctionnels/UI et autorisation de mise en production.
- **Responsabilités :**
  - Définir et valider les spécifications fonctionnelles et ergonomiques dans [SPECIFICATIONS.md](SPECIFICATIONS.md).
  - Provisionner les comptes et secrets externes (SMTP Brevo, HelloAsso Sandbox/Production, clés SSH vers `miniia`, dépôt Forgejo).
  - Tester l'application en **pré-production** (`https://minimoi.mynetgear.com/event-in-pp`), signaler les écarts ou demandes d'évolution (amendements), et prendre le rôle `super-admin` lors du premier enregistrement.
  - Donner le **Go Prod** final après validation complète de la pré-production.

### 2.2 Superviseur / QA (Antigravity)
- **Périmètre :** Chef d'orchestre technique, garant de la qualité et opérateur de déploiement sur `miniia`.
- **Responsabilités :**
  - Maintenir [SPECIFICATIONS.md](SPECIFICATIONS.md), [HERMES_RULES.md](HERMES_RULES.md) et ce document à jour selon les décisions du Commanditaire.
  - Découper les spécifications en lots itératifs et rédiger des **ordres de mission** précis et contextualisés pour Hermes.
  - **Interdiction d'éditer le code applicatif** : tout défaut constaté donne lieu à un amendement structuré (P0/P1/P2) transmis à Hermes.
  - Déployer les branches de Hermes sur la stack de **test** (`event-in-test`), mener les vérifications boîte noire (API HTTP, logs conteneurs, bundles JS/CSS, connectivité HelloAsso/SMTP), puis effectuer le merge *fast-forward* dans `main` et le déploiement en **pré-production** (`event-in-preprod`) ainsi que la configuration du reverse proxy **Caddy**.
  - Archiver systématiquement les comptes-rendus et commandes Hermes dans `logs/hermes/`.

### 2.3 Développeur / Usine logicielle (Hermes sur `miniia`)
- **Périmètre :** Production du code applicatif, des tests automatisés et des définitions de conteneurs.
- **Environnement d'exécution :**
  - Conteneur Podman rootless `hermes-agent` tournant sous l'utilisateur `apps` sur le serveur `miniia` (`192.168.1.33`).
  - Espace de travail Git dans le conteneur : `/opt/data/work/event-in`.
  - Outillage interne : Python 3.12+, `uv` (`/opt/data/home/.local/bin/uv`), `pytest`, `ruff`, Node.js 22 (`npm run build` avec `tsc --noEmit && vite build`).
- **Responsabilités & contraintes :**
  - Respecter strictement [HERMES_RULES.md](HERMES_RULES.md) et [SPECIFICATIONS.md](SPECIFICATIONS.md).
  - Travailler systématiquement sur une branche dédiée (`lot-*`, `feat/*`, `fix/*`) créée depuis `main` à jour.
  - Exécuter `ruff check`, `ruff format --check`, `pytest` et `npm run build` avant tout commit.
  - Pousser sur Forgejo et fournir un compte-rendu factuel (hash de commit, fichiers modifiés, résultats exacts des tests).
  - **Isolation stricte :** `hermes-agent` n'a pas accès au socket Podman de l'hôte ni aux fichiers `.env` des stacks déployées ; il ne peut donc ni redémarrer les stacks ni lire les secrets de pré-production/production.

---

## 3. Configuration des Canaux de Communication et Composants

### 3.1 Canal de pilotage : Poste Superviseur ↔ `miniia` ↔ `hermes-agent`

| Segment | Protocole / Mécanisme | Configuration retenue |
| :--- | :--- | :--- |
| **Poste Windows → WSL → `miniia`** | SSH par clé (`BatchMode=yes`) | `wsl ssh -o BatchMode=yes apps@192.168.1.33` (l'accès direct sans WSL échoue côté Windows ; la clé SSH WSL est autorisée sur le compte `apps@192.168.1.33`). |
| **Transmission des ordres (sans altération d'encodage)** | Encodage Base64 + `podman cp` | Le prompt UTF-8 est encodé en Base64 côté Windows, décodé dans `~/tmp/hermes_prompt.txt` sur `miniia`, puis copié dans `hermes-agent:/tmp/hermes_prompt.txt` (`tr -d '\r'` appliqué aux scripts bash). |
| **Exécution de Hermes** | CLI en mode non-interactif | `podman exec -i hermes-agent sh -c 'hermes chat -q "$(cat /tmp/hermes_prompt.txt)"'` (ou `--resume <session_id>` pour poursuivre une session existante). |
| **Traçabilité** | Fichiers Markdown locaux | Chaque mission et son résultat (branche, hash, tests) sont archivés dans `logs/hermes/` avec un nom préfixé par `AAAAMMJJ_hhmmss_` (ex. `20261230_115747_feat-wait-for-role-and-proposal.md`) pour le classement chronologique automatique. |

### 3.2 Dépôt Git (Forgejo)

| Paramètre | Valeur / Configuration |
| :--- | :--- |
| **URL Web / LAN (Commanditaire & Superviseur)** | `http://192.168.1.33:3001/Pommovore/Event-in` |
| **Remote interne (`hermes-agent` → Forgejo)** | `http://forgejo:3000/Pommovore/Event-in.git` (réseau interne Podman) |
| **Contributeurs** | `Pommovore` (propriétaire) et compte `hermes` / `miniia` (co-contributeur). |
| **Branche principale** | `main` (mise à jour uniquement par merge *fast-forward* après validation QA du Superviseur). |
| **Sécurité** | Aucun fichier `.env`, mot de passe, clé API HelloAsso ou secret de session ne doit être commité (`.gitignore` strict). |

### 3.3 Déploiement des Stacks Podman sur `miniia`

Sur `miniia` (utilisateur `apps`, Podman *rootless*), `git` n'est pas installé sur l'hôte `apps` et `hermes-agent` est isolé du daemon Podman. Le transfert du code validé vers les stacks s'effectue donc via `git archive` depuis `hermes-agent` :

```bash
# Extraction d'une branche validée (sans écraser .env ni les volumes data/)
podman exec hermes-agent git -c safe.directory=/opt/data/work/event-in -C /opt/data/work/event-in archive --format=tar <branche_ou_main> | tar -xf - -C ~/stacks/<stack>
```

**Particularités `podman-compose` sur `miniia` (à respecter impérativement) :**
1. **Démarrage service par service (`--no-deps`) :** `podman compose up -d` global peut se bloquer sur la résolution de dépendances ; toujours lancer séquentiellement `postgres`, puis `backend`, puis `frontend` avec `--no-deps -d --force-recreate`.
2. **Reconstruction ciblée :** `podman compose build backend` (code Python) et/ou `podman compose build frontend` (code React ; `VITE_BASE_PATH` et `VITE_DEFAULT_SKIN` sont injectés en `ARG` au moment du build Vite).
3. **Syntaxe `compose.yaml` :** proscrire `${VAR:?message}` avec espaces et les interpolations multiples sur une même ligne (incompatibles avec `podman-compose` sur l'hôte).

### 3.4 Cartographie des Environnements et Exposition Réseau

| Environnement | Répertoire sur `miniia` | URL d'accès | Rôle & Configuration clé |
| :--- | :--- | :--- | :--- |
| **Test (QA)** | `~/stacks/event-in-test` | `http://192.168.1.33:8088` | Validations techniques et non-régression par le Superviseur (`APP_ENV=test`, `VITE_BASE_PATH=/`). |
| **Pré-production** | `~/stacks/event-in-preprod` | `https://minimoi.mynetgear.com/event-in-pp`<br/>*(et `http://192.168.1.33:8089` en LAN)* | Recette humaine (données seedées + compte `super-admin` du Décideur, HelloAsso Sandbox, SMTP Brevo, `VITE_BASE_PATH=/event-in-pp/`). |
| **Production** | `~/stacks/event-in-prod` *(à provisionner au Go Prod)* | `https://minimoi.mynetgear.com/event-in` | Environnement final (`APP_ENV=production`, `COOKIE_SECURE=true`, `VITE_BASE_PATH=/event-in/`, HelloAsso Production). |

### 3.5 Reverse Proxy (Caddy) & Architecture Même-Origine

```mermaid
flowchart LR
    B["Navigateur Utilisateur"] -->|"HTTPS :443<br/>minimoi.mynetgear.com/event-in-pp/*"| C["Caddy + CrowdSec<br/>(~/stacks/web/Caddyfile)"]
    C -->|"handle_path /event-in-pp*<br/>reverse_proxy 192.168.1.33:8089"| N["Nginx Frontend<br/>(event-in-preprod_frontend_1 :8080)"]
    N -->|"/api/*, /media/*, /webhooks/*, /health"| BE["FastAPI Backend<br/>(event-in-preprod_backend_1 :8000)"]
    N -->|"/* (SPA React + skins CSS)"| S["Fichiers statiques<br/>(/usr/share/nginx/html)"]
    BE -->|"asyncpg"| PG["PostgreSQL 16<br/>(postgres:5432)"]
    BE -->|"HTTPS OAuth2 + API v5"| HA["HelloAsso<br/>(api.helloasso-sandbox.com / api.helloasso.com)"]
    BE -->|"SMTP TLS :587"| SM["Serveur SMTP<br/>(smtp-relay.brevo.com)"]
```

- **Séparation `oauth2-proxy` :** dans `~/stacks/web/Caddyfile`, les routes `handle_path /event-in-pp*` (et `/event-in*` en prod) sont placées **après** `crowdsec` mais **avant** le bloc `handle` protégé par `forward_auth oauth2-proxy:4180`, car Event-In gère sa propre authentification *passwordless* et doit exposer publiquement ses pages d'événements et le webhook `/webhooks/helloasso`.
- **Zéro CORS :** Nginx sert le frontend statique et proxifie `/api`, `/media`, `/webhooks` et `/health` vers `backend:8000` sur la même origine, garantissant le fonctionnement natif des cookies `HttpOnly` (`SameSite=Lax`).
- **Contrainte TLS HelloAsso v5 :** l'API HelloAsso v5 impose des URLs `https://` pour `backUrl`, `errorUrl` et `returnUrl` ; l'exposition HTTPS via Caddy est donc indispensable pour le retour automatique après paiement.
