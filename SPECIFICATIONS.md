# Spécifications Techniques et Fonctionnelles — Event-In

> **Document de référence pour le développement agentique**
> - **Décideur / Commanditaire** : Propriétaire du projet (spécifications, arbitrages, recette humaine en pré-production, Go Prod)
> - **Superviseur / QA** : Antigravity (pilotage des lots sans éditer le code, tests boîte noire/API/UI sur `test`, émission d'amendements P0/P1/P2)
> - **Développeur / Usine logicielle** : **Hermes** sur `miniia` (Podman *rootless*, Forgejo, Caddy, Tailscale, `halogen-flash-server`)
> - **Canal de pilotage** : CLI Hermes via SSH, avec archivage systématique des commandes et réponses dans le projet courant (`logs/hermes/`)
> - **Dépôt Git (Forgejo)** : `http://192.168.1.33:3001/Pommovore/Event-in` (Hermes/`miniia` déclaré co-contributeur ; ne jamais commiter de secrets ou fichiers `.env`)

---

## 1. Vision & Principes Fondateurs

**Event-In** est une application web multi-événements permettant de gérer des inscriptions personnalisées et des paiements via **HelloAsso**, avec une authentification sans mot de passe basée sur les canaux de communication.

### Principes non négociables
1. **Zéro mot de passe stocké** : l'authentification repose exclusivement sur la possession d'un identifiant de canal de communication (v1.0 : `email` ; v2.0+ : `whatsapp`, `discord`, `sms`, etc.).
2. **Session par cookie** : après validation via un lien de confirmation envoyé sur le canal, un cookie persistant identifie l'utilisateur pendant **1 semaine** par défaut (durée configurable dans `.env`).
3. **Hiérarchie stricte des rôles** :
   - Le **1er utilisateur** confirmé devient automatiquement `super-admin`.
   - Les suivants deviennent `user`.
   - Promotion et administration cloisonnées selon le niveau (`super-admin` > `admin` > `event-admin` > `user`).
4. **Personnalisation par événement** : chaque événement dispose de sa propre page, de son propre formulaire dynamique et de sa propre décoration.
5. **Validation automatique ou manuelle** : inscription validée automatiquement dès que le montant payé via HelloAsso est $\ge$ au montant dû, ou manuellement par un `event-admin`.
6. **Portabilité conteneur** : packagé avec Docker, déployable à l'identique sous **Podman** (mode rootless inclus).
7. **Stack Python moderne** : Python **3.12+** géré avec **`uv`**, persistance **PostgreSQL**.

---

## 2. Stack Technique Recommandée

| Composant | Choix recommandé | Justification |
| :--- | :--- | :--- |
| **Langage & Runtime Back-end** | Python 3.12+ | Typage moderne, performances, async natif |
| **Gestionnaire de paquets Back-end** | `uv` (`pyproject.toml`, `uv.lock`) | Rapide, reproductible, standard du workspace |
| **Framework Back-end** | **FastAPI** + Uvicorn (API JSON `/api/v1/*`) | Async natif, Pydantic v2, OpenAPI typé, léger |
| **Front-end (SPA)** | **React + Vite + TypeScript + Tailwind CSS** *(Validé)* | Application « One Page » (SPA) fluide, **responsive design** (mobile/tablette/desktop), build statique servi sans Node.js en prod |
| **Routage & Exposition** | **Même origine** via reverse-proxy (Nginx/Caddy : `/api/*`, `/media/*`, `/webhooks/*` $\rightarrow$ Back-end ; `/*` $\rightarrow$ Front-end) | Zéro CORS à gérer, cookies `HttpOnly` (`SameSite=Lax`) natifs en HTTP local et HTTPS prod |
| **Authentification Front $\leftrightarrow$ Back** | **Cookie de session `HttpOnly`** | Protection maximale contre les failles XSS |
| **Base de données** | **PostgreSQL 16** | Fiabilité transactionnelle, support `JSONB` pour les champs et thèmes dynamiques |
| **ORM & Migrations** | **SQLAlchemy 2.0 (async)** + `asyncpg` + **Alembic** | Typage fort, migrations versionnées |
| **Envoi d'emails** | `aiosmtplib` (SMTP configurable dans `.env`) | Compatible tout serveur SMTP (Mailpit en dev, Postfix/Brevo/OVH en prod) |
| **Client HTTP (HelloAsso)** | `httpx` (async) | Gestion OAuth2, timeouts et retries propres |
| **Tests & Qualité** | `pytest`, `pytest-asyncio`, `pytest-cov`, `httpx.AsyncClient`, `ruff` | Tests rapides, lint automatisable et **couverture minimale de 50 %** exigée |
| **Conteneurisation** | `Containerfile` / `Dockerfile` + `compose.yaml` | Compatible `docker compose` et `podman compose` |

---

## 3. Architecture Applicative

### 3.1 Structure du projet cible (Architecture découplée)
```text
event-in/
├── compose.yaml               # Services: postgres + backend (FastAPI) + frontend (Nginx + SPA)
├── .env.example               # Modèle de configuration
├── backend/                   # (ou racine Python existante convertie en API JSON)
│   ├── Containerfile          # Multi-stage Python 3.12 + uv (utilisateur non-root)
│   ├── pyproject.toml
│   ├── uv.lock
│   ├── alembic.ini
│   ├── migrations/            # Scripts Alembic
│   ├── src/event_in/
│   │   ├── main.py            # Point d'entrée FastAPI (/api/v1/*, /health, /media/*, /webhooks/*)
│   │   ├── config.py          # Settings Pydantic (.env)
│   │   ├── database.py        # Engine async & session factory
│   │   ├── models/            # Modèles SQLAlchemy
│   │   ├── schemas/           # Schémas Pydantic (contrats JSON / OpenAPI)
│   │   ├── channels/          # Canaux de communication (email v1.0, extensible v2.0)
│   │   ├── payments/          # Intégration HelloAsso API v5
│   │   ├── services/          # Logique métier
│   │   └── routers/           # Routers API JSON (/api/v1/auth, events, admin, registrations, payments)
│   └── tests/                 # Tests unitaires et d'intégration pytest
└── frontend/                  # Application SPA React + Vite + TypeScript + Tailwind
    ├── Containerfile          # Multi-stage Node (build Vite) -> Nginx non-root (statique + proxy /api)
    ├── package.json
    ├── vite.config.ts         # Proxy dev /api -> http://localhost:8000
    ├── nginx.conf             # Fallback SPA (try_files) + proxy /api, /media, /webhooks -> backend:8000
    └── src/
        ├── api/               # Client fetch typé (cookies credentials: 'include', CSRF)
        ├── components/        # Composants réutilisables (constructeur formulaire, thème, tableaux)
        ├── pages/             # Vues (Accueil, Login, Événement, Console Admin, Éditeur)
        └── main.tsx
    └── public/skins/          # Feuilles de style CSS des skins (modern.css, classic.css, extensibles)
```

### 3.2 Extensibilité des canaux (v1.0 $\rightarrow$ v2.0+)
L'authentification s'appuie sur une interface abstraite `CommunicationChannel` :
- `send_verification(identifier: str, magic_link: str, expires_in_minutes: int) -> None`
- `normalize_identifier(identifier: str) -> str` (ex: `email.strip().lower()`)

En v1.0, seul `EmailChannel` est enregistré. L'ajout futur de `WhatsAppChannel`, `DiscordChannel` ou `SmsChannel` ne nécessitera aucune modification du modèle utilisateur ni du flux de session.

---

## 4. Spécifications Fonctionnelles

### 4.1 Authentification sans mot de passe & Session
1. **Demande de connexion** :
   - L'utilisateur saisit son canal (v1.0 : `email` pré-sélectionné) et son identifiant (adresse email).
   - Le système normalise l'identifiant et génère un **token aléatoire cryptographique** (32 octets), stocke son **hash SHA-256** en base avec une expiration courte (ex: **15 minutes**, configurable via `AUTH_TOKEN_TTL_MINUTES`), puis envoie le lien magique par email.
   - *Note UX* : le message affiché à l'écran reste générique (*"Si un lien a pu être envoyé..."*) pour éviter l'énumération.
2. **Confirmation via le lien** :
   - L'utilisateur clique sur `/auth/verify?token=...`.
   - Le système vérifie que le token existe, n'est pas expiré et n'a pas déjà été consommé (`used_at IS NULL`), puis le marque comme consommé.
   - Si l'identité `(channel, identifier)` n'existe pas encore :
     - Création de l'utilisateur et de son identité (`verified_at = now()`).
     - **Règle du premier utilisateur** : dans une transaction sérialisée (ou verrou advisory PostgreSQL), si la table `users` est vide, l'utilisateur reçoit le rôle global `super-admin` ; sinon `user`.
   - Si l'utilisateur avait été **pré-créé par une invitation** (`verified_at IS NULL`) :
     - Son identité est marquée vérifiée (`verified_at = now()`).
     - Tous ses rôles en attente `invited-<statut>` dans `event_user_roles` sont automatiquement convertis vers le `<statut>` correspondant (`event-admin`, `attendee`, `crew`, `volunteer`).
3. **Cookie de session** :
   - Création d'une session en base (`sessions`) avec expiration = `now() + SESSION_TTL_SECONDS` (défaut : `604800` = 7 jours, réglable dans `.env`).
   - Dépôt d'un cookie `event_in_session` avec les attributs `HttpOnly`, `SameSite=Lax`, `Secure` (activé si `APP_ENV=production` / HTTPS).
   - La déconnexion supprime la session en base et expire le cookie.

### 4.2 Hiérarchie des Utilisateurs & Droits (RBAC)

#### Rôles globaux (`users.global_role`)
- `super-admin` : tous les droits sur l'ensemble du service, tous les événements et tous les utilisateurs.
- `admin` : supervision de tous les événements et de tous les utilisateurs **sauf** les `super-admin` et les autres `admin` (ne peut ni modifier un `super-admin`/`admin`, ni promouvoir quelqu'un en `admin` ou `super-admin`).
- `user` : rôle standard par défaut.

#### Rôles contextuels par événement (`event_user_roles`)
Un utilisateur peut cumuler **plusieurs statuts/rôles** sur un même événement :
- `event-admin` : administrateur de l'événement ; peut manipuler l'interface d'administration de cet événement (personnalisation, gestion des participants, export CSV, attribution des rôles sur cet événement).
- `attendee` : participant lambda (inscrit à l'événement).
- `crew` : membre de l'équipe organisatrice, **sans** droits d'administration sur l'interface.
- `volunteer` : bénévole sur l'événement, **sans** droits d'administration sur l'interface.
- `invited-event-admin`, `invited-attendee`, `invited-crew`, `invited-volunteer` : statuts d'invitation en attente de confirmation d'identité par l'utilisateur pré-créé. Dès que l'invité confirme son email via le lien reçu, chaque `invited-<statut>` bascule automatiquement vers `<statut>`.

*Précision importante* : ces rôles sont strictement cloisonnés par événement. Être `event-admin` sur l'événement A ne donne aucun droit sur l'événement B. Un utilisateur peut par exemple être simultanément `event-admin` et `attendee`, ou `crew` et `volunteer`. Les statuts `invited-*` donnent accès en lecture à l'événement privé pour finaliser la confirmation, mais **aucun** droit d'administration tant que l'identité n'est pas confirmée.

#### Matrice des permissions

| Action | `super-admin` | `admin` | `event-admin` (sur son événement) | `user` |
| :--- | :---: | :---: | :---: | :---: |
| Voir tous les événements (publics & privés) | Oui | Oui | Uniquement les siens | Publics + Privés où inscrit/invité |
| Approuver / Refuser une demande d'événement | Oui | Oui | Non | Non |
| Proposer la création d'un événement | Oui (auto-approuvé) | Oui (auto-approuvé) | Oui (demande approbation) | Oui (demande approbation) |
| Modifier un événement (champs, déco, prix, visibilité) | Oui | Oui | Oui (les siens) | Non |
| Attribuer/retirer les rôles (`event-admin`, `crew`, `volunteer`, `attendee`) sur un événement | Oui | Oui | Oui (nomination `event-admin` parmi les participants `confirmed` de cet événement) | Non |
| Promouvoir un `user` en `admin` | Oui | Non | Non | Non |
| Modifier un `super-admin` ou `admin` | Oui | Non | Non | Non |
| Modifier un `user` (données/statut) | Oui | Oui | Uniquement les participants de ses événements | Uniquement son propre profil |
| Valider/Refuser/Inviter un participant | Oui | Oui | Oui (ses événements) | Non |
| Exporter les inscrits en CSV | Oui | Oui | Oui (ses événements) | Non |

### 4.3 Console d'Administration
La console (`/admin`) adapte dynamiquement ses vues et actions au rôle de l'utilisateur connecté :
- **Vue `super-admin`** : onglets *Événements* (tous, y compris en attente d'approbation), *Utilisateurs* (tous, changement de rôle global et assignation `event-admin`), *Paramètres/Santé*.
- **Vue `admin`** : onglets *Événements* (tous, approbation des demandes), *Utilisateurs* (lecture de tous, édition/promotion limitée aux `user` et `event-admin`).
- **Vue `event-admin`** : liste des événements qu'il administre, accès à l'éditeur de page/formulaire, gestion des inscrits/invités, validation manuelle, export CSV, attribution des rôles (`event-admin`, `crew`, `volunteer`, `attendee`) sur l'événement. Les rôles `crew` et `volunteer` n'ont pas accès à cette console.

### 4.4 Cycle de vie et Personnalisation des Événements
1. **Création & Approbation** :
   - Un `user` soumet un formulaire de proposition d'événement (titre, description courte, date(s), visibilité souhaitée `public`/`private`, **limite optionnelle du nombre d'inscrits `max_registrations`**, **liste dynamique de 0, 1 ou plusieurs paliers tarifaires** `pricing_tiers` avec nom et prix en € — boutons *« Ajouter un palier tarifaire »* / *« Supprimer »*). Par défaut, `max_registrations` est non défini (`NULL` = illimité) et l'absence de palier correspond à un événement gratuit.
   - L'événement est créé au statut `pending_approval` et le créateur est **automatiquement inscrit** avec le rôle **`wait-for-event-admin`** dans `event_user_roles` (la carte *« S'inscrire »* n'est donc pas affichée sur la page d'un événement en attente d'approbation).
   - **Convention de préfixe `wait-for-`** : de manière générale, tout statut/rôle en attente d'approbation porte le préfixe **`wait-for-`** (`wait-for-event-admin` en v1.0 ; et dans une version ultérieure `wait-for-attendee`, `wait-for-crew`, `wait-for-volunteer` pour la validation d'inscriptions spontanées).
   - **Notification aux administrateurs** : dès qu'une demande de création d'événement (`pending_approval`) est soumise, un message est envoyé sur le **canal de communication préféré** de chaque `admin` et `super-admin` (en v1.0 : email uniquement), contenant les informations de la demande et un **lien direct vers l'interface d'administration** (et/ou la fiche de l'événement pour approbation).
   - Un `admin` ou `super-admin` approuve ou rejette la demande (depuis la console d'administration ou via le bouton **« Admin »** sur la page de l'événement).
   - En cas d'approbation : l'événement passe au statut `published` (ou `draft` prêt à publier par le créateur) et le rôle `wait-for-event-admin` du créateur bascule automatiquement vers `event-admin` dans `event_user_roles`.
   - **Gestion de la capacité (`max_registrations`)** : modifiable dans l'éditeur par un `event-admin`. Si une limite est définie, les places occupées (`confirmed`, `pending_payment`, `pending_validation`) sont décomptées ; lorsque le plafond est atteint, les nouvelles inscriptions sont bloquées avec un message clair (*« Événement complet »*).
2. **Visibilité** :
   - `public` : listé sur la page d'accueil (`/`).
   - `private` : invisible sur la page d'accueil ; accessible via son URL `/events/{slug}` uniquement aux `super-admin`, `admin`, aux utilisateurs ayant un rôle sur cet événement (`event-admin`, `attendee`, `crew`, `volunteer`), et aux `user` ayant une invitation (`invited`) sur cet événement. (Les autres utilisateurs connectés ou anonymes reçoivent une page 404 ou "Accès restreint").
3. **Page dédiée & Décoration** :
   - URL lisible : `/events/{slug}`.
   - **Action d'administration globale sur la page événement** : pour les utilisateurs ayant le rôle global `admin` ou `super-admin` uniquement, un bouton **« Admin »** est affiché **à gauche du bouton « Éditer »**. Ce bouton ouvre une **boîte de dialogue** proposant les deux options (**Approuver** / **Rejeter** l'événement) ainsi qu'un **cadre de saisie texte** (commentaire ou motif de décision).
   - L'`event-admin` configure via l'éditeur :
     - **Champs de saisie dynamiques** (`form_schema`) : ajout/réordonnancement/suppression de champs (`text`, `textarea`, `number`, `email`, `select`, `checkbox`, `date`), libellé, caractère obligatoire.
     - **Décoration** (`theme_config`) : couleur primaire, couleur de fond, couleur du texte, police prédéfinie, icône/logo, image de bannière/fond (upload sécurisé avec taille max et types MIME autorisés `png/jpg/webp/svg` assaini ou sans SVG actif).
     - *Sécurité* : la personnalisation s'applique via des **variables CSS** (`--event-primary`, `--event-bg`, etc.) dans le composant React, jamais par injection de HTML/JS/CSS brut non filtré.
     - *Accès concurrents en édition* : contrôle de concurrence optimiste via `updated_at` (ou numéro de version) lors de la sauvegarde d'un événement pour prévenir tout écrasement silencieux entre deux `event-admin`.
   - **Page d'accueil SPA (`Home.tsx`), Responsive Design & Principes UI** :
     - **Responsive design** : l'ensemble de l'interface Front-end (navigation, cartes d'événements, formulaires dynamiques, console d'administration, tableaux d'inscrits avec défilement horizontal si besoin) doit s'adapter proprement aux écrans **mobile**, **tablette** et **desktop** (approche *mobile-first* sans débordement horizontal).
     - **6 principes de design web** (référence `we.inc/fr/guides/web-design-principles`) appliqués aux composants et aux skins :
       1. **Hiérarchie visuelle** : distinguer clairement titres, métadonnées secondaires et actions principales par la taille, la graisse et la couleur.
       2. **Espace vide (*Whitespace*)** : marges et espacements généreux pour aérer les cartes/formulaires et faciliter la lecture.
       3. **Contraste** : lisibilité optimale du texte sur le fond (ratio WCAG $\ge 4{,}5:1$ pour le texte courant dans les skins `modern` et `classic`).
       4. **Alignement** : alignement rigoureux des éléments sur des bords et grilles partagés.
       5. **Proximité** : regrouper visuellement les éléments logiquement liés et espacer les blocs distincts.
       6. **Taille des zones cliquables (*Tap target size*)** : boutons, liens et contrôles tactiles suffisamment grands ($\ge 24\text{ px}$ minimum, idéalement $\ge 40\text{ px}$ de hauteur sur mobile).
     - Interface épurée sans bannière statique superflue en tête de page.
     - Section **« Événements publics »** & **« Mes événements privés »** : chaque carte affiche dans une **marge gauche dédiée** (dimensionnée pour que le symbole occupe 2 lignes) une signalétique par symbole :
       - Forme selon le rôle de l'utilisateur (y compris variantes `invited-<statut>` et `wait-for-<statut>`) : **`♚`** (`&#x265a;`, `event-admin`), **`♛`** (`&#x265b;`, `crew`), **`♞`** (`&#x265e;`, `volunteer`), **`♟`** (`&#x265f;`, `attendee`), ou **`∅`** (`&#x2205;`, en **blanc** `#ffffff` / `--ei-text`) si l'utilisateur ne fait pas partie de l'événement.
       - Couleur des icônes d'échecs : **vert** (aligné sur le médaillon *Confirmée*) lorsque la participation est validée (`confirmed` ou rôle actif validé) ; **doré/jaune** (`.ei-badge-warn`) si le statut d'inscription est **`pending_payment`** (*Paiement en attente*) ; **orange** (`#f97316`) lorsque l'utilisateur est **invité** (`invited` / `invited-<statut>`) ; **rouge** (`#ef4444`) lorsque le statut/rôle est en attente d'approbation (**`wait-for-*`**) ou refusé (`rejected`).
     - Section **« Mes événements privés »** : affiche uniquement les événements privés/non publics rattachés à l'utilisateur, et **n'est affichée que s'il existe au moins un événement privé organisé par l'utilisateur connecté** (sinon la section est masquée).
   - **Skins globaux du Front-end (CSS webdesigner)** :
     - Le site supporte des **skins CSS externes** chargés dynamiquement (`public/skins/<skin>.css`, servis avec `Cache-Control: no-cache`), s'appuyant sur des variables CSS (`--ei-bg`, `--ei-surface`, `--ei-text`, `--ei-primary`, `--ei-radius`, `--ei-font`, `--ei-shadow`) et des classes sémantiques stables (`.ei-card`, `.ei-card-mine`, `.ei-card-public`, `.ei-btn-primary`, `.ei-nav`, `.ei-badge`) pour qu'un webdesigner puisse changer toute l'apparence en fournissant un simple fichier `.css`.
     - **2 skins fournis** :
       - `modern` (*Moderne*, défaut) : esthétique contemporaine épurée, coins arrondis, ombres douces, accents émeraude/indigo.
       - `classic` (*Classique*) : thème clair associatif/institutionnel, contraste élevé, cartes bordées nettes, palette bleu marine/ardoise.
     - La décoration d'un événement (`theme_config`) surcharge localement les variables de couleur par-dessus le skin actif. Le skin par défaut est configurable (`VITE_DEFAULT_SKIN`, avec sélecteur accessible dans l'interface).
   - **Langue de l'interface (français) & préparation à l'internationalisation (i18n)** :
     - **Libellés UI en français** : aucun identifiant technique anglais ne doit être affiché brut dans l'interface (notamment dans les médaillons de rôles, statuts, filtres ou tableaux). Correspondances d'affichage :
       - Rôles d'événement : `attendee` → **Participant**, `crew` → **Organisateur**, `volunteer` → **Bénévole**, `event-admin` → **Administrateur d'événement** (variantes `invited-<statut>` → **Invité (Participant)**, etc., et variantes `wait-for-<statut>` → **En attente d'approbation (Administrateur d'événement)**, etc.).
       - Rôles globaux : `user` → **Utilisateur**, `admin` → **Administrateur**, `super-admin` → **Super-administrateur**.
     - *Note d'architecture* : les identifiants internes (base de données, contrats JSON de l'API `/api/v1/*`, code) restent en anglais ; la traduction s'effectue côté présentation.
     - **Évolution i18n prévue** : tous les libellés d'interface (dictionnaires de rôles/statuts, navigation, formulaires, messages d'état) doivent être centralisés dans des tables/modules dédiés (ex. `frontend/src/i18n/`) afin de faciliter l'internationalisation multilingue dans les versions suivantes.

