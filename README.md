# ClinicBridge

> **Secure-by-design clinic management MVP (Minimum Viable Product): multi-tenant isolation, MFA, PII masking and audit trails, with 64 automated security tests in CI.**

![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Security tests](https://img.shields.io/badge/security%20tests-64%2F64-success)
![Status](https://img.shields.io/badge/status-local%20MVP%2C%20synthetic%20data-orange)

🇧🇷 [Versão em português (completa)](README.pt-BR.md)

![Security and governance screen](docs/screenshots/04-security.png)

> ⚠️ **Local MVP with 100% synthetic data.** Not in production, not a legal electronic health record, does not issue legally binding prescriptions, and makes no claim of full compliance with LGPD (Brazil's General Data Protection Law), HIPAA (Health Insurance Portability and Accountability Act), CFM or ICP-Brasil. Details in [`docs/security-notes.md`](docs/security-notes.md).

## What it is

A modular "Clinic OS" for small clinics. It started as **secure migration** of messy spreadsheets and legacy systems into a clean, auditable, per-clinic database, and grew into admin modules (scheduling, billing, records v0.1, medical documents, services, insurance, inventory, reports, governance) that all share the same invariants: **tenant isolation, role-based authorization, audit and PII (Personally Identifiable Information) minimization**.

## What this demonstrates

- 🏢 **Strict multi-tenant isolation:** `clinica_id` enforced in **every DAO (Data Access Object)**; cross-tenant access returns a **generic 404** (`patient_not_found`) to prevent enumeration; no `listAll` methods.
- 🔑 **Strong authentication:** **argon2id** password hashing, **MFA (Multi-Factor Authentication) / TOTP (Time-based One-Time Password)** with the secret **encrypted at rest (AES-256-GCM)** plus backup codes, JWT (JSON Web Token) sessions and login rate limiting.
- 🛡️ **Privacy by default:** CPF (Brazilian national ID) always masked, insurance member data masked; logs and audit are **metadata-only** (never ID numbers, names, phones or emails).
- 🧾 **Append-only audit** plus a dedicated **read-audit** for clinical data; no hard deletes on sensitive entities (archive, never delete).
- 📥 **Safe import and upload:** file type checked by **magic bytes**, not extension; private storage with random names and SHA-256; exports **neutralize CSV (Comma-Separated Values) formula injection**; retention runs as **dry-run** only.
- 🚧 **Backend is the defense:** the frontend never makes security decisions; role authorization + clinical grants + governance (`requireClinicGovernance`).
- 🔒 **Secure configuration:** production boot guards, secrets only via env, and a **CI gate that fails the build** if any sensitive file (`.env`, `.pem`, `.csv`, `.xlsx`, dumps…) is tracked by git.

## Security requirements (R01–R10)

| # | Requirement | # | Requirement |
|---|---|---|---|
| R01 | Secure authentication and JWT sessions | R06 | MFA/TOTP and auth secret protection |
| R02 | Role-based authorization, clinical grants and governance | R07 | Safe uploads, imports and exports |
| R03 | Multi-tenant isolation per clinic | R08 | Rate limiting and abuse protection |
| R04 | LGPD protection of PII and clinical data | R09 | Secure per-environment config and production locks |
| R05 | Metadata-only audit and traceability | R10 | Operational security and local/staging infrastructure |

Each requirement maps to controls in the code **and** to automated tests, grouping the [64 catalogued controls](docs/security-controls-catalog.md).

## Tests and CI

```bash
pnpm test:security                        # 64 security tests (R01–R10), no database needed
pnpm --filter backend test:integration    # tenant, governance and billing against real Postgres
```

GitHub Actions [`security-checks`](.github/workflows/security-checks.yml) runs on every push and PR (pull request) to `main`: frozen-lockfile install → sensitive-file gate → typecheck → build → security tests → integration tests against an ephemeral Postgres with migrations applied.

## Architecture and stack

```
HTTP → Controller (input validation at the edge)
     → Service (business rules, testable without the web layer)
     → DAO (parameterized queries, ALWAYS filtered by clinica_id)
     → PostgreSQL
```

Node.js 20 · Express · TypeScript (strict) · React + Vite + TanStack Query · PostgreSQL 15 (20 migrations) · Redis 7 (optional) · Docker Compose · Nginx reverse proxy with local TLS (Transport Layer Security) · pnpm workspace

## Run locally

Requires Node.js ≥ 20 (`nvm use` reads `.nvmrc`), pnpm ≥ 9, Docker + Docker Compose.

```bash
cp .env.example .env
openssl rand -hex 32                      # paste the result as JWT_SECRET (≥ 48 chars)
pnpm install
docker compose up -d postgres
pnpm --filter backend migrate:latest
pnpm --filter backend dev                 # API → http://localhost:3001
pnpm --filter frontend dev                # Web → http://localhost:5173
curl http://localhost:3001/health         # smoke test

# Optional guided demo with a fictional clinic ("Clínica Demo Aurora")
ALLOW_DEMO_SEED=true pnpm --filter backend seed:demo:full
```

Never commit `.env`. The source of truth for variables is [`.env.example`](.env.example).

## Screenshots

| Dashboard | Patients (PII masked, tenant-isolated) | CI on GitHub Actions |
|---|---|---|
| ![Dashboard](docs/screenshots/02-dashboard.png) | ![Patients](docs/screenshots/03-patients.png) | ![CI](docs/screenshots/07-ci-github-actions.png) |

More screens, the full module table, the honest roadmap and all notices are in the [Portuguese README](README.pt-BR.md) and [`docs/roadmap-next-phase.md`](docs/roadmap-next-phase.md).

---

Built by **Marco Rodrigues** · [github.com/MarcoRodrigues00](https://github.com/MarcoRodrigues00) · CompTIA Security+ · [MIT License](LICENSE)
