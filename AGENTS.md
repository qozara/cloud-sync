# AGENTS.md — AI Coding Agent Guidelines (`@qozara/cloud-sync-monorepo`)

This document defines operational guidelines, architectural boundaries, and verification commands for AI coding agents working on **`cloud-sync`**.

---

## Critical Repository Invariants (Do Not Break)

1. **Strict Dependency Direction (`core` <- `google`)**:
   - `packages/core` (`@qozara/cloud-sync`) MUST remain cloud-agnostic with **zero runtime dependencies**—never import Google APIs, DOM APIs, or UI frameworks.
   - `packages/google` (`@qozara/cloud-sync-google`) implements `BlobStorageDriver`, `TabularStorageDriver`, and `ITabularContainerDriver` against `@qozara/cloud-sync`.

2. **Security-First & Zero-Vulnerability Policy**:
   - Run `npm audit --audit-level=high`, `gitleaks`, and `semgrep` (via `verify-gates.sh`) before committing or pushing.
   - Never stage `.env` files, OAuth tokens, or `.sqlite`/`.ndjson`/`.db` fixtures.

3. **Test-Driven Development (`Red -> Green -> Refactor`)**:
   - Write failing Vitest specs in `packages/*/tests/` before modifying sync drivers, serializers, or `SchemaEngine`; never weaken assertions.

4. **GitFlow Branching & Zero Path Leakage**:
   - Never commit or push directly to `main`; work on `feature/<name>`, `fix/<name>`, `refactor/<name>`, or `chore/<name>`.
   - Never leak absolute workstation paths (OS user home directories or `file:///`) into tracked files.

---

## Verification Command Registry

```bash
# Deterministic SDLC quality gates
~/.config/agent-harness/core/scripts/verify-gates.sh "$(pwd)"

# Typecheck, lint, tests, and build
npm run check
npm run lint
npm test
npm run build
```

---

## Key File Map

| System Component | File Path |
| :--- | :--- |
| Cloud-Agnostic Core (`@qozara/cloud-sync`) | `packages/core/` |
| Google Drive & Sheets Driver (`@qozara/cloud-sync-google`) | `packages/google/` |
| Package Manifest & Scripts | `package.json` |