### 4.5 Inscriptions, Invitations & Paiements HelloAsso
1. **Invitation** : un `admin`, `super-admin` ou `event-admin` peut inviter un utilisateur via son email sur un événement en choisissant :
   - Son ou ses **statut(s) cible(s)** (`event-admin`, `attendee`, `crew`, `volunteer`).
   - Son **montant de participation** personnalisé : **gratuit (`0` / free)** ou un **montant réel** (en euros/centimes), enregistré dans `registrations.amount_due_cents` (prioritaire sur le tarif par défaut de l'événement).
   - Si l'adresse email n'existe pas encore dans le système, le compte `user` (rôle global `user`) et son identité (`verified_at = NULL`) sont **pré-créés**, et le(s) rôle(s) `invited-<statut>` sont ajoutés dans `event_user_roles`. Un email d'invitation contenant un lien de confirmation lui est envoyé. À la confirmation, `invited-<statut>` devient `<statut>`.
   - L'événement (même `private`) devient visible pour cet utilisateur.
2. **Soumission du formulaire d'inscription** :
   - L'utilisateur connecté remplit les champs personnalisés de l'événement.
   - **Ergonomie de la page événement** :
     - Si l'utilisateur n'a pas encore d'inscription : la carte est intitulée **« S'inscrire »** avec le bouton *« Envoyer mon inscription »*.
     - Si l'utilisateur possède déjà une inscription : la carte de statut et la carte de formulaire sont **fusionnées** sous le titre **« Mon inscription : »**, et le bouton *« Mettre à jour mon inscription »* reste **grisé / désactivé** tant qu'aucun champ n'a été modifié.
     - Les champs de saisie (`.ei-input`, `<input>`, `<select>`, `<textarea>`) conservent toujours une couleur de texte contrastée et lisible (blanc sur fond sombre, sans hériter d'une couleur d'accent rouge de `theme_config`).
   - Si l'événement ne comporte **aucun palier tarifaire (0 palier)** — ou si le tarif applicable (`amount_due_cents`) est `0` — la participation est considérée comme **gratuite** (`amount_due_cents = 0`) :
     - Soit validation automatique immédiate (`confirmed`), soit attente de validation manuelle si l'événement est configuré en "validation manuelle requise".
   - Si le tarif applicable (`amount_due_cents`) > `0` :
     - L'utilisateur choisit un **palier tarifaire** parmi ceux configurés sur l'événement (`event_pricing_tiers`) — sauf s'il a reçu une invitation avec un montant personnalisé déjà fixé.
     - L'inscription passe en `pending_payment`.
     - L'utilisateur est redirigé vers un **Checkout Intent HelloAsso** (API v5 `/v5/organizations/{organizationSlug}/checkout-intents`).
3. **Réconciliation HelloAsso** :
   - **Webhook HelloAsso** (`POST /webhooks/helloasso`) : écoute des événements `Order` / `Payment`.
   - Vérification de l'authenticité du webhook (signature / secret partagé ou vérification directe via l'API HelloAsso `GET /v5/organizations/{slug}/checkout-intents/{id}`).
   - Mise à jour de la table `payments` et recalcul de `amount_paid_cents` sur l'inscription.
   - **Règle d'auto-validation** : si `amount_paid_cents >= amount_due_cents` et que l'inscription n'a pas été explicitement refusée (`rejected`) par un `event-admin`, son statut passe automatiquement à `confirmed`.
