# Mazzy Command Center — Wiki

_By **Mazurov N.N.** — https://github.com/mazurovn · Proprietary, source-available._

A parent-attested, localhost task **command center** for the
[Pi coding agent](https://www.npmjs.com/package/@earendil-works/pi-coding-agent).

Mazzy turns a Pi session into a durable, auditable command center for agent-driven
work: a task tracker, an orchestration decision surface, a review/evidence ledger,
and an authenticated local web dashboard — all over one embedded SQLite control plane.

> **Status:** authenticated **local pilot** — one machine, one trusted user. Not a
> multi-user, multi-tenant, or remote product.

## Pages

- **[Concepts](Concepts)** — the mental model: control plane vs execution runtime.
- **[Architecture](Architecture)** — components, request→run→review, invariants.
- **[Features](Features)** — tools, commands, dashboard, graph view.
- **[Installation](Installation)** — requirements and setup.
- **[Security & Limits](Security-and-Limits)** — what the pilot does and does not claim.
- **[FAQ](FAQ)**

## In one sentence

Mazzy **records and governs** work (tasks, evidence, orchestration decisions) while
`pi-subagents` **executes** it — the parent Pi session is the only writer, and it
attests observed results rather than trusting a child's word.

## License

Proprietary, source-available. Copyright (c) 2026 Mazurov N.N. All rights reserved.
You may view, run, and evaluate the Software, but you may **not** modify, adapt,
redistribute, or create derivative works without the Author’s prior written
permission. See the `LICENSE` file in the repository.
