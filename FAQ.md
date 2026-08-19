# FAQ

**Is Mazzy an orchestrator?**
Yes. Mazzy is a full agent orchestrator and command center. It owns the plan,
decides what runs next, with which agent, budget, and capability ceiling, and
dispatches the work. It is designed around a three-authority split (scheduling in
the kernel, dispatch in a separate network-less executor, a replaceable execution
provider) so that owning a powerful engine never turns the web surface into a
remote-execution oracle.

**Does Mazzy create and run its own sub-agents?**
That is the product direction and it is landing incrementally. Mazzy owns the
execution-provider interface and its own network-less executor today; `pi-subagents`
is the first provider behind it. The first-party sub-agent engine, a declarative
sub-agent creator, and meta-agents build on that same boundary. The dashboard and
kernel never launch work directly — only the executor does, and only against a
single-use, integrity-checked authorization.

**What are meta-agents?**
Agents whose output is *proposals* that other agents act on, all under the same
attested, capability-ceilinged dispatch path — no new authority class.

**Does it have memory / RAG / vectors?**
Tiered memory (hot / warm / cold), hybrid retrieval (RAG), vector search, and a plan
DAG are part of the direction and plug into the same knowledge graph and retrieval
path as they land. They are always *context* for planning and agents — never an
authorization input. The SDD/ADR knowledge graph view ships today.

**Can a child agent update the plan directly?**
No. Only the interactive parent writes to the kernel. Mazzy dispatches a run, binds
the *observed* run to its task, and attests results. A child produces output; it
never writes durable state directly.

**Does `DONE` mean the work is verified?**
`DONE` requires current, independent PASS evidence — not a comment or a self-report.
A dashboard action or acknowledgement is never proof.

**Does the dashboard need internet access?**
No. It is a self-contained local page under a strict Content-Security Policy with no
external scripts, served on `localhost` and gated by a capability token.

**Where is my data stored?**
In a project-local SQLite kernel under the project's Mazzy work area. Runtime and
work artifacts are never part of the published package.

**Is it safe to run against an untrusted repository?**
Every `git` call is routed through a hardened wrapper that neutralizes
repository-supplied config/hooks and inherited environment and rejects
option-injection. Still, treat the pilot as a single-trusted-user tool.

**Can I use it for multiple users or remotely?**
Not in this release. It is an authenticated local pilot; multi-user, multi-tenant,
and remote deployment are out of scope for now.