4. **Décision manuelle** :
   - L'`event-admin` peut à tout moment forcer le statut d'un participant à `confirmed` (ex: paiement par chèque/espèces, exonération) ou `rejected`.

### 4.6 Export CSV
- Accessible depuis la console `event-admin` : `GET /admin/events/{event_id}/export.csv`.
- Colonnes : `user_id`, `email`, `nom_affiche` (si présent), `roles_evenement` (liste des rôles cumulés : ex. `attendee, volunteer`), `statut_inscription`, `montant_du_eur`, `montant_paye_eur`, `date_inscription`, puis une colonne par champ dynamique défini dans `form_schema`.
- Encodage : `UTF-8` avec BOM (`utf-8-sig`) pour ouverture directe dans Excel.
- Sécurité : échappement des cellules commençant par `=`, `+`, `-`, `@`, `\t`, `\r` (prévention CSV Formula Injection).

---

## 5. Modèle de Données (PostgreSQL)

### `users`
- `id` : `UUID` (PK, défaut `gen_random_uuid()`)
- `global_role` : `ENUM('super-admin', 'admin', 'user')` (NOT NULL, défaut `'user'`)
- `display_name` : `VARCHAR(120)` (nullable)
- `is_active` : `BOOLEAN` (NOT NULL, défaut `true`)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)

