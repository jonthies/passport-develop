# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

`develop/` is a **development workspace, not a monorepo**. Passport work
happens in three **independent git repositories** cloned side by side, each with
its own history, build, and release cycle. The root has its own small git repo
that tracks only shared agent/editor config; there is no root build and no
shared dependency manifest — run git/build/test commands from inside the
relevant subdirectory.

| Repo | Stack | Role in the **Passport** platform |
|---|---|---|
| `atomic/` | Go 1.25 | Backend daemon + REST/OAuth API — the source of truth for content, auth, billing, distribution. |
| `atomic-application/` | React 18 (CRA via `react-app-rewired`), yarn | Operator/admin web UI (a.k.a. `atomic-admin`). OAuth client of the daemon. |
| `atomic-member/` | React 18 (Vite), yarn | Member-facing web UI. OAuth client of the daemon. |

Both UIs talk to the `atomic` daemon over OAuth 2.0 / REST. When changing an API
contract in `atomic`, expect coordinated changes in the two React apps (both
consume the daemon's `swagger.json`).

### Other directories — only when named

Don't read, search, or change anything else here unless the developer names it.
Exclude these from workspace-wide searches:

`atomic-cli`, `passport-actions`, `ankler-actions`, `passport-wp` (symlink to
`../../a8cteam51/passport-wp`), `passport-media`, `passport-marfeel-wp`,
`atomic-lambda-queue`, `backoffice`, `template_agent`, `homebrew-tap`,
`load_testing`, `tools`, `docs`, `plans`, and `atomic-import-plan-password` (a
git worktree of `atomic`; don't move or delete it).

When one is named, read its own `AGENTS.md`, `CLAUDE.md`, or `README.md` first.
Two cautions: pushing `template_agent` to `main` deploys templates, and
`ankler-actions` content must not go into the public `passport-actions` repo.

`atomic/docs/` (below) is part of `atomic` and is always in scope.

## Subsystem context — read `atomic/docs/` first

**Before working on any subsystem, read the matching doc in `atomic/docs/`.**
These are the authoritative, hand-maintained descriptions of how each subsystem
behaves across all three repos — treat them as required context, not optional
background. Update the relevant doc when your change alters the behavior it
describes.

| Subsystem | Doc |
|---|---|
| **Workflows / secrets** (focus area) | `atomic/docs/WORKFLOW.md` |
| Coupons / credits | `atomic/docs/coupon-credits-system-context.md` |
| Entitlements | `atomic/docs/ENTITLEMENTS.md` |
| Audiences | `atomic/docs/AUDIENCE.md` |
| Distributions | `atomic/docs/DISTRO.md` |
| Feeds | `atomic/docs/FEED.md` |
| OAuth / auth | `atomic/docs/OAUTH.md` |
| Scheduler / jobs | `atomic/docs/SCHEDULER.md` |
| Events | `atomic/docs/EVENTS.md` |
| REST API conventions | `atomic/docs/API.md` |
| User import | `atomic/docs/USER_IMPORT.md` |
| Engagement analytics | `atomic/docs/ANALYTICS.md` |
| Runtime metrics | `atomic/docs/STATS.md` |

**Workflows (and their secrets) are the current focus of this project.**
`WORKFLOW.md` is the primary context for it. The subsystem spans the backend
engine (`atomic/pkg/atomic/workflow*.go`, `secret.go`), its REST surface
(`atomic/internal/api/workflow.go`, `secret.go`, specced under the `Workflow`
tag in `atomic/assets/api/swagger.yaml`), and the admin UI
(`atomic-application/src/pages/Workflows/`, with API access through
`AtomicAPI.js` + `useWorkflows`/`useSecrets`/`useSecretNames`/`useActionSchemas`
hooks — never raw `fetch`). Read the doc before touching workflow- or
secret-related code in any repo, and keep it current when the system changes.

Coupons / credits was the previous focus; `coupon-credits-system-context.md`
remains required reading before touching anything coupon- or credit-related in
**any** of the three repos (it lists validity rules, Stripe behavior, cache
keys, and high-risk edit areas), and must be kept current when that system
changes.

## Per-repo commands

Run these from inside each repo's directory.

### atomic (Go daemon)
```bash
go run ./cmd/atomic daemon          # start the daemon (dev)
go build ./cmd/atomic               # build the binary
go test ./...                       # all tests
go test ./pkg/atomic -run TestName  # a single test
atomic-cli db migrate --create --apply   # create db + run Atlas migrations
```
- Requires Go 1.25+. Infra (MySQL 8, Redis, queues, Chrome, Mailpit) comes up via
  `docker compose -f ./deployments/backend/docker-compose.yml up`.
- The daemon's own `atomic <subcommand>` CLI is **deprecated** (removed in 1.3);
  use the external `atomic-cli` for scripting.

> **Never start the React dev servers.** The developer always has a dev version
> of both `atomic-application` (CRA) and `atomic-member` (Vite) running already —
> assume one is up on its port. Do **not** run `yarn start` for either app. To
> validate frontend changes, run `yarn build` instead (and `yarn lint` as needed).

### atomic-application (admin, port 3000, served under `/admin`)
```bash
yarn start        # dev server on :3000 (needs NODE_OPTIONS=--openssl-legacy-provider, set by the script)
yarn build        # production build → build/
yarn lint         # eslint; yarn lint:fix to autofix
```

### atomic-member (member, port 3001, Vite)
```bash
yarn start        # runs swagger:treeshake (prestart) then vite on :3001
yarn build        # production build; yarn build:dev for dev mode
yarn lint         # eslint; yarn lint:fix to autofix
```

## atomic architecture (the part that needs multiple files to grok)

A single `atomic` binary is both the long-running daemon and (deprecated) admin
CLI. In production it runs as a cluster where each node enables a subset of
**roles** via `ATOMIC_NODE_TYPE` (unset = all roles, the dev default):

- `api` — REST/OAuth HTTP traffic
- `scheduler` — drains the `jobs` table into the work queue
- `work` — runs job handlers / distributions
- `event` — async event + webhook processors
- `message` — cross-node cache-invalidation bus (old alias: `queue`)

Layering:
- `pkg/atomic/` — **core domain model + controller**; the heart of the platform
  (entitlements, audiences, feeds, distributions, channels, instances). Reusable
  library code lives under `pkg/` (`oauth`, `queue`, `volume`, `cache`, `db`, `rest`, …).
- `internal/api/` — HTTP/REST handlers that expose `pkg/atomic` over the wire.
- `internal/app/` — Passport application wiring / node bootstrap.
- `cmd/atomic/` — daemon + CLI entrypoints.

Pluggable backends selected by URI scheme in env vars:
- **Queues** (`EVENT_QUEUE`, `WORK_QUEUE`, `DISTRO_QUEUE`): `amqp://` (RabbitMQ,
  preferred in prod), `sqs://`, `redis://`, `loopback://` (in-process, dev default).
- **Asset volume** (`ASSET_VOLUME`): local filesystem path or `s3://bucket/prefix`.
  Binary assets only — article/template/feed *content* lives in MySQL.
- **Cache** (`DB_CACHE`): Redis, plus a transparent in-memory tier invalidated by
  TTL or the `CLUSTER_MEMORY_QUEUE` bus.

Schema migrations live in `deployments/schema/` and are driven by
[Atlas](https://atlasgo.io/). Subsystem deep-dive docs live in `atomic/docs/` —
see the [Subsystem context](#subsystem-context--read-atomicdocs-first) table
above and read the relevant one before touching that subsystem.

## Local full-stack development

- OAuth flows require **HTTPS**, so the React dev servers are fronted by **ngrok**
  in development (see each app's `docs/ngrok.yml` / `docs/dot.env`). Each React app
  needs a `.env` pointing at the daemon's API host.
- The admin app proxies member requests between :3000 and :3001, so one ngrok
  domain serves both UIs.
- `.vscode/` provides a **"Debug: Full Stack"** launch config that starts both
  React apps as background tasks and attaches Delve (`dlv`) to the Go daemon
  (daemon on `:9001` in that config). See `.vscode/README.md`.
