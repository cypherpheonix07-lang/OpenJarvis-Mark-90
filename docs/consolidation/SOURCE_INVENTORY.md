# Unified Assistant Consolidation — Source Inventory

Status: audit and integration scaffolding only. No source application has been merged by this commit.

## Destination baseline

This branch is based on `cypherpheonix07-lang/OpenJarvis-Mark-90`, which is a fork of `open-jarvis/OpenJarvis`. The repository is a candidate foundation because it already contains a Python package, frontend, desktop application, Rust components, documentation, examples, and tests.

The separate `cypherpheonix07-lang/OpenUltron` repository is a fork of `codeWithNitish01/OpenUltron`. It is a second upstream-derived codebase, not evidence that the requested consolidation is complete.

## Source repositories

| Source | Initial evidence | Proposed treatment |
|---|---|---|
| `NOVA-AI-ASSISSTENT` | Next.js 16 / React 19 app, Node server, desktop, mobile, voice, local-LLM, planner, Docker and Kubernetes assets | Audit runtime and UI modules; port only compatible features behind adapters |
| `nova-learn-ai` | Vite / React 18 / TypeScript / shadcn frontend | Evaluate reusable UI and learning flows; do not replace the main frontend wholesale |
| `JERRY-AI-` | FastAPI entrypoint plus nested `stark-interface-main` and `temp-stark-interface`; repository is very large (~657,823 KB reported by GitHub) | Inspect nested trees and large files separately; exclude build output, caches, and generated artifacts |
| `OpenJarvis-Mark-90` | Fork of Stanford OpenJarvis; Python framework with frontend, desktop, Rust, tests and docs | Candidate runtime foundation; preserve upstream attribution and history |
| `Jarvis-Mark-52` | Python assistant with large `main.py` and `ui.py`, plus actions, core, dashboard, memory, plugins | Extract validated capabilities into modular packages; avoid importing monolithic entrypoints directly |
| `JARVIS-ULTRA-AI-VERSION` | Python voice assistant with older OpenAI SDK pin and Windows-oriented scripts | Port only tested voice and automation capabilities; modernize dependencies and isolate platform-specific code |
| `stark-ai-companion` | React 19 / TanStack Start / Vite 8 / Supabase UI, documented federated-agent concept | Candidate UI and agent-console source; verify actual implementation against README claims |
| `stark-interface` | Vite / React 18 / Supabase / Drizzle / MediaPipe / Three.js; README is placeholder | Inspect actual source and migrations; reuse selected interface modules only |

## Safety and licensing gates

- Do not copy any `.env` file or embedded credential. The source inventory shows committed `.env` files in `stark-ai-companion` and `stark-interface`; inspect privately, rotate any exposed credentials, and add safe example templates only.
- Do not copy dependency folders, caches, build output, generated files, local databases, or large media blindly.
- Preserve each source repository's license, notices, attribution, and third-party license obligations. A source license review is required before code is imported.
- Keep the original repositories intact. No deletion, archival, visibility changes, or force-pushes are part of this work.
- Treat README feature claims as unverified until source code and tests demonstrate them.

## Proposed unified boundaries

1. `apps/desktop` — desktop shell and local device integration.
2. `apps/web` — unified assistant console and dashboard.
3. `services/api` — authenticated API, streaming, and session endpoints.
4. `packages/runtime` — orchestration, provider routing, permissions, and tool execution.
5. `packages/memory` — conversation state, retrieval, and storage adapters.
6. `packages/voice` — speech input/output and wake-word adapters.
7. `packages/vision` — optional gesture and camera interaction.
8. `packages/connectors` — model, calendar, mail, search, and external-service adapters.
9. `packages/security` — secrets handling, policy checks, audit events, and approval gates.
10. `docs/architecture` and `tests/integration` — architecture records and cross-module verification.

## Current verified progress

- The eight named repositories are accessible to the linked GitHub account and have admin/push permissions.
- The two upstream-derived repositories, `OpenJarvis-Mark-90` and `OpenUltron`, are distinct forks with different parents.
- Root-level inventories and selected README/package metadata have been inspected.
- No source code has been imported, no runtime integration has been performed, and no build or test has been run.
- This document is a tracking baseline, not a completed merge.

## Next required work

1. Recursively inventory each repository and identify source modules, tests, generated content, and large assets.
2. Inspect actual source implementations and dependency graphs.
3. Resolve license and credential risks.
4. Define API contracts and choose one frontend/runtime per responsibility.
5. Port one bounded module at a time into isolated integration branches.
6. Run lint, type checks, unit tests, build tests, and integration tests before opening a merge PR.
