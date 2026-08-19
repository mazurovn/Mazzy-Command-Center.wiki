# Features

## Orchestration & engine

Mazzy owns orchestration through a three-authority split: a pure **scheduler** in
the kernel plans what runs next; a separate, network-less **executor** is the only
component that dispatches; and a replaceable **execution provider** runs the agent
(`pi-subagents` today, Mazzy's own engine as it lands). Building on this boundary
*(direction)*: a first-party **sub-agent engine**, a declarative **sub-agent
creator** (agents, capability ceilings, budgets, prompt contracts), and
**meta-agents** (agents whose output is proposals others act on).

## Parent-only tools (LLM surface)

| Tool | Purpose |
|---|---|
| `mazzy_task` | Create / list / get / update durable tasks. Revisioned; `DONE` needs PASS evidence. |
| `mazzy_route` | Read-only policy preflight for delegation (planning only; the executor dispatches). |
| `mazzy_assignment` | Parent-attested run binding, completion import, reviewer evidence. |
| `mazzy_discussion` | Read and answer a durable task discussion. |
| `mazzy_control` | Claim / complete / fail dashboard GO / PAUSE / STOP requests. |

## Slash commands

| Command | What it does |
|---|---|
| `/mazzy` | Concise status and the safe dashboard URL. |
| `/mazzy-url` | Reveal the authenticated access URL (token never logged). |
| `/mazzy-server` | Start / stop / status of the local web server. |
| `/mazzy-menu` | Open the interactive menu (`Ctrl+Alt+M`). |
| `/mazzy-init` | Plan or apply portable project scaffolding (dry-run default). |
| `/mazzy-doctor` | Portable PASS/WARN/FAIL diagnostics (no host paths). |
| `/mazzy-registry` | Inspect the project registration state. |
| `/mazzy-clean` | Preview TTL cleanup; `--apply` to remove eligible work files. |

## Web dashboard

- **Backlog** — a Kanban board with drag-to-transition, task creation, and a task
  discussion drawer with live updates over SSE.
- **SDD/ADR graph** — a filterable connectivity graph linking specification
  (ADR/INV/FR), code (files/symbols), and backlog (epics/features/tasks). Toggle
  domains, artifact kinds, and edge types; focus a node to see its neighborhood.
- **Project context chip** — redacted project id, session prefix, and bound port.
  Never a host path.

The dashboard is a single self-contained page under a strict Content-Security
Policy (no external scripts) and is gated by a per-session capability token.

## The graph view in detail

The graph is assembled server-side from a registry of pluggable **sources**:

- a **code↔spec** source (identifiers bound to their governing spec clauses),
- a **spec** source (clauses extracted from the project's docs),
- a **backlog** source (tasks linked to the clauses they cite),
- first-class **memory** and **vector** sources for tiered-memory (hot/warm/cold) and RAG, landing incrementally.

A missing source degrades to a greyed legend chip, never an error. Rendering is a
vendored, CSP-safe SVG renderer with **no external dependency**; all filtering is
client-side and derived from the payload, so new sources appear as new lanes and
toggles with zero client changes.
