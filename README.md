<p align="center">
  <img src="assets/header.svg" alt="Malik El Boazzati, AI Engineer: agentic systems and production backends" width="100%">
</p>

<p align="center">
  <a href="https://lem9700.github.io"><img src="assets/cta.svg" alt="Explore the interactive portfolio" height="44"></a>
</p>

I build systems where LLM agents do real business work, and the infrastructure that makes them reliable in production: multi-tenancy, security, payments, observability.

Founder of **[MWD](https://mwd-academy.fr)** in Montpellier, France. I ship production software for small businesses in food service, EV charging and the music industry.

## What I build

| Area | In practice |
|---|---|
| **Agents & LLMs** | LLM extraction pipelines (Claude) with checks and human review, an agentic dev loop *spec → plan → exec → audit*, MCP integrations |
| **Evaluation & security** | An RL-ready benchmark of multi-tenant isolation flaws for LLM agents, with a verifiable reward and an audited verifier; PostgreSQL row level security, secret hygiene, written threat models |
| **SaaS backends** | Async FastAPI, schema-per-tenant PostgreSQL isolation, Stripe Connect, async workers, Redis pub/sub |
| **Products** | Flutter apps live on the App Store and Google Play, React / Next.js back-offices |
<!-- | **Systems** | Rust: re-enable once a public Rust repo is pinned | -->

## Featured projects

### [tenant-breach-bench](https://github.com/LeM9700/tenant-breach-bench): can an LLM agent fix a cross-tenant leak?
`Python` `PostgreSQL` `RLS` `Anthropic API` `Ollama` `pytest` `GitHub Actions`

A benchmark and reinforcement-learning environment. Each episode creates a multi-tenant PostgreSQL database with realistic isolation flaws; the agent investigates, proves the leak and fixes it.

- **8 flaw families**, generated from a seed: RLS never enabled, over-permissive policy, `SECURITY DEFINER`, view, `search_path` hijack, write without `WITH CHECK`, table owned by the application role, and a clean episode that measures over-correction
- **Binary reward, no LLM judge**: SQL probes play the attacker, then a legitimate tenant. The leak must be closed **and** the application must still work
- **Results**: Claude Sonnet 5.5 solves 99% of episodes, Haiku 5.5 95%; Haiku drops to 57% on table ownership (p = 1.2 × 10⁻⁵). Both models miss the same flaw by reasoning about the present state rather than what an attacker can build. Qwen 2.5 7B solves none of the breached episodes: the starting point for fine-tuning
- **Measurement audited in public**: a verifier false negative, an unscored leak and truncated responses, each fixed with regression tests, a changelog and ADRs. 185 tests, CI on PostgreSQL 15, 16 and 17

### [api-kitchen](https://github.com/LeM9700/api-kitchen): multi-tenant SaaS for restaurants
`FastAPI` `SQLAlchemy 2 async` `PostgreSQL` `Redis` `MongoDB` `Stripe Connect` `arq`

- Data isolation **with one PostgreSQL schema per tenant** (`tenant_{slug}`), Alembic migrations applied to every tenant
- JWT auth, revocable refresh tokens and **TOTP MFA** for admin roles, rate limiting, liveness and readiness probes
- Separate async worker (emails, stock alerts, aggregations, cron), **k6 load test** (p95 baseline)
- CI required before merge, 8 architecture decision records, `RUNBOOK.md` (rollback, Stripe webhook replay), `PRIVACY.md`

### Ô'Stud: booking platform for artists and studios
`Flutter` `React` `FastAPI` `PostgreSQL` `Stripe`

- Mobile app **in production** on the App Store and Google Play
- Studio sourcing pipeline: Google Places, website reading, **structured extraction with Claude**, admin review before publishing, API budget cap
- PostgreSQL full-text search (GIN index, `unaccent`)
- Private code

### [Deen](https://github.com/LeM9700/muslimApp): daily practice app, [live on the App Store](https://apps.apple.com/us/app/deen-coran-hadith-qibla/id6817428500)
`Flutter` `Firestore` `GitHub Actions` `TestFlight`

- Prayer times with notifications, translated Quran with audio, Qibla compass, sourced hadiths, daily quiz; French, English and Arabic interface
- Content served only once reviewed, read-only Firestore rules with deny by default; no account, no data collected
- Notification planning isolated from the plugin and unit-tested (96 tests); build, signing and TestFlight upload automated on every tag

### [luna-bot](https://github.com/LeM9700/luna-bot): conversational agent with semantic memory
`FastAPI` `LangChain` `pgvector` `Node.js` `React` `Docker Compose` `Stripe`

- **Semantic memory**: LLM extraction, deduplication, recall ranked by similarity × importance (pgvector)
- **Prompt improvement loop**: conversation analysis; a new prompt version goes live only after human approval
- Seven services orchestrated with Docker Compose, React control panel, Stripe subscription through signed webhooks

### [erp-intern-backend](https://github.com/LeM9700/erp-intern-backend): intern management
`FastAPI` `SQLAlchemy 2 async` `PostgreSQL` `S3 / R2` `pytest`

- Clock-in with photo, and working-time rules enforced server-side (maximum duration, breaks, mandatory rest)
- Tasks with proof, approval and comments, activity log and admin dashboard
- 179 pytest tests, rate limiting, refuses to start in production with default secrets

### [Vite & Gourmand](https://github.com/LeM9700/vite-gourmand-app): catering orders, certification project
`Flutter` `FastAPI` `PostgreSQL` `MongoDB` `JWT` `GitHub Actions`

- Flutter app (web and mobile) and [FastAPI API](https://github.com/LeM9700/vite-gourmand-api) deployed on Netlify and Railway
- Three roles (customer, employee, admin), order lifecycle, stock and allergens, transactional emails, statistics aggregated in MongoDB
- 281 tests (97 API, 184 app including integration tests), CI on every push

## How I work

```mermaid
flowchart LR
    A[Business framing] --> B[Spec + ADR]
    B --> C[Coding agents]
    C --> D[Human review<br/>+ CI tests]
    D --> E[Staging]
    E --> F[Prod + runbook]
```

- Agents write a large share of the code. I set the architecture, review every pull request, and nothing reaches production without tests.
- Layered architecture (routes → services → repositories), conventional commits, pull requests by default, documentation per module.

## Stack

**Languages**: Python, TypeScript, Dart, Rust (learning)
**Frameworks**: FastAPI, Next.js / React, Flutter
**Data**: PostgreSQL, Supabase (RLS, pgvector), Redis, MongoDB
**AI**: Claude / Anthropic API, Claude Code, LangChain, MCP, Ollama
**Infra**: Docker, Railway, GitHub Actions

## Certifications

- French state certification: Web and Mobile Web Developer (*Titre professionnel DWWM*)
- Google: [Cybersecurity Professional Certificate](https://coursera.org/verify/professional-cert/CJMGLCC4RW8L) (2026, 9 courses: networks, Linux, SQL, SIEM, IDS, Python) · [Generative AI Leader Professional Certificate](https://coursera.org/verify/professional-cert/8XU0PUH24ICB) (2026, 5 courses: foundations, agents, organisational adoption)
- Anthropic Academy: [Claude Code in Action](https://verify.skilljar.com/c/h9x7qk6vev7b) (2026) · [Claude 101](https://verify.skilljar.com/c/qrxpui8p36jv) · [Introduction to Claude Cowork](https://verify.skilljar.com/c/8qcmkrcgkpf4) · [AI Fluency for educators](https://verify.skilljar.com/c/58vszsrrohyn) · [AI Fluency for students](https://verify.skilljar.com/c/zaiqj5q8w6wu)

## Contact

[mwd-academy.fr](https://mwd-academy.fr) · [LinkedIn](https://www.linkedin.com/in/malik-el-boazzati-38733b372) · [Portfolio](https://lem9700.github.io)
