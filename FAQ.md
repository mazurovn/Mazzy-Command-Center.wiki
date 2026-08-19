# FAQ

**Is Mazzy a scheduler or an agent runtime?**
No. Mazzy is a control plane. Child execution is delegated entirely to
`pi-subagents`. Mazzy never spawns, schedules, retries, or kills child work.

**Can a child agent update tasks directly?**
No. Only the interactive parent Pi session writes to the control plane. The parent
observes a real child run and attests the result.

**Does `DONE` mean the work is verified?**
`DONE` requires current, independent PASS evidence — not a comment or a
self-report. A dashboard action or acknowledgement is never proof.

**Does the dashboard need internet access?**
No. It is a self-contained local page under a strict Content-Security Policy with
no external scripts, served on `localhost` and gated by a capability token.

**Where is my data stored?**
In a project-local SQLite control plane under the project's Mazzy work area.
Runtime and work artifacts are never part of the published package.

**Is it safe to run against an untrusted repository?**
Every `git` call is routed through a hardened wrapper that neutralizes
repository-supplied config/hooks and inherited environment and rejects
option-injection. Still, treat the pilot as a single-trusted-user tool.

**Can I use it for multiple users or remotely?**
Not in this release. It is an authenticated local pilot; multi-user, multi-tenant,
and remote deployment are out of scope.