### `user_identities`
- `id` : `UUID` (PK)
- `user_id` : `UUID` (FK $\rightarrow$ `users.id`, ON DELETE CASCADE)
- `channel` : `VARCHAR(32)` (NOT NULL, ex: `'email'`, futur: `'whatsapp'`, `'discord'`, `'sms'`)
- `identifier` : `VARCHAR(255)` (NOT NULL, normalisé)
- `verified_at` : `TIMESTAMPTZ` (nullable)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)
- *Contrainte* : `UNIQUE(channel, identifier)`

### `auth_tokens`
- `id` : `UUID` (PK)
- `channel` : `VARCHAR(32)` (NOT NULL)
- `identifier` : `VARCHAR(255)` (NOT NULL)
- `token_hash` : `VARCHAR(64)` (NOT NULL, UNIQUE — SHA-256)
- `expires_at` : `TIMESTAMPTZ` (NOT NULL)
- `used_at` : `TIMESTAMPTZ` (nullable)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)

### `sessions`
- `id` : `UUID` (PK)
- `user_id` : `UUID` (FK $\rightarrow$ `users.id`, ON DELETE CASCADE)
- `token_hash` : `VARCHAR(64)` (NOT NULL, UNIQUE)
- `expires_at` : `TIMESTAMPTZ` (NOT NULL)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)

