# Mazzy Command Center — Wiki

_By **Mazurov N.N.** — https://github.com/mazurovn · PolyForm Noncommercial 1.0.0 (noncommercial use only; commercial license required)._

A **full agent orchestrator and command center** for the
[Pi coding agent](https://www.npmjs.com/package/@earendil-works/pi-coding-agent).

Mazzy turns a Pi session into a durable, auditable center from which agent work is
planned, delegated, executed, reviewed, and remembered: a task tracker +
orchestrator + its own sub-agent engine + a sub-agent creator + meta-agents + tiered
memory + a spec↔code↔backlog knowledge graph, all over one embedded SQLite kernel.

> **Status:** authenticated **local pilot**, building toward the full command center.
> The kernel, dashboard, graph view, and attested orchestration ship today; the own
> sub-agent engine, sub-agent creator, meta-agents, and tiered memory / DAG / RAG /
> vectors land incrementally. One machine, one trusted user for now.

## Pages

- **[Concepts](Concepts)** — the mental model: orchestration authority and the three-authority split.
- **[Architecture](Architecture)** — components, plan→dispatch→review, invariants.
- **[Features](Features)** — tools, commands, dashboard, graph view.
- **[Installation](Installation)** — requirements and setup.
- **[Security & Limits](Security-and-Limits)** — what the pilot does and does not claim.
- **[FAQ](FAQ)**

## In one sentence

Mazzy **owns orchestration** — the plan, agent selection, budgets, and dispatch —
and runs work through an engine it controls behind a network-less executor, binding
the *observed* run to its task and gating completion on independent evidence rather
than trusting a child's word.

## License

Source-available under the **PolyForm Noncommercial License 1.0.0**. Copyright (c)
2025 Mazurov N.N.

- Free to use, study, modify, and share for any **noncommercial** purpose —
  personal use, research and science, and education.
- **No commercial use**; companies and commercial products/services need a separate
  commercial license. A **Mazzy Command Center Enterprise** edition and commercial
  licenses are planned / available on request.
- Keep all author/copyright/license notices; do not rename the software, remove
  attribution, or present modified versions under the same name without written
  permission.

Commercial licensing and anything beyond these terms: https://github.com/mazurovn
