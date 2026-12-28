# Software Engineering AI Template

A lightweight, structured set of Markdown files designed to guide AI coding agents (and human collaborators) from idea to working application.

## File Structure

| File | Purpose | Audience |
| :--- | :--- | :--- |
| [AGENTS.md](./AGENTS.md) | Rules, commands, conventions, and workflow for AI agents | AI Agents |
| [docs/SPEC.md](./docs/SPEC.md) | Product requirements, user stories, and scope | Humans & AI |
| [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) | Tech stack, directory layout, data models, and APIs | Humans & AI |
| [docs/TASKS.md](./docs/TASKS.md) | Phased implementation checklist and acceptance criteria | AI Agents |

## How to Use This Template

1. **Define what you're building** in `docs/SPEC.md`.
2. **Choose your stack & design** in `docs/ARCHITECTURE.md`.
3. **Set guardrails & commands** in `AGENTS.md`.
4. **Break work into milestones** in `docs/TASKS.md`.
5. **Point your AI agent** to `AGENTS.md` and ask it to implement the next pending task in `docs/TASKS.md`.