### `events`
- `id` : `UUID` (PK)
- `slug` : `VARCHAR(100)` (NOT NULL, UNIQUE)
- `title` : `VARCHAR(200)` (NOT NULL)
- `description` : `TEXT`
- `starts_at` : `TIMESTAMPTZ` (nullable)
- `ends_at` : `TIMESTAMPTZ` (nullable)
- `visibility` : `ENUM('public', 'private')` (NOT NULL, défaut `'public'`)
- `status` : `ENUM('pending_approval', 'published', 'rejected', 'archived')` (NOT NULL)
- `created_by` : `UUID` (FK $\rightarrow$ `users.id`)
- `approved_by` : `UUID` (FK $\rightarrow$ `users.id`, nullable)
- `max_registrations` : `INTEGER` (nullable, CHECK `max_registrations IS NULL OR max_registrations >= 1` — `NULL` = illimité)
- `manual_validation_only` : `BOOLEAN` (NOT NULL, défaut `false`)
- `form_schema` : `JSONB` (NOT NULL, défaut `'[]'`)
- `theme_config` : `JSONB` (NOT NULL, défaut `'{}'`)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)
- `updated_at` : `TIMESTAMPTZ` (NOT NULL)

### `event_user_roles`
Permet à un utilisateur de cumuler plusieurs rôles/statuts sur un même événement.
- `event_id` : `UUID` (FK $\rightarrow$ `events.id`, ON DELETE CASCADE)
- `user_id` : `UUID` (FK $\rightarrow$ `users.id`, ON DELETE CASCADE)
- `role` : `ENUM('event-admin', 'attendee', 'crew', 'volunteer', 'invited-event-admin', 'invited-attendee', 'invited-crew', 'invited-volunteer', 'wait-for-event-admin', 'wait-for-attendee', 'wait-for-crew', 'wait-for-volunteer')` (NOT NULL)
- `assigned_by` : `UUID` (FK $\rightarrow$ `users.id`, nullable)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)
- *Contrainte* : `PRIMARY KEY (event_id, user_id, role)`

