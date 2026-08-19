# Concepts

## A command center that owns orchestration

Mazzy is a **full agent orchestrator and command center**. It decides *what runs
next, with which agent, under which budget and capability ceiling*, and it holds the
durable plan, evidence, memory, and knowledge graph. Execution is performed by an
engine Mazzy controls — today through a replaceable provider, growing into a
first-party engine.

## The three-authority model

Owning a powerful engine must never turn the web surface into a remote-execution
oracle. Mazzy separates three authorities:

1. **Scheduling — the kernel.** A pure planner computes what should run next from
   durable, typed records. It holds no process handles and starts nothing.
2. **Dispatch — Mazzy's own executor.** A separate, network-less, parent-lifetime
   process is the only component that actually launches work, and only against a
   single-use, integrity-checked authorization.
3. **Execution provider — replaceable.** Behind the executor runs the agent —
   `pi-subagents` today, Mazzy's own engine as it lands. Swapping the provider
   changes nothing above it.

This is what lets Mazzy be a full orchestrator *and* keep a hard structural distance
between the network surface and process creation.

## Attested dispatch

Mazzy plans and dispatches work, then binds the *observed* run to its task. A
comment, a dashboard click, or an acknowledgement is never proof — reviewer evidence
is. `DONE` requires current, independent PASS evidence, not a self-report.

## The lifecycle

Tasks move through a revisioned state machine:

```
DRAFT → BACKLOG → READY → CLAIMED → RUNNING → REVIEW → DONE
                    └───────────────┴──────→ BLOCKED / FAILED / CANCELLED
```

Every update is optimistic-concurrency checked (a revision must match).

## Sub-agents, meta-agents, and memory *(direction)*

- **Own sub-agent engine & creator** — declaratively define agents, capability
  ceilings, budgets, and prompt contracts, and spawn them through Mazzy's executor.
- **Meta-agents** — agents whose output is *proposals* other agents act on, under
  the same attested, capability-ceilinged dispatch path.
- **Tiered memory + RAG + vectors + plan DAG** — hot / warm / cold memory and hybrid
  retrieval, as *context* for planning and agents — never as an authorization input.

## Redaction by construction

No absolute host path ever crosses the localhost HTTP boundary — only opaque ids,
enums, and relative references. The graph endpoint additionally runs a fail-closed
gate that rejects any document carrying a host-path shape.

## Why "Command Center"

Not just a task list, but the place from which work is planned, delegated, executed,
reviewed, and remembered — with the specification, the code, and the backlog all
visible in one connected picture.
