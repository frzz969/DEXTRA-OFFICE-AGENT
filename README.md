# DEXTRA

**Governed Enterprise AI Workforce & Operations Platform.**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-App%20Router-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?logo=pnpm&logoColor=white)](https://pnpm.io/)
[![Turborepo](https://img.shields.io/badge/Turborepo-monorepo-EF4444?logo=turborepo&logoColor=white)](https://turborepo.com/)

## Overview

DEXTRA menggabungkan tiga lapisan dalam satu platform:

- **Application Layer**: dashboard, workspace, dan halaman bisnis di `apps/web`.
- **Intelligence Layer**: WorkBuddy, orkestrasi agent, tools, dan workflow di `packages/ai-core`, `agent-runtime`, `agent-registry`, dan `workflow-engine`.
- **Governance Layer**: permission, approval, policy enforcement, dan audit trail di `packages/governance` dan `apps/api`.

AI orchestration adalah pusat produk. HR, Finance, Inventory, dan Operations adalah domain bisnis yang dikelola agent khusus di bawah pengawasan governance.

Ini target architecture. Mulai sebagai modular monolith; pisahkan service hanya bila benar-benar dibutuhkan. Status implementasi dijaga apa adanya di [`docs/architecture/implementation-status.md`](docs/architecture/implementation-status.md): UI web sudah build tetapi masih memakai mock store, backend FastAPI masih diport, dan `apps/worker` masih kerangka.

## Fitur

- Dashboard eksekutif dengan ringkasan lintas domain.
- Empat domain bisnis: HR, Finance, Inventory, dan Operations.
- WorkBuddy workspace dengan command palette, notification drawer, dan agent inspector.
- Approval center, governance policy, dan audit log viewer.
- Governance chain: policy, approval, mandate, execution, lalu audit.
- Tiga contoh definisi workflow di `workflows/`: leave approval, payroll estimation, dan procurement approval.
- Paket persona WorkBuddy di `workbuddy/`, siap diimpor sebagai "my expert".
- Auth backend dengan RBAC, capability, TOTP/MFA, dan pemisahan tenant.

## Tech Stack

| Area               | Keputusan                                                  |
|--------------------|------------------------------------------------------------|
| Repository         | Monorepo                                                   |
| Monorepo tooling   | Turborepo                                                  |
| Package manager    | PNPM                                                       |
| Language           | TypeScript                                                 |
| Frontend           | Next.js (App Router), Office Agent design                  |
| Backend            | FastAPI (Python), port dari DEXTRA reference               |
| Database           | SQLite (dev) / PostgreSQL (target)                         |
| ORM                | SQLAlchemy 2 + Alembic                                     |
| Queue              | Belum ada; `apps/worker` masih kerangka                    |
| Validation         | Pydantic (backend); belum ada skema Zod bersama            |
| UI                 | Tailwind + reusable components                             |
| AI                 | Provider-agnostic; belum ada provider terpasang di backend |
| Agent architecture | Kontrak orchestration; runtime agent belum berjalan        |
| Governance         | RBAC + capability + policy/approval/mandate                |
| Testing            | pytest (backend). Runner JS belum terpasang                |

## Struktur

```text
apps/            web (Next.js), api (FastAPI), worker (kerangka)
packages/        ui, design-system, database, contracts, auth, ai-core,
                 agent-runtime, agent-registry, governance, workflow-engine,
                 integrations, notifications, analytics, shared, config
workflows/       definisi workflow AI (JSON)
workbuddy/       persona agent dan paket expert WorkBuddy
docs/            arsitektur, agent, modul, API, database, deployment, decisions
infrastructure/  Dockerfile web/api dan docker-compose
scripts/         check-env.mjs
tests/           strategi testing
```

## Requirements

- Node.js 22 (sama dengan CI)
- pnpm 10
- Python 3.11+ untuk backend
- PostgreSQL opsional; dev default memakai SQLite

## Installation

```bash
git clone https://github.com/frzz969/DEXTRA-OFFICE-AGENT.git
cd DEXTRA-OFFICE-AGENT
pnpm install
cp .env.example .env
```

Backend (opsional):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

`psycopg` sengaja opsional karena belum ada wheel untuk Termux/Android. Pasang extra `postgres` hanya bila memakai PostgreSQL.

## Usage

```bash
pnpm dev            # turbo dev
pnpm dev:web        # hanya Next.js, port 3000
pnpm typecheck
pnpm lint
pnpm test
node scripts/check-env.mjs
```

Test backend:

```bash
python -m pytest
```

## Screenshots

| Overview                                          | Agents                                        |
|---------------------------------------------------|-----------------------------------------------|
| ![Overview](docs/presentation/shots/overview.png) | ![Agents](docs/presentation/shots/agents.png) |

Screenshot berasal dari UI yang masih memakai mock store. Integrasi API belum tersambung.

## Dokumentasi

- [`AGENTS.md`](AGENTS.md): aturan kerja untuk manusia dan coding agent.
- [`design.md`](design.md): aturan visual dan design system.
- [`docs/README.md`](docs/README.md): indeks seluruh dokumentasi.
- [`docs/architecture/overview.md`](docs/architecture/overview.md): gambaran arsitektur.
- [`docs/architecture/implementation-status.md`](docs/architecture/implementation-status.md): status implementasi yang jujur.
- [`docs/decisions/0002-backend-fastapi.md`](docs/decisions/0002-backend-fastapi.md): alasan backend FastAPI, bukan TypeScript.
- [`docs/API-CONTRACT-P7-P12.md`](docs/API-CONTRACT-P7-P12.md): kontrak endpoint dan daftar rute terverifikasi.

## Contributing

Kontribusi lewat issue atau pull request. Baca `AGENTS.md` dan `design.md` sebelum menulis kode, lalu ikuti [template PR](.github/PULL_REQUEST_TEMPLATE.md).

## Author

**Faras Fadhil Firdaus**

- GitHub: [@frzz969](https://github.com/frzz969)
- Portfolio: [frzz969.github.io/portofolio-faraz](https://frzz969.github.io/portofolio-faraz/)
