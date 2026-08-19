# Installation

Mazzy Command Center is a **project-local Pi package**, installed into a project's
Pi configuration.

## Requirements

| Component | Version |
|---|---|
| Node.js | `>= 22.19.0` |
| `@earendil-works/pi-coding-agent` | `0.84.2` (exact peer) |
| `@earendil-works/pi-ai` | `0.84.2` (exact peer) |
| `@earendil-works/pi-tui` | `0.84.2` (exact peer) |

The source is TypeScript and runs under Node's native type stripping — there is
**no build step**.

## Install from a local checkout

```bash
git clone https://github.com/mazurovn/Mazzy-Command-Center.git
cd Mazzy-Command-Center
npm install

# From your Pi project, install this checkout as a project-local package:
pi install npm:@mazurovn/mazzy-command-center
# then restart Pi so it discovers the extension.
```

## Verify

```bash
npm run typecheck   # tsc, no emit
npm test            # node --test (run inside a git-initialized working tree)
```

## First run

In a Pi session:

1. `/mazzy` — see status and the dashboard URL.
2. `/mazzy-url` — reveal the authenticated access URL (the token is never logged).
3. Open the URL in a local browser. The **Backlog** and **SDD/ADR** tabs are live.

Start or stop the web server explicitly with `/mazzy-server start|stop|status`.

## Notes

- The default dashboard port is bound locally; if it is already in use, a free port
  is chosen automatically.
- Durable state lives in a project-local SQLite control plane under the project's
  Mazzy work area. Runtime and work artifacts are never part of the published
  package.
