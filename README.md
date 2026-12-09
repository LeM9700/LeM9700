<p align="center">
  <img src="assets/header.svg" alt="Malik El Boazzati, AI Engineer : systèmes agentiques et backends de production" width="100%">
</p>

<p align="center">
  <a href="https://lem9700.github.io"><img src="assets/cta.svg" alt="Explorer le portfolio interactif" height="44"></a>
</p>

Je conçois des systèmes où des agents LLM font du vrai travail métier, et l'infrastructure qui les rend fiables en production : multi-tenant, sécurité, paiements, observabilité.

Fondateur de **[MWD](https://mwd-academy.fr)** à Montpellier. Je livre des produits en production pour des PME de la restauration, de la mobilité électrique et de l'industrie musicale.

## Ce que je construis

| Domaine | Concrètement |
|---|---|
| **Agents & LLM** | Pipelines d'extraction par LLM (Claude) avec contrôles et validation humaine, boucle de dev agentique *spec → plan → exec → audit*, intégrations MCP |
| **Backends SaaS** | FastAPI async, isolation multi-tenant par schéma PostgreSQL, Stripe Connect, workers asynchrones, Redis pub/sub |
| **Produits** | Apps Flutter publiées sur App Store et Play Store, back-offices React / Next.js |
<!-- | **Systèmes** | Rust : à réactiver une fois un repo Rust public épinglé | -->

## Projets phares

### [tenant-breach-bench](https://github.com/LeM9700/tenant-breach-bench) : un agent LLM sait-il corriger une fuite entre tenants ?
`Python` `PostgreSQL` `RLS` `API Anthropic` `Ollama` `pytest` `GitHub Actions`

Benchmark et environnement d'apprentissage par renforcement. Chaque épisode crée une base PostgreSQL multi-tenant avec des failles d'isolation réalistes ; l'agent enquête, prouve la fuite et la corrige.

- **8 familles de failles**, générées par graine : RLS absente, policy trop permissive, `SECURITY DEFINER`, vue, détournement de `search_path`, écriture sans `WITH CHECK`, table possédée par l'application, et un épisode sain pour mesurer la sur-correction
- **Récompense binaire, sans juge LLM** : des sondes SQL jouent l'attaquant puis un client légitime. La fuite doit être fermée **et** l'application doit encore fonctionner
- **Résultats** : Claude Haiku 5.5 à 95 %, Sonnet 5.5 à 99 %, aucun correctif destructeur. Les deux modèles ratent la même faille, en raisonnant sur l'état présent plutôt que sur ce qu'un attaquant peut construire
- **Mesure auditée en public** : faux négatif du vérificateur, faille non notée, réponses tronquées, tous corrigés avec tests de non-régression, changelog et ADR. 181 tests, CI sur PostgreSQL 15, 16 et 17

### [api-kitchen](https://github.com/LeM9700/api-kitchen) : SaaS multi-tenant pour la restauration
`FastAPI` `SQLAlchemy 2 async` `PostgreSQL` `Redis` `MongoDB` `Stripe Connect` `arq`

- Isolation des données **par schéma PostgreSQL** (`tenant_{slug}`), migrations Alembic appliquées à chaque tenant
- Auth JWT, refresh tokens révocables et **MFA TOTP** pour les rôles admin, rate limiting, liveness et readiness probes
- Worker asynchrone séparé (emails, alertes stock, agrégations, cron), **test de charge k6** (baseline p95)
- Documentation par module métier, `RUNBOOK.md` (rollback, replay des webhooks Stripe), `PRIVACY.md`

### Ô'Stud : plateforme de réservation artistes et studios
`Flutter` `React` `FastAPI` `PostgreSQL` `Stripe`

- App mobile **en production** sur App Store et Play Store
- Pipeline de sourcing : Google Places, lecture des sites, **extraction structurée par Claude**, validation admin avant publication, plafond de budget API
- Recherche plein texte PostgreSQL (index GIN, `unaccent`)
- Code privé

### [Deen](https://github.com/LeM9700/muslimApp) : application de pratique quotidienne, [publiée sur l'App Store](https://apps.apple.com/us/app/deen-coran-hadith-qibla/id6817428500)
`Flutter` `Firestore` `GitHub Actions` `TestFlight`

- Horaires de prière avec notifications, Coran traduit avec audio, boussole Qibla, hadiths sourcés, quiz quotidien ; interface en français, anglais et arabe
- Contenu servi seulement après relecture, règles Firestore en lecture seule et refus par défaut ; aucun compte, aucune donnée collectée
- Planification des notifications isolée du plugin et testée unitairement (96 tests) ; build, signature et envoi sur TestFlight automatisés à chaque tag

### [luna-bot](https://github.com/LeM9700/luna-bot) : agent conversationnel à mémoire sémantique
`FastAPI` `LangChain` `pgvector` `Node.js` `React` `Docker Compose` `Stripe`

- **Mémoire sémantique** : extraction par LLM, déduplication, rappel classé par similarité × importance (pgvector)
- **Boucle d'amélioration des prompts** : analyse des conversations, nouvelle version activée seulement après validation humaine
- Sept services orchestrés avec Docker Compose, interface web React de pilotage, abonnement Stripe par webhooks signés

### [erp-intern-backend](https://github.com/LeM9700/erp-intern-backend) : suivi des stagiaires
`FastAPI` `SQLAlchemy 2 async` `PostgreSQL` `S3 / R2` `pytest`

- Pointage avec photo et règles de temps de travail appliquées côté serveur (durée max, pauses, repos obligatoire)
- Tâches avec preuves, validation et commentaires, journal d'activité et tableau de bord admin
- 179 tests pytest, rate limiting, refus de démarrer en production avec des secrets par défaut

### [Vite & Gourmand](https://github.com/LeM9700/vite-gourmand-app) : commande de menus traiteur, projet du titre professionnel
`Flutter` `FastAPI` `PostgreSQL` `MongoDB` `JWT` `GitHub Actions`

- App Flutter (web et mobile) et [API FastAPI](https://github.com/LeM9700/vite-gourmand-api) déployées sur Netlify et Railway
- Trois rôles (client, employé, admin), cycle de vie des commandes, stocks et allergènes, emails transactionnels, statistiques agrégées dans MongoDB
- 281 tests (97 côté API, 184 côté app, dont tests d'intégration), CI sur chaque push

## Comment je travaille

```mermaid
flowchart LR
    A[Cadrage métier] --> B[Spec + ADR]
    B --> C[Agents de dev]
    C --> D[Review humaine<br/>+ tests CI]
    D --> E[Staging]
    E --> F[Prod + runbook]
```

- Les agents écrivent une large part du code. Je fixe l'architecture, je relis chaque PR, et rien ne part en prod sans tests.
- Architecture en couches (routes → services → repositories), conventional commits, PR systématiques, documentation par module.

## Stack

**Langages** : Python, TypeScript, Dart, Rust (en apprentissage)
**Frameworks** : FastAPI, Next.js / React, Flutter
**Données** : PostgreSQL, Supabase (RLS, pgvector), Redis, MongoDB
**IA** : Claude / API Anthropic, Claude Code, LangChain, MCP, Ollama
**Infra** : Docker, Railway, GitHub Actions

## Certifications

- Titre professionnel Développeur Web et Web Mobile
- Google : [Cybersecurity Professional Certificate](https://coursera.org/verify/professional-cert/CJMGLCC4RW8L) (2026, 9 cours : réseaux, Linux, SQL, SIEM, IDS, Python) · [Generative AI Leader Professional Certificate](https://coursera.org/verify/professional-cert/8XU0PUH24ICB) (2026, 5 cours : fondamentaux, agents, déploiement en organisation)
- Anthropic Academy : [Claude Code in Action](https://verify.skilljar.com/c/h9x7qk6vev7b) (2026) · [Claude 101](https://verify.skilljar.com/c/qrxpui8p36jv) · [Introduction to Claude Cowork](https://verify.skilljar.com/c/8qcmkrcgkpf4) · [AI Fluency for educators](https://verify.skilljar.com/c/58vszsrrohyn) · [AI Fluency for students](https://verify.skilljar.com/c/zaiqj5q8w6wu)

## Contact

[mwd-academy.fr](https://mwd-academy.fr) · [LinkedIn](https://www.linkedin.com/in/malik-el-boazzati-38733b372)
