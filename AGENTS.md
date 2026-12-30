# AGENTS.md — AI Coding Agent Guidelines (`@qozara/cloud-sync-monorepo`)

This document defines operational guidelines, architectural boundaries, and verification commands for AI coding agents working on **`cloud-sync`**.

---

## Critical Repository Invariants (Do Not Break)

1. **Strict Dependency Direction (`core` <- `google`)**:
   - `packages/core` (`@qozara/cloud-sync`) MUST remain cloud-agnostic with **zero runtime dependencies**—never import Google APIs, DOM APIs, or UI frameworks.
   - `packages/google` (`@qozara/cloud-sync-google`) implements `BlobStorageDriver`, `TabularStorageDriver`, and `ITabularContainerDriver` against `@qozara/cloud-sync`.

2. **Security-First & Zero-Vulnerability Policy**:
   - Run `npm audit --audit-level=high` before committing or pushing. If optional maintainer SDLC tooling (`gitleaks`, `semgrep`, or `verify-gates.sh`) is installed, run it as well.
   - Never stage `.env` files, OAuth tokens, or `.sqlite`/`.ndjson`/`.db` fixtures.

3. **Test-Driven Development (`Red -> Green -> Refactor`)**:
   - Write failing Vitest specs in `packages/*/tests/` before modifying sync drivers, serializers, or `SchemaEngine`; never weaken assertions.

4. **GitFlow Branching & Zero Path Leakage**:
   - Never commit or push directly to `main`; work on `feature/<name>`, `fix/<name>`, `refactor/<name>`, or `chore/<name>`.
   - Never leak absolute workstation paths (OS user home directories or `file:///`) into tracked files.

---

## Verification Command Registry

```bash
# Standard baseline verification (required for all contributors)
npm run check
npm run lint
npm test
npm run build
npm audit --audit-level=high

# Optional maintainer SDLC quality gates (if qozara/agent-harness is installed)
# ~/.config/agent-harness/core/scripts/verify-gates.sh "$(pwd)"
```

---

## Key File Map

| System Component | File Path |
| :--- | :--- |
| Cloud-Agnostic Core (`@qozara/cloud-sync`) | `packages/core/` |
| Google Drive & Sheets Driver (`@qozara/cloud-sync-google`) | `packages/google/` |
| Package Manifest & Scripts | `package.json` |

---

## Infrastructure (`qozara/infra`)

- This repository is a pure npm library package with **no** `qozara/infra` stack, Cloudflare DNS, Vercel project, or R2 resources.
- If a hosted docs site, demo app, or custom domain is ever added, onboard it declaratively via a new isolated stack under `qozara/infra/stacks/<name>/` (reusing `modules/qozara-app`).
