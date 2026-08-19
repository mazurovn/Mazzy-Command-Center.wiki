# Concepts

## Control plane, not a second runtime

The central idea: Mazzy is a **control plane**. It owns *decisions* and *evidence*;
it does not own *execution*. Child agents run through `pi-subagents`, the single
execution runtime. Mazzy never spawns, schedules, retries, or kills child work.

This split is deliberate. A control panel that also spawns processes becomes a
second scheduler and a much larger attack surface. By keeping execution in one
place and decisions in another, each stays small and auditable.

## Parent-attested writes

Only the interactive **parent** Pi session writes to the control plane. A child
agent may produce a result, but it never mutates durable state directly. The
parent *observes* a real child run, binds it to a task, and *attests* the outcome.
A comment, a dashboard click, or an acknowledgement is never proof — reviewer
evidence is.

## The lifecycle

Tasks move through a revisioned state machine:

```
DRAFT → BACKLOG → READY → CLAIMED → RUNNING → REVIEW → DONE
                    └───────────────┴──────→ BLOCKED / FAILED / CANCELLED
```

Every update is optimistic-concurrency checked (a revision must match), and `DONE`
requires current independent PASS evidence — not a comment, not a self-report.

## GO / PAUSE / STOP

The dashboard can raise explicit control requests. These are *requests*, not
actions: the parent claims a request, evaluates policy, drives `pi-subagents`, and
records only the **observed** outcome. A dispatched acknowledgement never means the
work finished.

## Redaction by construction

No absolute host path ever crosses the localhost HTTP boundary — only opaque ids,
enums, and relative references. The graph endpoint additionally runs a fail-closed
gate that rejects any document carrying a host-path shape.

## Why "Command Center"

The name reflects the scope: not just a task list, but the place from which work is
planned, delegated, observed, reviewed, and recorded — with the specification,
the code, and the backlog all visible in one connected picture.
