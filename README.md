<p align="center">
  <img src=".github/assets/profile-header.svg" alt="Andreww — Software Engineering and Systems Development" width="100%">
</p>

# Andreww

**Founder, DevBig Studio** · Software Engineering & Systems Development · Jakarta, Indonesia

[Email](mailto:alyandra5b@gmail.com) · [GitHub repositories](https://github.com/zomop?tab=repositories)

---

## Professional Overview

I work in software engineering and systems development, with a technical focus on numerical computing, backend and infrastructure engineering, and Linux audio and sound systems. My current work centers on numerical software in Rust and Python, server-side systems with verifiable behaviour, and infrastructure that is observable and reproducible.

The projects below are linked to their source repositories. Descriptions reflect what is implemented in those repositories; project documentation is cited where a claim needs verification.

## Areas of Expertise

| Area | Scope |
| :--- | :--- |
| Software Engineering | System design, implementation, testing, CI, documentation |
| Systems Development — Aviation & Defense Technology | Engineering focus area for systems development |
| Linux Audio, ALSA & Sound Systems | Technical focus area for low-level systems work |
| Numerical Computing | Tensors, automatic differentiation, dense and sparse linear algebra, high-precision arithmetic |
| Backend & Infrastructure Engineering | HTTP APIs, authentication, scheduled services, containers, health and observability |

This section describes areas of technical focus. It is not a list of employers, certifications, or delivered contracts.

## Selected Engineering Projects

### [NCLY](https://github.com/zomop/ncly) — Numerical computing library for Rust

A numerical computing library providing N-dimensional strided tensors, forward- and reverse-mode automatic differentiation, dense linear algebra, and sparse solvers, with Python bindings.

- **Technologies:** Rust (10-crate Cargo workspace: `core`, `tensor`, `autodiff`, `linalg`, `sparse`, `simd`, `graph`, `compiler`, `python`, `ncly`), Python bindings
- **Status:** Active development — see the [architecture documentation](https://github.com/zomop/ncly/blob/main/docs/architecture.md)
- **License:** MIT
- **Repository:** <https://github.com/zomop/ncly>

### [PiProject](https://github.com/zomop/PiProject) — High-precision π computation and verification

Computes π to a configurable number of digits using the Chudnovsky algorithm with binary splitting on GMPY2 arbitrary-precision arithmetic. Results are checked with an independent verification engine, including BBP hexadecimal spot checks, rather than being trusted from the computation path alone.

- **Technologies:** Python, GMPY2, Chudnovsky algorithm, binary splitting, BBP verification
- **Status:** Active — automated test suite and CI in repository
- **Repository:** <https://github.com/zomop/PiProject>

### [Zomai](https://github.com/zomop/Zomai) — Discord bot service

A multifunctional Discord bot providing economy and games, image profile cards, moderation, GitHub notifications, and an admin panel through chat commands. Runtime is split between a long-running gateway process coordinated through GitHub Actions and a serverless interactions endpoint; state is stored as AES-256-GCM encrypted JSON.

- **Technologies:** Node.js, discord.js v14, Vercel, GitHub Actions
- **Status:** Deployed service — see repository documentation for the current operational model
- **License:** MIT
- **Repository:** <https://github.com/zomop/Zomai>

### [BURIAL](https://github.com/zomop/Burial) — Emergency-event detection and alerting

Polls the public USGS earthquake GeoJSON feed, validates and normalizes events, deduplicates them atomically in SQLite, evaluates configurable magnitude alerts, and records Discord webhook delivery outcomes. Runs as a non-root Docker container; it is an information and alerting system, not a prediction or emergency-response system.

- **Technologies:** Python, SQLite, Docker
- **Status:** Stable, v0.1 — default branch `development`
- **Repository:** <https://github.com/zomop/Burial>

### [BLACKOUT](https://github.com/zomop/blackout-backend) — Authentication and game API

Express and Prisma backend providing authentication (JWT), health endpoints, and a dungeon game API, with an explicit CORS policy and required secrets managed through environment variables.

- **Technologies:** TypeScript, Express, Prisma, JWT
- **Status:** In development — backend and [frontend](https://github.com/zomop/blackout-frontend) in separate repositories
- **Repository:** <https://github.com/zomop/blackout-backend>

### [LUMA](https://github.com/zomop/LUMA) — Social network MVP with scanner simulation

A technology-oriented social network MVP with an offline Mini LiDAR simulator and an extensible Bluetooth time-of-flight protocol seam: TypeScript REST API with Prisma and PostgreSQL, plus a Kotlin/Jetpack Compose Android app shell with Canvas point-cloud rendering.

- **Technologies:** TypeScript, Prisma, PostgreSQL, Kotlin, Jetpack Compose
- **Status:** MVP — limitations documented in the repository
- **Repository:** <https://github.com/zomop/LUMA>

## Technical Stack

**Languages:** Rust, TypeScript, JavaScript, Python, Kotlin

**Backend & data:** Node.js, Express, Prisma, SQLite, PostgreSQL, JWT

**Infrastructure & tooling:** Docker, GitHub Actions, Vercel, Linux, Git

Stack entries above are limited to technologies used in the repositories linked in this profile.

## Open-Source Contributions

Public work is published under <https://github.com/zomop>. Forks and third-party repositories are not presented here as authored work, and contributions to external projects are not claimed in this profile.

## Engineering Work

Professional work at **DevBig Studio** is not documented through public repositories on this account. No employment history, certifications, or client metrics are stated in this profile; project status and capabilities should be assessed from the linked repositories.

## Contact & Professional Links

- **Email:** [alyandra5b@gmail.com](mailto:alyandra5b@gmail.com)
- **GitHub:** [@zomop](https://github.com/zomop)
- **All repositories:** <https://github.com/zomop?tab=repositories>
- **Location:** Jakarta, Indonesia (UTC+7)

*Profile maintained as a factual engineering reference. Claims are limited to what can be verified in the linked repositories.*