### `event_pricing_tiers`
Paliers tarifaires configurables par événement (ex. Gratuit, Tarif réduit, Tarif normal, Soutien).
- `id` : `UUID` (PK)
- `event_id` : `UUID` (FK $\rightarrow$ `events.id`, ON DELETE CASCADE)
- `name` : `VARCHAR(120)` (NOT NULL)
- `description` : `TEXT` (nullable)
- `price_cents` : `INTEGER` (NOT NULL, $\ge 0$)
- `is_active` : `BOOLEAN` (NOT NULL, défaut `true`)
- `sort_order` : `INTEGER` (NOT NULL, défaut `0`)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)

### `registrations`
- `id` : `UUID` (PK)
- `event_id` : `UUID` (FK $\rightarrow$ `events.id`, ON DELETE CASCADE)
- `user_id` : `UUID` (FK $\rightarrow$ `users.id`, ON DELETE CASCADE)
- `pricing_tier_id` : `UUID` (FK $\rightarrow$ `event_pricing_tiers.id`, nullable — NULL si montant personnalisé via invitation)
- `status` : `ENUM('invited', 'pending_payment', 'pending_validation', 'confirmed', 'rejected', 'cancelled')` (NOT NULL)
- `form_answers` : `JSONB` (NOT NULL, défaut `'{}'`)
- `amount_due_cents` : `INTEGER` (NOT NULL, défaut `0`)
- `amount_paid_cents` : `INTEGER` (NOT NULL, défaut `0`)
- `decided_by` : `UUID` (FK $\rightarrow$ `users.id`, nullable)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)
- `updated_at` : `TIMESTAMPTZ` (NOT NULL)
- *Contrainte* : `UNIQUE(event_id, user_id)`

### `payments`
- `id` : `UUID` (PK)
- `registration_id` : `UUID` (FK $\rightarrow$ `registrations.id`, ON DELETE CASCADE)
- `provider` : `VARCHAR(32)` (NOT NULL, défaut `'helloasso'`)
- `helloasso_checkout_id` : `VARCHAR(128)` (nullable, INDEX)
- `helloasso_order_id` : `VARCHAR(128)` (nullable, UNIQUE)
- `helloasso_payment_id` : `VARCHAR(128)` (nullable, UNIQUE)
- `amount_cents` : `INTEGER` (NOT NULL)
- `status` : `ENUM('initiated', 'authorized', 'refunded', 'failed')` (NOT NULL)
- `raw_payload` : `JSONB` (NOT NULL, défaut `'{}'`)
- `created_at` : `TIMESTAMPTZ` (NOT NULL)
- `updated_at` : `TIMESTAMPTZ` (NOT NULL)

---

## 6. Configuration (`.env.example`)

```dotenv
# Application
APP_ENV=development
APP_BASE_URL=http://localhost:8000
APP_SECRET_KEY=change-me-32-bytes-minimum
UPLOAD_DIR=/app/data/uploads
MAX_UPLOAD_SIZE_MB=5

# Base de données PostgreSQL
DATABASE_URL=postgresql+asyncpg://eventin:eventin@postgres:5432/eventin

# Authentification & Session
SESSION_COOKIE_NAME=event_in_session
SESSION_TTL_SECONDS=604800        # 7 jours (1 semaine)
AUTH_TOKEN_TTL_MINUTES=15         # Validité du lien magique

# Serveur Email (SMTP)
SMTP_HOST=mailpit
SMTP_PORT=1025
SMTP_USER=
SMTP_PASSWORD=
SMTP_USE_TLS=false
SMTP_FROM_EMAIL=noreply@event-in.local
SMTP_FROM_NAME=Event-In

# HelloAsso API v5
HELLOASSO_ENV=sandbox             # sandbox | production
HELLOASSO_CLIENT_ID=
HELLOASSO_CLIENT_SECRET=
HELLOASSO_ORG_SLUG=
HELLOASSO_WEBHOOK_SECRET=
```

---

## 7. Déploiement Docker & Podman

### Exigences de packaging
- **`Containerfile`** (reconnu nativement par Podman et utilisable par Docker via `docker build -f Containerfile` ou lien `Dockerfile`) :
  - Image de base : `python:3.12-slim`.
  - Installation de `uv` via l'image officielle `ghcr.io/astral-sh/uv` (copy `--from`).
  - Installation des dépendances système minimales (`libpq` si besoin, sinon `asyncpg` pur wheel).
  - Exécution sous un utilisateur non-root (`appuser`, UID 1000) pour compatibilité **Podman rootless**.
