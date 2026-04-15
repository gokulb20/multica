# Multica in Crewm8 Desktop (Autopilot mode)

Multica powers the **Autopilot** surface inside
[Crewm8 Desktop](https://github.com/gokulb20/crewm8-desktop). This document
describes the contract between the two, so server-side changes in Multica
don't silently break Crewm8's Autopilot UI.

## Where the client lives

The Crewm8 Desktop client for Multica lives entirely in the Crewm8 repo:

```
crewm8-desktop/apps/x/apps/renderer/src/multicot/
├── types.ts           Type shapes the client expects back
├── api.ts             Fetch + WebSocket wrapper (no TanStack Query)
├── autopilot-view.tsx Top-level shell
├── issues-panel.tsx   Issue board
├── agents-panel.tsx   Agent roster
├── skills-panel.tsx   Skill list
└── runtimes-panel.tsx Runtime list
```

Nothing is copied or vendored from the Multica monorepo. The client talks
over HTTP + WebSocket to the server in `multica-ai/multica` (or a self-hosted
deployment).

## Contract surface (HTTP)

Crewm8's Autopilot calls the following endpoints on the Multica server:

| Method | Path                          | Purpose                          |
| ------ | ----------------------------- | -------------------------------- |
| GET    | `/api/v1/runtimes`            | List connected runtimes          |
| GET    | `/api/v1/agents`              | List managed agents              |
| GET    | `/api/v1/issues`              | List issues (filter via `?status=`, `?assignee=`) |
| GET    | `/api/v1/issues/{id}`         | Issue detail                     |
| GET    | `/api/v1/skills`              | List reusable skills             |
| POST   | `/api/v1/issues`              | Create an issue (+ optional assignee) |
| POST   | `/api/v1/agents`              | Register a new managed agent     |
| PATCH  | `/api/v1/issues/{id}`         | Update status / assignee         |

All requests include:

- `Authorization: Bearer <api-key>` — minted by `multica login`
- `X-Workspace-ID: <workspace-id>` — scopes queries to a workspace

## Contract surface (WebSocket)

Crewm8 subscribes to `GET /api/v1/ws?workspace=<id>&token=<api-key>` and
reacts to JSON-framed events of the shape:

```ts
type MulticotWsEvent =
  | { type: 'issue.updated';  issueId: string; status: IssueStatus }
  | { type: 'issue.comment';  issueId: string; agentId: string | null; text: string }
  | { type: 'agent.heartbeat'; agentId: string; activeIssueId: string | null }
  | { type: 'run.log';        issueId: string; line: string }
  | { type: 'runtime.status'; runtimeId: string; status: 'online' | 'offline' | 'degraded' }
```

Unknown event types are ignored; the client is forgiving about schema drift.

## What Crewm8 needs from the Multica server

1. **CORS:** the renderer calls the server directly (no main-process proxy
   in the initial integration), so the server must allow cross-origin from
   `app.crewm8://` / `file://` scheme used by Electron. In practice this
   means allow-listing `Origin: null` and explicit `localhost:*` during dev.
2. **Bearer-auth over HTTP + token-in-query over WS.** Electron renderers
   can't attach headers to WebSocket handshakes, so the API key is passed as
   a `token=` query param. Rotate frequently.
3. **Stable workspace id format.** Crewm8 stores the `workspaceId` verbatim
   in `localStorage`; if server-side id formats change, the client needs a
   heads-up (or an explicit "migrate" step).

## What Multica needs from Crewm8

Nothing operational — Multica is the source of truth and Crewm8 is a client.
Changes on the Crewm8 side are opt-in for Multica users; you can keep using
the Multica web app (`apps/web/`) or desktop app (`apps/desktop/`) instead.

## Testing the integration locally

```bash
# Terminal 1 — Multica server + daemon
cd path/to/multica
make dev

# Terminal 2 — Crewm8 Desktop
cd path/to/crewm8-desktop/apps/x
pnpm install
npm run deps
npm run dev

# Then in Crewm8's Autopilot onboarding:
#   Server URL:    http://localhost:8080
#   Workspace ID:  <your ws id>
#   API key:       <from `multica login --print-token`>
```

## Related

- Crewm8 integration doc: `crewm8-desktop/MULTICOT_INTEGRATION.md`
- Crewm8 Autopilot README: `crewm8-desktop/apps/x/apps/renderer/src/multicot/README.md`
