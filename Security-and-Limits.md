# Security & Limits

Mazzy Command Center is an **authenticated local pilot**. This page states plainly
what it does and does not claim, so nothing here is mistaken for a production
guarantee.

## What the pilot provides

- One machine, one trusted user; process-level parent/child boundaries.
- A local dashboard gated by a per-session capability token; the API rejects any
  request without it and never embeds the token in served HTML.
- Parent-only control-plane writes; inherited child processes are refused.
- Optimistic-concurrency task revisions and bound-run requirements.
- Reviewer-evidence gating for completion.
- Hardened `git` invocation: repository-supplied config/hooks and inherited
  environment cannot influence execution.
- A fail-closed gate that keeps host paths out of the API, including the graph
  endpoint.

## What it does NOT claim

- **Not** multi-user authorization or tenant isolation.
- **Not** remote identity attestation.
- **Not** a distributed sole-writer lease (the one-writer rule is operational).
- **Not** encrypted, exportable, or cross-host durable storage.
- **Not** a production migration/recovery system.

A dashboard action, a dispatched control request, or a parent acknowledgement is
**not** proof of execution or verification. Reviewer/verifier evidence is the
authoritative PASS/FAIL channel.

## Reporting a concern

Please report a suspected security issue through a private channel rather than a
public issue tracker.
