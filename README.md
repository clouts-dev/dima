# DIMA ecosystem

This repository contains the DIMA ONE portal and the CONCORD AI application. The DIMA ecosystem is intentionally limited to four services:

1. **DIMA Academy** — https://dima.name.ng/ (separate repository: `clouts-dev/dima-academy`)
2. **CONCORD AI** — https://concord.dima.name.ng/ (application source: `concord/`)
3. **DIMA Scholar** — https://scholar.dima.name.ng/ (formerly ATLAS; source import and production deployment are pending)
4. **DIMA ONE** — https://one.dima.name.ng/ (portal source: `dima-one/`)

## Architecture

- DIMA ONE is the central identity provider for participating DIMA applications.
- CONCORD AI uses the DIMA ONE OAuth authorization-code flow with PKCE. The DIMA ONE server stores the remember-me preference with each authorization code and returns a server-issued expiry; clients must not infer persistence from another origin's localStorage.
- DIMA Scholar is registered as a DIMA ONE OAuth client; its app deployment and hostname connection must be completed before it can be considered production-ready.
- DIMA Academy currently has its own academy registration and approval workflow. It must not be described as sharing DIMA ONE accounts until that integration is implemented and tested.
- Each service has its own frontend and backend responsibilities. A working homepage or DNS record does not prove that every feature or integration is operational.

## Deployment notes

- DIMA ONE Cloudflare Pages project: `dima-one`, root directory `/dima-one`.
- CONCORD AI Cloudflare Pages project: `concord-ai`, root directory `/concord`.
- CONCORD AI API runs as a separate Cloudflare Worker and uses its existing D1 database and DIMA ONE Auth service binding.
- The DIMA ONE Auth Worker uses its existing D1 database. Preserve its database and secret bindings during deployments.
- DIMA Academy is deployed separately from `clouts-dev/dima-academy`.

## Development rules

Inspect deployed configuration and source before changes. Preserve existing users, sessions, database records, secrets, domains and working features. Do not recreate authentication or databases, weaken OAuth/PKCE checks, or mark features complete without end-to-end tests. Keep retired DIMA products out of navigation, metadata and service listings.
