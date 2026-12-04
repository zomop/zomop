<div align="center">

<img src="./.github/assets/banner.jpg" alt="Andreww — numerical systems, backends, and products" width="100%" />

# Hi, I'm Andreww

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=F59E0B&center=true&vCenter=true&width=650&lines=Numerical+computing+in+Rust;Full-stack+products+that+ship;Discord+bots+that+stay+online;Correctness+before+cleverness" alt="What I do" />

**Full-stack developer building numerical libraries, backends, and products that actually ship.**
Co-Founder & Lead Developer at **DevBig Studio** · Founder at **Andre Technologies**

<a href="mailto:alyandra5b@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
<img src="https://img.shields.io/badge/Jakarta,_Indonesia-1f2937?style=flat-square&logo=googlemaps&logoColor=white" alt="Jakarta, Indonesia" />
<img src="https://img.shields.io/badge/Open_to-Collaboration-f59e0b?style=flat-square" alt="Open to collaboration" />
<a href="#-github-at-a-glance"><img src="https://img.shields.io/badge/Original_repos-22-38bdf8?style=flat-square&logo=github&logoColor=white" alt="22 original repositories" /></a>

</div>

---

## About

I build software where **being correct matters more than being clever**. That usually means
numerical code, distributed backends, and tools that have to keep running when nobody is
watching them.

