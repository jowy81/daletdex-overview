# DaletDEX

**Digital asset exchange** delivered as a **polyrepo**: separate services for API and matching, multiple web/admin clients, **Solana-specific workers**, **chain RPC nodes** and wallet utilities, optional **market-making (Hummingbot fork)**, reverse-proxy images, and an **orchestration** repository for Docker Swarm stacks. Private documentation prioritizes the orchestration repo for deployment truth.

Built and maintained as part of real-world infrastructure and production environments.

> Public overview repository. Source code and production infrastructure are private.

## What it does

- Provides **trading and account flows** through a **Django** backend with **Celery** workers, WebSockets for live notifications, and Redis/RabbitMQ-style async plumbing (as reflected in the private dependency graph and docs).
- Serves **operator and trader UIs** from dedicated frontend, Nuxt, and admin repositories.
- Isolates **Solana** blockchain processing in a **dedicated worker repository** with its own Celery topology.
- Operates **full nodes or daemons** for several chains (Bitcoin-family, Monero node and wallet components, etc.) as individual image repositories coordinated by the stack definitions.
- Optionally integrates **Hummingbot**-derived connectors for liquidity and market-making experiments.
- Centralizes **Swarm-oriented stack files** and environment wiring in the orchestration repo; companion docs describe failure modes, debug order, and operational risks.

## Why it exists

Running an exchange requires **clear separation** between trading logic, chain listeners, web surfaces, and infra. The polyrepo layout matches that reality: independent release cycles per component, with orchestration glue kept explicit rather than hidden in a single monolith. Additional chains and services are integrated **progressively** as requirements mature—without implying the platform is idle or awaiting a first deployment.

## Key Features

- REST and WebSocket surfaces on the Django backend (OpenAPI completeness is called out as a documentation gap in private notes—features are not overstated here).
- Celery task queues spanning backend and Solana workers (exact queue matrix is environment-specific).
- Multi-repository **Docker Swarm** deployment model with phased bootstrap dependencies (e.g. crypto nodes before certain backend behaviors—described in private deployment documentation).
- Dedicated repos for **Caddy** or reverse-proxy images vs stack-level Caddyfile usage (operators must follow private guidelines to avoid the wrong image).
- **DaletDEX documentation hub** describing system mental model, failure modes, playbooks, and repository index (private).

## Architecture Overview

- **API / Backend** — Django, Celery workers, WebSockets, relational database (Postgres in private stacks), cache/message brokers as configured per environment.
- **Web / Admin** — Separate React and Nuxt (and admin) clients; static builds wired through the edge layer in private compose/Swarm files.
- **Solana layer** — Dedicated Celery worker service repository for Solana-related tasks.
- **Blockchain / nodes** — Per-chain repositories for RPC daemons and Monero wallet tooling.
- **Automation / trading** — Optional Hummingbot fork with custom exchange connector package.
- **Edge / TLS** — Caddy or equivalent reverse proxy patterns documented in the orchestration repo.
- **Orchestration** — Private Swarm-oriented stack definitions for services, worker replicas, and dependencies between images (repository names and filenames are not listed here).

## Architecture Diagram

Logical layers from clients to chain connectivity (conceptual; not a Swarm or host map).

![Architecture Diagram](./assets/architecture.svg)

## Tech Stack

Verified at a high level from private repositories:

- **Backend:** Python, Django 3.2.x line, Celery, Django Channels / Autobahn stack for WebSockets, Redis client libraries, extensive crypto-related dependencies.
- **Frontends:** JavaScript/TypeScript ecosystems per repo (Nuxt, React/Vite-style clients—see individual private `package.json` files).
- **Solana workers:** Python Celery service (isolated repo).
- **Nodes:** Chain-specific daemon images (Bitcoin, Litecoin, Dogecoin, Bitcoin Cash, Monero, etc.).
- **Optional trading:** Python Hummingbot fork tree.
- **Platform:** Docker Swarm stack files; Docker images per service.

## Current Status

**Production usage. Mainnet deployed.**

The exchange **runs in production** with **mainnet** connectivity where applicable. Work continues on **additional blockchain integrations** and operational hardening in private repositories; that is normal evolution for a live system, not a signal that the product is non-operational or stuck in a pre-launch-only state.

## Screenshots / Demo

<!--
Add screenshots or GIFs here:
![Demo](./assets/demo.gif)
-->

## Notes

This repository is a public overview only. Mnemonics, keeper keys, `SECRET_KEY` / `CRYPTO_KEY` rotation policies, internal registry names, Swarm hostnames, and step-by-step production commands are **not** exposed. Treat operational detail as confidential.

## Contact

LinkedIn:  
https://www.linkedin.com/in/joel-domenech/