- **`compose.yaml`** :
  - `postgres` (`postgres:16-alpine`) avec volume nommé `pgdata` et `healthcheck` (`pg_isready`).
  - `app` dépendant de `postgres` (`condition: service_healthy`), volume nommé `uploads` monté sur `/app/data/uploads`.
  - `mailpit` (optionnel sous profil `dev`) pour tester les emails magiques localement sans serveur SMTP externe.
  - **Exposition en production (sous-chemin `/event-in`)** :
  - Le site de production doit être accessible sur `https://minimoi.mynetgear.com/event-in`.
  - **Front-end (Vite + React Router)** : `base` configurable au build (`VITE_BASE_PATH`, défaut `/` en test/pré-prod, `/event-in/` en prod), `BrowserRouter` avec `basename`, et appels API/médias relatifs à ce préfixe.
  - **Back-end** : `APP_BASE_URL=https://minimoi.mynetgear.com/event-in` en production (les liens magiques email et les URLs de retour HelloAsso utilisent `APP_BASE_URL`).
  - **Reverse-proxy Caddy (`miniia`)** : routage via `handle_path /event-in*` vers la stack `event-in-prod` (avec redirection `/event-in` $\rightarrow$ `/event-in/`), permettant aux conteneurs `frontend` et `backend` de rester identiques entre `test`, `pre-production` et `production`. Modification du `Caddyfile` exécutée uniquement au **Go Prod** sous contrôle du Décideur.

---

## 8. Plan de Développement Agentique (Lots pour `miniia`)

Chaque lot doit être validé par le **Superviseur** (tests `uv run pytest`, `uv run ruff check`, vérification des critères) avant de passer au suivant.

### Lot 0 — Socle Projet & Conteneurisation
- Initialisation `uv` (`pyproject.toml`, Python 3.12+), structure `src/event_in/`.
- Configuration `config.py`, `database.py`, Alembic initial.
- `Containerfile`, `compose.yaml`, `.env.example` fonctionnels sous Docker et Podman (`podman compose up --build`).
- Route `/health` vérifiant la connexion PostgreSQL.

### Lot 1 — Authentification Passwordless, Canaux & Sessions
- Interface `CommunicationChannel` + `EmailChannel` (SMTP).
- Modèles `User`, `UserIdentity`, `AuthToken`, `Session` + migration Alembic.
- Flux complet login $\rightarrow$ email $\rightarrow$ vérification lien $\rightarrow$ cookie `SESSION_TTL_SECONDS`.
- Attribution atomique du rôle `super-admin` au 1er utilisateur.
- Tests d'intégration (incluant mock SMTP et test de concurrence sur le 1er utilisateur).

### Lot 2 — RBAC, Événements & Approbation
- Modèles `Event`, `EventUserRole` + migration Alembic.
- Page d'accueil listant les événements `public` et `published`.
- Formulaire de proposition d'événement par un `user` $\rightarrow$ file d'approbation pour `admin`/`super-admin` $\rightarrow$ promotion en `event-admin`.
- Contrôle d'accès strict sur les événements `private` (404/403 si non invité/inscrit).

### Lot 3 — Personnalisation Événement & Console d'Administration
- Console `/admin` filtrée selon `super-admin`, `admin`, `event-admin`.
- Gestion des utilisateurs (promotions `admin` / `event-admin` selon matrice RBAC).
- Éditeur `form_schema` (champs dynamiques) et `theme_config` (couleurs, icône, image de fond avec upload sécurisé).
- Rendu dynamique de `/events/{slug}`.

### Lot 4 — Inscriptions, Invitations & Export CSV
- Modèle `Registration` + migration Alembic.
- Invitation d'utilisateurs par email (événements publics ou privés).
- Soumission dynamique du formulaire d'inscription (validation Pydantic générée depuis `form_schema`).
- Validation/refus manuel par `event-admin`.
- Export CSV sécurisé (UTF-8 BOM + protection injection de formules).

### Lot 5 — Intégration Paiement HelloAsso
- Modèle `Payment` + migration Alembic.
- Client HelloAsso OAuth2 + création de Checkout Intent v5.
- Pages de retour (`/events/{slug}/payment/return`, `error`, `back`).
- Endpoint webhook `POST /webhooks/helloasso` + vérification + réconciliation idempotente.
- Auto-validation de l'inscription quand `amount_paid_cents >= amount_due_cents`.
- Tests avec mocks de l'API HelloAsso et simulation de webhooks.

