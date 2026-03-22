# 🐳 Docker Multi-Containers

[![CI — Validate & Test All Compose Stacks](https://github.com/GoruangaDasSamrat/docker-multi-containers/actions/workflows/ci.yml/badge.svg)](https://github.com/GoruangaDasSamrat/docker-multi-containers/actions/workflows/ci.yml)
[![Release](https://github.com/GoruangaDasSamrat/docker-multi-containers/actions/workflows/release.yml/badge.svg)](https://github.com/GoruangaDasSamrat/docker-multi-containers/actions/workflows/release.yml)
[![Weekly Freshness](https://github.com/GoruangaDasSamrat/docker-multi-containers/actions/workflows/scheduled-freshness.yml/badge.svg)](https://github.com/GoruangaDasSamrat/docker-multi-containers/actions/workflows/scheduled-freshness.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

A curated collection of production-ready Docker Compose configurations for the most widely used databases — each available in two flavours: **standalone** (database only) and **with GUI** (database + management tool).

Whether you're spinning up a local dev environment, prototyping a new project, or learning how containers work, this repository gives you a clean, copy-paste-ready starting point for every major database.

---

## 📦 What's Inside

| Database   | GUI Tool       | GUI URL                   |
|------------|----------------|---------------------------|
| PostgreSQL  | pgAdmin 4      | http://localhost:5050     |
| MySQL       | phpMyAdmin     | http://localhost:8080     |
| MariaDB     | phpMyAdmin     | http://localhost:8080     |
| MongoDB     | Mongo Express  | http://localhost:8081     |
| Redis       | RedisInsight   | http://localhost:5540     |
| MS SQL Server | Azure Data Studio (manual) | — |

Each database lives in its own folder, split into two sub-directories:

```
<database>/
├── db-only/          # Database container only — minimal, clean
│   ├── docker-compose.yml
│   └── README.md
└── db-with-gui/      # Database + GUI management tool
    ├── docker-compose.yml
    └── README.md
```

---

## 🚀 Quick Start

1. Pick a database folder (e.g. `postgres/`)
2. Choose `db-only/` or `db-with-gui/`
3. Run:

```bash
docker compose up -d
```

That's it. Full connection details and GUI access instructions are in each subfolder's `README.md`.

---

## 🎯 Motivation

Setting up a database container for the first time often means wading through docs, hunting for the right environment variables, and figuring out volumes and networking. This repo eliminates that friction by providing a ready-to-run, well-documented baseline for every common database — with sensible defaults, named volumes for data persistence, health checks, and restart policies baked in.

**Use cases:**
- Local development environments
- Rapid prototyping and proof-of-concept work
- Learning Docker Compose patterns
- CI/CD pipeline test databases
- Teaching and workshops

---

## 🗂️ Repository Structure

```
docker-multi-containers/
├── README.md
├── LICENSE
├── .gitignore
├── mysql/
│   ├── db-only/
│   └── db-with-gui/
├── postgres/
│   ├── db-only/
│   └── db-with-gui/
├── redis/
│   ├── db-only/
│   └── db-with-gui/
├── mongodb/
│   ├── db-only/
│   └── db-with-gui/
├── mariadb/
│   ├── db-only/
│   └── db-with-gui/
└── mssql/
    ├── db-only/
    └── db-with-gui/
```

---

## ✅ Design Principles

- **Always `latest`** — All images use `image: <db>:latest` so setups stay current without manual version bumps.
- **Named volumes** — Data persists across container restarts.
- **Restart policies** — `restart: unless-stopped` ensures containers recover automatically.
- **Health checks** — Critical services include health checks for reliable startup ordering.
- **Minimal surface area** — `db-only/` files contain zero GUI services.
- **Consistent credentials** — All defaults use `admin` / `password` for local dev convenience (change before any real deployment).

---

## 🔒 Security Notice

All credentials in this repository are intentional **development defaults**. **Never use these in production.** Always rotate credentials, use Docker secrets or environment files (`.env`), and restrict port bindings before deploying to any shared or public environment.

---

## ⚙️ CI / CD

This repository uses four GitHub Actions workflows:

| Workflow | Trigger | Purpose |
|---|---|---|
| **CI** | Push to `main`/`develop`, PRs | Lints all compose files, smoke-tests all 12 stacks (start → healthy → verify → stop) |
| **Release** | Push of a `vX.Y.Z` tag | Runs full CI, then publishes a GitHub Release with a changelog and downloadable zip |
| **PR Checks** | Every pull request | Auto-labels PRs by database folder, enforces README parity with compose changes |
| **Weekly Freshness** | Every Monday 06:00 UTC | Pulls latest images, re-runs full test suite, opens a GitHub Issue on failure |

### Creating a release

```bash
git tag v1.0.0
git push origin v1.0.0
```

The Release workflow will run CI, generate a changelog from git history, and publish a GitHub Release with a source zip attached automatically.

---

## 👤 About Me

| | |
|---|---|
| **GitHub** | [GoruangaDasSamrat](https://github.com/GoruangaDasSamrat) |
| **Email** | gouranga.samrat@gmail.com |

Feel free to open issues or pull requests if you spot something that could be improved!

---

## 📄 License

[MIT](./LICENSE) — free to use, modify, and distribute.