My main project is **[NCLY](https://github.com/zomop/ncly)** — a numerical computing library written
from scratch in Rust: strided N-dimensional tensors, forward- and reverse-mode automatic
differentiation, dense linear algebra, sparse solvers, and Python bindings. Ten crates,
zero-dependency core, and documentation that only claims what the code actually does.

Outside of numerics I run **[Zomai](https://github.com/zomop/Zomai)**, a Discord bot that has
been online 24/7 since launch, and **[BURIAL](https://github.com/zomop/Burial)**, an
emergency-event detection service that polls live seismic feeds and alerts over webhooks.

I care about the boring parts that make software trustworthy: test coverage you can point at,
CI that fails loudly, containers that don't run as root, and secrets that never touch Git.

---

## What I'm working on

| Focus | Project | Status |
| :--- | :--- | :--- |
| **Numerical computing** — tensors, autodiff, sparse solvers | [NCLY](https://github.com/zomop/ncly) · Rust | 🟢 Active |
| **Live products** — bots, APIs, dashboards | [Zomai](https://github.com/zomop/Zomai) · Node.js | 🟢 Online 24/7 |
| **High-precision computing** — π to 10M+ digits, verified | [PiProject](https://github.com/zomop/PiProject) · Python | 🟢 Active |
| **Real-time alerting** — seismic event detection | [BURIAL](https://github.com/zomop/Burial) · Python | 🟡 Stable |
| **Full-stack app** — auth & game API | [BLACKOUT](https://github.com/zomop/blackout-backend) · Express + Prisma | 🟡 In development |

---

## Featured work

### NCLY — numerical computing for Rust

> N-dimensional strided tensors, forward- and reverse-mode automatic differentiation,
> dense linear algebra and sparse solvers — in one dependency-light workspace, with Python bindings.

Built from scratch as a **10-crate Cargo workspace** (`core`, `tensor`, `autodiff`, `linalg`,
`sparse`, `simd`, `graph`, `compiler`, `python`, `ncly`). The design goal is deliberately narrow:
a small library whose routines are correct and whose behaviour is documented, rather than a wide
API surface that half-works.

`Rust 2021` · `zero-dependency core` · `MIT` · `Python bindings`

[![Repo](https://img.shields.io/badge/Repository-ncly-1f2937?style=flat-square&logo=github&logoColor=white)](https://github.com/zomop/ncly)
[![Docs](https://img.shields.io/badge/Docs-architecture.md-38bdf8?style=flat-square&logo=readthedocs&logoColor=white)](https://github.com/zomop/ncly/blob/main/docs/architecture.md)

---

### Zomai — a Discord bot that never sleeps

> A multifunctional Discord bot with economy and games, image profile cards, moderation,
> GitHub notifications, and an admin panel — all through plain chat commands, zero setup.

Runs **24/7 by design**: each GitHub Actions job hands off to the next with a watchdog as a
safety net, Discord interactions are served from a Vercel serverless endpoint, and state is
stored as **AES-256-GCM encrypted** JSON with assets on the jsDelivr CDN.

`Node ≥18` · `discord.js v14` · `Vercel` · `GitHub Actions` · `MIT`

[![Repo](https://img.shields.io/badge/Repository-Zomai-1f2937?style=flat-square&logo=github&logoColor=white)](https://github.com/zomop/Zomai)
[![Invite](https://img.shields.io/badge/Invite-Zomai-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com/oauth2/authorize?client_id=1573709992291475497&permissions=8&scope=bot%20applications.commands)

---

### PiProject — high-precision π, independently verified

> π computed to 10M+ digits with the Chudnovsky algorithm and binary splitting on GMPY2,
> then cross-checked with BBP spot checks instead of being trusted blindly.

The part I'm proudest of isn't the digits — it's the **77 passing tests and CI** that confirm
every one of them on each push.

`Python 3.9+` · `GMPY2` · `Chudnovsky` · `Binary splitting` · `BBP verification`

[![Repo](https://img.shields.io/badge/Repository-PiProject-1f2937?style=flat-square&logo=github&logoColor=white)](https://github.com/zomop/PiProject)
[![CI](https://img.shields.io/github/actions/workflow/status/zomop/PiProject/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/zomop/PiProject/actions/workflows/ci.yml)

---

### Also worth a look

- **[BURIAL](https://github.com/zomop/Burial)** — polls the USGS earthquake feed, deduplicates events atomically in SQLite, and records Discord webhook delivery outcomes. Runs as a non-root Docker container. `Python` `Docker` `SQLite`
- **[BLACKOUT](https://github.com/zomop/blackout-backend)** — Express + Prisma authentication and dungeon API with JWT auth, health endpoints, and an explicit CORS policy, plus a [TypeScript frontend](https://github.com/zomop/blackout-frontend). `TypeScript` `Express` `Prisma`
- **[LUMA](https://github.com/zomop/LUMA)** — Kotlin + TypeScript project. `Kotlin` `TypeScript`
- **[xyro-website](https://github.com/zomop/xyro-website)** — a small, fast static site. `HTML` `CSS` `JavaScript`

---

## Tech stack

**Languages**

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)

**Backend & data**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

**Infrastructure & tooling**

![Docker](https://img.shields.io/badge/Docker-0db7ed?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Also comfortable with** — SIMD and low-level performance work, numerical methods,
security and reverse engineering, After Effects for the visual side.

---

## GitHub at a glance

<div align="center">

<img height="165" src="https://github-readme-stats.shion.dev/api?username=zomop&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true&show_icons=true" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.shion.dev/api/top-langs/?username=zomop&theme=github_dark&hide_border=true&layout=compact&langs_count=8" alt="Top languages" />

<img src="https://streak-stats.demolab.com/?user=zomop&theme=github-dark-blue&hide_border=true" alt="Streak" />

</div>

---

## How I work

- **Correctness first.** A feature that works on the happy path and lies everywhere else is a
  bug waiting for a deadline. I'd rather ship less and be able to prove it.
- **Documentation is part of the product.** If the README overstates what the code does, the
  code is wrong — or the README is lying. Either way it gets fixed.
- **Make it observable.** Health endpoints, retries, and delivery logs are cheaper than
  3 a.m. debugging sessions.
- **Ship, then improve.** Zomai has been running in production since day one, not after the
  hundredth refactor.

---

## Let's build something

I'm open to collaborations, contract work, and interesting problems — especially in
numerical computing, backend systems, and developer tooling.

<div align="center">

<a href="mailto:alyandra5b@gmail.com"><img src="https://img.shields.io/badge/alyandra5b@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/zomop?tab=repositories"><img src="https://img.shields.io/badge/All_repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" /></a>

<br/><br/>

<sub>Jakarta, Indonesia · UTC+7 · Always happy to talk about Rust, numerics, and systems.</sub>

</div>
