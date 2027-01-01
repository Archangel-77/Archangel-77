# Panagiotis Panageas

**Python & Linux systems developer — backend, automation and local AI.**

[![Email](https://img.shields.io/badge/panpanageas@gmail.com-0B7285?style=flat-square&logo=gmail&logoColor=white)](mailto:panpanageas@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Panagiotis_Panageas-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/panagiotis-panageas-017ba1213)
[![CV](https://img.shields.io/badge/CV-view_online-2F9E44?style=flat-square&logo=readthedocs&logoColor=white)](https://archangel-77.github.io/cv/)
[![Hire me](https://img.shields.io/badge/Hire_me-contract_work-F0A93A?style=flat-square&logo=handshake&logoColor=white)](https://archangel-77.github.io/for-hire/)
[![PyPI](https://img.shields.io/badge/PyPI-conductor--task--queue-3775A9?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/project/conductor-task-queue/)

---

## Featured projects

| Project | What it does | Stack |
| :------ | :----------- | :---- |
| **[marta-dworak-os](https://github.com/Archangel-77/marta-dworak-os)** | Language-first Linux OS: a local Ollama model proposes intent and a Rust transaction layer applies atomic, reversible changes; Debian floor, ISO and USB installers, QEMU validation. | Rust, Bash, Debian, systemd, GRUB, LUKS2/TPM 2.0, GTK4, QEMU |
| **[conductor](https://github.com/Archangel-77/conductor)** | Async task queue for Python on PostgreSQL, MySQL/MariaDB or SQLite with no broker; published on PyPI as `conductor-task-queue`. | Python, asyncio, SQLAlchemy, PostgreSQL, gRPC, Docker |
| **[feedstream](https://github.com/Archangel-77/feedstream)** | Live AIS ship-position ingestion over WebSocket, served through FastAPI with Redis caching, Prometheus metrics and Grafana dashboards. | Python, FastAPI, WebSocket, Redis, PostgreSQL, Docker, Prometheus |
| **[hutsix-public](https://github.com/Archangel-77/hutsix-public)** | Showcase and releases for Hutsix, a commercial Windows desktop automation app with OpenCV/CUDA visual triggers. | Python, PySide6, OpenCV (CUDA), Tkinter |
| **[task-manager-api](https://github.com/Archangel-77/task-manager-api)** | FastAPI task API with JWT auth, per-user ownership, async SQLAlchemy, Alembic migrations and pytest coverage. | Python, FastAPI, SQLAlchemy, Alembic, PostgreSQL, Docker, pytest |

## Tech Stack

Python · Bash · Linux (Debian/Ubuntu) · systemd · Docker · Git · Rust · FastAPI · Ollama

---

## About

I'm a Python and Linux systems developer and the Founder & Developer of Hutsix, a commercial Windows automation app; I worked as a back end developer at FlameVerse AI, a career-guidance platform, until November 2026. My work is mostly backend services and automation: FastAPI and SQLAlchemy services, asyncio workers, pytest suites, and desktop apps in PySide6 and Tkinter. I also built Marta Dworak OS, a language-first Linux operating system where a local model turns natural language into atomic, rollback-capable transactions; its transaction layer is a Rust crate and its floor, ISO and USB images are built with shell scripts. On Hutsix I wrote the core and the UI myself and used AI assistance for much of the rest; in Conductor, feedstream, Marta Dworak OS, my TypeScript GitHub App and my other repositories I specified the architecture and AI wrote most of the implementation, which I review, test and operate. I'm early in my career and don't claim senior-level experience — everything here is something I can walk through in an interview — and I'm open to freelance and contract work, remote only.

---

## Project deep dives

### Marta Dworak OS

A language-first Linux operating system built on a Debian floor that boots into KDE Plasma 6 Wayland and a full-screen GTK4 shell over a local Ollama model; every change goes through a transaction layer. The model produces intent only — a structured proposal — and the Rust `tx` crate resolves it into atomic, reversible transactions with preconditions and an fsync'd JSONL journal; the floor boots with no model present and falls back to the `marta` CLI on tty1 and a passwordless serial console. Shell scripts build the floor image (GRUB for BIOS and UEFI), the installer ISO and the USB image; the installer checks payload checksums before writing and offers LUKS2 root encryption with TPM 2.0 PCR 7 auto-unlock. Images boot under Secure Boot with Debian-signed shim, GRUB and kernel; `check-os.sh` validates the image in QEMU (79 checks under BIOS and UEFI), and GitHub Actions runs `cargo fmt`, clippy and tests, the no-model harness, benchmarks and ARM64/RISC-V builds: [Archangel-77/marta-dworak-os](https://github.com/Archangel-77/marta-dworak-os) (MIT).

```mermaid
flowchart LR
    U[intent] --> M[local model: proposal only]
    M --> T[transaction layer in Rust]
    T -->|preconditions, atomic diff| J[(journal and disk)]
    T -.rollback.-> J
    J --> W[watchdog reconciles]
```

### Conductor

An async task queue for Python that runs on PostgreSQL, MySQL/MariaDB or SQLite instead of Redis or a broker, published on PyPI as [`conductor-task-queue`](https://pypi.org/project/conductor-task-queue/) (v0.4.1). Workers claim a task and mark it processing in the same statement with `FOR UPDATE SKIP LOCKED`, so two workers cannot take the same row. Retries default to exponential backoff, exhausted tasks go to a dead-letter queue, and recurring tasks, workflow DAGs with conditional nodes and immutable versions (v0.4.0), upstream-result payload templates (v0.4.1), priority routes, per-task-type circuit breakers, gRPC and HTTP APIs and a React dashboard are included. About 12,000 lines of Python with about the same amount of test code: [Archangel-77/conductor](https://github.com/Archangel-77/conductor).

```mermaid
flowchart LR
    A[submit] --> B[(pending)]
    B -->|"FOR UPDATE SKIP LOCKED"| C[worker claims]
    C --> D[processing]
    D -->|success| E[done]
    D -->|failure| F{attempts left?}
    F -->|yes, backoff| B
    F -->|no| G[(dead letter)]
```

Design note: [Why Conductor claims with `FOR UPDATE SKIP LOCKED`](https://github.com/Archangel-77/conductor/blob/master/docs/why-skip-locked.md).

### feedstream

A Python service that ingests live AIS ship positions over a WebSocket and serves them through FastAPI. Writes are deduplicated on an MMSI / message-type / timestamp key with `ON CONFLICT DO NOTHING`, so a replay inserts nothing; the upstream connection retries with random exponential backoff behind a circuit breaker, and Redis caches query results. Prometheus metrics, Grafana dashboards, rate limiting, a retention job and six architecture ADRs are part of the repository; it runs on Docker Compose and is live at [feedstream-wnoj.onrender.com](https://feedstream-wnoj.onrender.com/healthz).

```mermaid
flowchart LR
    A[AIS WebSocket] -->|reconnect + backoff| B[ingestion worker]
    B -->|"ON CONFLICT DO NOTHING"| C[(PostgreSQL)]
    B --> D[Prometheus metrics]
    C --> E[FastAPI]
    E --> F[(Redis cache)]
    D --> G[Grafana]
```

[Archangel-77/feedstream](https://github.com/Archangel-77/feedstream)

### Hutsix

A Windows desktop automation app written in Python with PySide6, sold commercially since 2026 and now at 29 releases (latest v6.0.0, December 2026, on Python 3.14 with an OpenCV 4.12 CUDA runtime). I wrote its core and its UI myself, with AI assistance for much of the remaining code; profiles bind triggers (hotkeys, pixel colour, OpenCV template matching, OCR text, AI image triggers) to recorded keyboard and mouse actions, with cooldowns and a focus guard. The studio site is [gethutsix.com](https://gethutsix.com/); source is private — see the [showcase and MSI downloads](https://github.com/Archangel-77/hutsix-public) or the [storefront](https://panpanageas.gumroad.com/l/rrstan).

```mermaid
flowchart LR
    P[profile] --> W[watchdog workers]
    W --> T{trigger match?}
    T -->|no| D[diagnostics]
    T -->|yes| C{cooldown and focus guard}
    C -->|blocked| D
    C -->|allowed| A[action executor]
    A --> D
```

### agent-pr-firewall

A GitHub App written in TypeScript that receives `pull_request` webhooks, verifies the `x-hub-signature-256` signature and evaluates six policies: draft status, issue reference, protected paths, secret patterns, PR size and description length. It publishes a check run and upserts a single managed PR comment; if file inspection fails, the decision is `block`. Vitest tests and a Docker setup are included: [Archangel-77/agent-pr-firewall](https://github.com/Archangel-77/agent-pr-firewall).

```mermaid
flowchart LR
    A[GitHub pull_request webhook] -->|"x-hub-signature-256"| B[webhook handler]
    B --> C[policy engine]
    C -->|pass / warn / block| D[check run + managed PR comment]
```

---

## All repositories

### Public

| Repository | What it is |
| :--------- | :--------- |
| [Archangel-77](https://github.com/Archangel-77/Archangel-77) | This profile README (the old CV URL redirects to the user site) |
| [hutsix-public](https://github.com/Archangel-77/hutsix-public) | Hutsix showcase, MSI downloads and release manifest |
| [marta-dworak-os](https://github.com/Archangel-77/marta-dworak-os) | Language-first Linux operating system: Rust transaction layer, Debian floor, Plasma 6 Wayland and GTK4 shell, ISO/USB installers (MIT) |
| [conductor](https://github.com/Archangel-77/conductor) | Async task queue on PostgreSQL, MySQL/MariaDB or SQLite; on PyPI |
| [feedstream](https://github.com/Archangel-77/feedstream) | Live AIS ingestion and query service with Postgres, Redis, Prometheus and Grafana |
| [agent-pr-firewall](https://github.com/Archangel-77/agent-pr-firewall) | GitHub App that verifies webhook signatures, checks pull requests against policies and publishes a check run (TypeScript) |
| [task-manager-api](https://github.com/Archangel-77/task-manager-api) | FastAPI service with JWT auth, Alembic migrations and `owner_id` scoping; pytest covers auth and CRUD |
| [event-driven-task-engine](https://github.com/Archangel-77/event-driven-task-engine) | Thread-based worker engine with priority scheduling and graceful shutdown |
| [ollama-vscode-agent](https://github.com/Archangel-77/ollama-vscode-agent) | VS Code extension for local Ollama models: chat, context, reviewed edits and approved terminal commands |
| [Project_33-Tennis-Club-Ranking](https://github.com/Archangel-77/Project_33-Tennis-Club-Ranking) | Fork of a team project — a tennis ladder app |
| [for-hire](https://github.com/Archangel-77/for-hire) | Landing page for contract work, published at [archangel-77.github.io/for-hire](https://archangel-77.github.io/for-hire/) |
| [appforge-releases](https://github.com/Archangel-77/appforge-releases) | AppForge installer and release manifest, no source |
| [tradeproof-legal](https://github.com/Archangel-77/tradeproof-legal) | Privacy policy for the TradeProof Android app |
| [Archangel-77.github.io](https://github.com/Archangel-77/Archangel-77.github.io) | GitHub Pages user-site root: hosts the CV, robots.txt, sitemap and IndexNow key |

### Private

| Repository | What it is |
| :--------- | :--------- |
| hutsix | Source of the commercial automation app above |
| hutsix-software | Software-services studio site, business plan and prospective-client pipeline |
| appforge | Windows app builder: a cloud model plans, a local GPU model implements, then a verify-and-repair loop |
| tradeproof | Android app that turns photographed receipts into invoice PDFs |
| glaucometrics | Clinician-in-the-loop glaucoma record keeping and decision support |
| listing-copilot | Next.js real-estate SaaS scaffold with AI listing copy, buyer inbox and Stripe billing |
| promo-hutsix | Twitch outreach pipeline: collects, qualifies, drafts and records outreach; sends only after approval |
| project_x | Dataset generation and YOLOX training platform |
| RenewalRadar | Early Next.js scaffold for a renewal-risk product |
| replykit | Chrome extension for reusable snippets |
| django-digital-products | Early Django storefront experiment, unfinished |
| project_x_public | README for the private pipeline platform, no source |

---

## Skills

| Solid | Working knowledge | Learning |
| :---- | :---------------- | :------- |
| Python | asyncio | Kotlin |
| FastAPI | Alembic | Next.js |
| SQLAlchemy | Redis | |
| PostgreSQL | Docker | |
| pytest | GitHub Actions | |
| PySide6 | OpenCV | |
| Git | PyTorch | |
| Linux | TypeScript | |
| Bash | Rust | |
| systemd | Prometheus | |
| | gRPC | |
| | SQLite | |

---

## Education

**B.Sc. Computer Science** — Hellenic Open University (in progress).

---

## Training

**Google Bootcamp 2022–23** — e-codeorama, a team project to build a visual Python coding app for children.

---

## Contact

**Open to freelance and contract roles — remote only.**

[panpanageas@gmail.com](mailto:panpanageas@gmail.com) · [Hire me](https://archangel-77.github.io/for-hire/) · [LinkedIn](https://www.linkedin.com/in/panagiotis-panageas-017ba1213) · [CV](https://archangel-77.github.io/cv/) · [gethutsix.com](https://gethutsix.com/)