# AGENTS.md

Instructions and guardrails for AI coding agents working in this repository.

## Project Overview

<!-- Briefly describe what the application does in 1–3 sentences. -->
- **Name:** `<App Name>`
- **Goal:** `<One-line summary of the problem this app solves>`
- **Specs:** See [docs/SPEC.md](./docs/SPEC.md)
- **Architecture:** See [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)
- **Roadmap:** See [docs/TASKS.md](./docs/TASKS.md)

## Tech Stack & Commands

<!-- Fill in exact commands so the AI can build, test, and lint autonomously. -->
- **Language / Runtime:** `<e.g., TypeScript / Node.js 22>`
- **Framework:** `<e.g., Next.js / FastAPI / Flutter>`
- **Install:** `<e.g., npm install>`
- **Dev Server:** `<e.g., npm run dev>`
- **Test:** `<e.g., npm test>`
- **Lint / Format:** `<e.g., npm run lint>`
- **Build:** `<e.g., npm run build>`

## Agent Workflow

1. **Read context first:** Check `docs/SPEC.md`, `docs/ARCHITECTURE.md`, and `docs/TASKS.md` before writing code.
2. **Read coding conventions next:** Check `docs/CODING_CONVENTIONS.md` before writing any code, and refer back to this when adding or implementing another feature.
3. **Work incrementally**: Make one small change at a time, and verify that specific code, before making more changes.
4. **Verify every change:** Run tests, linter, and build commands after edits.
5. **Update docs:** Keep `docs/ARCHITECTURE.md` in sync with what was built.

## Boundaries (Do / Do Not)

- **Do** ask for clarification when requirements in `docs/SPEC.md` are ambiguous.
- **Do** write or update tests for new behavior and bug fixes.
- **Do not** commit secrets, API keys, or `.env` files.
- **Do not** make breaking schema or API changes without updating `docs/ARCHITECTURE.md`.