### Lot 6 — Durcissement Sécurité & Recette Finale (v1)
- Protection CSRF sur tous les formulaires POST.
- Rate limiting basique sur `/auth/login` (éviter le spam d'emails).
- Audit complet des permissions RBAC, tests end-to-end, documentation d'exploitation (`README.md`).

---

### Phase Refactoring — Séparation Front-end / Back-end (Lots 7 & 8)

#### Lot 7 — API JSON pure (`/api/v1/*`) & Contrats OpenAPI
- Conversion/exposition des endpoints Back-end en JSON pur sous `/api/v1/` (Auth, Events, Admin, Registrations, Payments, CSRF endpoint `/api/v1/auth/csrf`).
- Conservation intégrale de la logique métier, des modèles SQLAlchemy, des migrations Alembic, des webhooks `/webhooks/helloasso` et des médias `/media/*`.
- Ajout du contrôle de concurrence optimiste (`updated_at`) sur l'édition d'événement.
- Tests `pytest` complets de l'API JSON.

#### Lot 8 — Front-end SPA React + Vite + TypeScript + Tailwind CSS
- Initialisation `frontend/` (React, Vite, TypeScript, Tailwind CSS, React Router).
- Implémentation complète des vues SPA : Accueil, Connexion passwordless + `/auth/verify`, Proposition d'événement, Page événement décorée + inscription dynamique + paiement HelloAsso, Console d'administration filtrée par rôle, Éditeur visuel de formulaire & thème, Gestion des inscrits/invitations/rôles & Export CSV.
- Intégration du système de **skins CSS** pour webdesigner avec les 2 skins livrés (`modern.css` et `classic.css`) et sélecteur de skin.
- Packaging `frontend/Containerfile` (build Vite avec `VITE_BASE_PATH` configurable $\rightarrow$ Nginx non-root) + mise à jour de `compose.yaml` (même origine : `/*` $\rightarrow$ SPA, `/api/*`, `/media/*`, `/webhooks/*` $\rightarrow$ Back-end ; `Cache-Control: no-cache` sur `/skins/` et `/index.html`).
- Validation E2E complète sur `event-in-test`.

#### Outillage de recette & données de démonstration (`src/event_in/seed.py`)
- Script Python exécutable via `uv run python -m event_in.seed` ou `podman exec <backend> python -m event_in.seed` (`--users 1000`, `--events 10`, `--seed 42`, `--force`).
- Génère **1 000 utilisateurs** et **10 événements** (**7 publics**, **3 privés**, de **6 à 200 inscrits**) avec paliers tarifaires, formulaires dynamiques, thèmes, rôles multi-statuts et paiements simulés.
- Déterministe, idempotent, préserve tout `super-admin` existant, et bloqué si `APP_ENV=production` sans `--force`.

---

## 9. Points d'Arbitrage (Décisions & Questions ouvertes)

### Décisions validées
- **Architecture Découplée (v2)** : Back-end **FastAPI** en API JSON pure (`/api/v1/*`) + Front-end **SPA React + Vite + TypeScript + Tailwind CSS**, exposés sur la **même origine** via reverse-proxy (Nginx/Caddy, zéro CORS), avec authentification par **cookie `HttpOnly`** et contrôle de concurrence optimiste sur l'édition d'événement.
- **Invitation d'un email inconnu** : pré-création du compte `user` avec statut `invited-<statut>` (`invited-event-admin`, `invited-attendee`, `invited-crew`, `invited-volunteer`), basculement automatique vers `<statut>` à la confirmation par email, et définition du montant de participation (`free` ou montant réel) dans l'invitation.
- **Tarification multi-paliers** : support de plusieurs tarifs/paliers par événement dès la v1.0 via `event_pricing_tiers` (en plus du montant personnalisé par invitation).
- **HelloAsso Sandbox** : les tests automatisés du Lot 5 utiliseront des mocks HTTP ; les identifiants Sandbox (`client_id`, `client_secret`, `organization_slug`) seront fournis par le Décideur pour les tests en conditions réelles.
- **Nomination de co-`event-admin`** : un `event-admin` ne peut nommer un autre `event-admin` que parmi les participants dont l'inscription est au statut `confirmed` sur cet événement (hors invitation directe avec statut `invited-event-admin`).

> **État du projet** : Les Lots **0 à 8**, les amendements UI d'accueil (`fix/home-ui`) et le script de seed (`feat/seed-script`) sont **validés, mergés dans `main` (`b1b01f8`)** et déployés sur `event-in-test` et `event-in-preprod`. En attente du **Go Prod** du Décideur pour le déploiement sur `https://minimoi.mynetgear.com/event-in`.

## 10. Protocole de Collaboration, Environnements & Pilotage Hermes

### 10.1 Règle d'or & Séparation stricte des rôles
- **Décideur** : définit les spécifications, arbitre les points ouverts, teste la **pré-production** et donne le **Go Prod**.
- **Superviseur (Antigravity)** : **aucune édition directe du code applicatif**. Rédige les ordres de mission par lot, vérifie les déploiements sur l'environnement **`test`**, émet des amendements structurés (**P0** bloquant, **P1** majeur, **P2** mineur ; escalade au Décideur après 3 échecs sur un même P0).
- **Développeur (`miniia` / Hermes)** : code, écrit et exécute les tests unitaires/intégration, pousse sur Forgejo (`http://192.168.1.33:3001/Pommovore/Event-in`), et déploie avec Podman *rootless* (labels SELinux `:Z` sur les volumes si applicable).

### 10.2 Canal de commande & Traçabilité
- Les ordres de mission et amendements sont transmis à **Hermes** sur `miniia` via **CLI over SSH**.
- **Obligation d'archivage** : toutes les commandes envoyées à Hermes et toutes les réponses obtenues sont enregistrées dans le projet courant (répertoire `logs/hermes/`), avec un nom de fichier préfixé par un horodatage `AAAAMMJJ_hhmmss_` (ex. `logs/hermes/20261229_095812_lot-00-plan.md`) afin de garantir le tri chronologique automatique, et en veillant à ne jamais y consigner de secrets/tokens.

### 10.3 Architecture des 3 Environnements

| Environnement | Usage | Qui teste / agit | Règle `super-admin` |
| :--- | :--- | :--- | :--- |
| **`test`** | Validation technique continue (E2E, UI, API, sécurité, non-régression) à chaque lot et amendement | **Superviseur** (Antigravity) | Base de test isolée (peut être réinitialisée entre campagnes de tests) |
| **`pre-production`** | Recette fonctionnelle par les **testeurs humains** et validation avant prod | **Décideur** + testeurs humains | **Notification obligatoire au Décideur après déploiement** : le Décideur se connecte en premier pour devenir `super-admin` |
| **`production`** | Service final ouvert aux utilisateurs | Utilisateurs finaux (sur **Go** du Décideur) | **Notification obligatoire au Décideur après déploiement** : le Décideur se connecte en premier pour devenir `super-admin` |

### 10.4 Contrat de livraison d'Hermes (fin de lot / correction)
Chaque livraison d'Hermes sur `test` (puis `pre-production` / `production`) doit retourner :
1. Le **hash du commit** poussé sur Forgejo et le nom de la branche.
2. Le **résultat des tests automatisés** exécutés par Hermes (`uv run pytest`, `uv run ruff check`).
3. L'**URL** de l'environnement déployé et le **statut des conteneurs** Podman (`podman ps` / healthcheck).
4. La liste des amendements corrigés le cas échéant.

### 10.5 Garde-fous infrastructure `miniia`
- Cloisonnement strict : Hermes ne redémarre et ne modifie **que** la stack cible (`event-in-test` / `event-in-preprod`), jamais Caddy, `halogen-flash-server`, Forgejo ou les autres stacks de production.
- Aucune modification silencieuse des spécifications : si un point semble bloquant ou ambigu, Hermes le signale au Superviseur pour arbitrage du Décideur.
