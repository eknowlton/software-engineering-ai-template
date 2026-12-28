# Architecture & Technical Design

## 1. System Overview

<!-- High-level diagram or description of how components interact. -->
```text
[Client / UI] ---> [API / Backend] ---> [Database / Storage]
```

## 2. Directory Structure

```text
.
├── AGENTS.md
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── SPEC.md
│   └── TASKS.md
└── src/                # Application source code
```

## 3. Data Models

<!-- Define core entities, fields, and relationships. -->
### `<EntityName>`
- `id`: string (UUID)
- `createdAt`: timestamp
- `<field>`: `<type>` — `<description>`

## 4. API / Interface Contracts

<!-- List key endpoints, RPCs, or CLI commands. -->
| Method / Name | Input | Output | Notes |
| :--- | :--- | :--- | :--- |
| `GET /health` | — | `{ "status": "ok" }` | Health check |

## 5. Key Technical Decisions

| Decision | Choice | Rationale |
| :--- | :--- | :--- |
| `<e.g., Database>` | `<e.g., PostgreSQL>` | `<Why this choice fits the requirements>` |
