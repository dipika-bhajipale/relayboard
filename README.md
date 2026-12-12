# Relayboard

Relayboard is a collaborative delivery workspace for small project teams. Its board, sprint planner, analytics, and audit feed use the same persisted records. The included Northline Studio workspace contains fictional sample data.

## Run the demo on Windows

Install Node.js 22.12+ and Docker Desktop with Linux containers. Open PowerShell in the extracted project folder and wait until Docker Desktop reports its engine is running.

```powershell
node setup-env.mjs --demo
docker compose up -d --build --wait
```

Load the generated demo password into the seed process:

```powershell
$relayDemo = (Get-Content .env | Where-Object { $_ -match '^DEMO_PASSWORD=' }) -replace '^DEMO_PASSWORD=', ''
$env:DEMO_PASSWORD = $relayDemo
docker compose exec -e ALLOW_DEMO_SEED=true -e DEMO_PASSWORD app node server/seed.js
Remove-Item Env:DEMO_PASSWORD
```

Open **http://localhost:8080** and use the generated `DEMO_PASSWORD` from your local `.env`.
If port 8080 is occupied, change `APP_PORT` in `.env` and open the matching URL.

| Demo identity | Workspace role |
| --- | --- |
| admin@relayboard.test | Admin |
| manager@relayboard.test | Manager |
| contributor@relayboard.test | Contributor |

Open another browser profile or private window and sign in as a second user to see both people online. Move a pointer over the board, open a task to broadcast its editing state, and change a field to see the other board update. The tests use a disposable seeded stack and create audit records.

`docker compose logs -f app worker` shows request and worker logs. `docker compose down` stops the stack and keeps its named volumes. The setup script refuses to overwrite an existing environment file.

## Local development without containerizing Node

The development override publishes PostgreSQL and Redis only on loopback. Use the demo environment above, or generate it first if the project is freshly extracted.

```powershell
docker compose -f compose.yml -f compose.dev.yml up -d --wait postgres redis
npm.cmd ci
npm.cmd run db:migrate
npm.cmd run db:seed
npm.cmd run dev
```

Open **http://127.0.0.1:5173**. Vite proxies API and Socket.io to port 3000. Run this workflow separately from the containerized app if either local port has been reassigned. On an existing PostgreSQL and Redis install, set `DATABASE_URL` and `REDIS_URL` to the databases you want to use.

## Deploy a clean instance

1. Copy the source to a host with Docker and Compose. Generate deployment secrets with `node setup-env.mjs`, without the `--demo` flag. Alternatively populate `.env` from `.env.example`. Use a URL-safe PostgreSQL password for the bundled Compose configuration.
2. Build and start with `docker compose up -d --build --wait`. PostgreSQL and Redis are on Compose's private network. The application binds to `127.0.0.1:8080` on the host. The migration container exits successfully after applying the committed Drizzle migrations.
3. Provision the first workspace and Admin using the command below. Provision further users with the `user` command, then have an Admin add those existing accounts from **Members**. To reset an account's password, use `password` with `ACCOUNT_EMAIL` and `ACCOUNT_PASSWORD`. Existing sessions last up to eight hours unless signed out.
4. For a public hostname, put an HTTPS reverse proxy on the host in front of port 8080. Forward `/api` and `/socket.io` to the same app and preserve WebSocket upgrades. A minimal Caddy configuration is shown below. With exactly one trusted proxy hop, set `TRUST_PROXY_HOPS=1` and `ENABLE_HSTS=true` after HTTPS works. Keep a single app replica for shared presence and in-memory rate limiting. Worker replicas can share the queue.
5. Verify `/api/health`, sign in, open the board in two browsers and export a PDF. Back up PostgreSQL and monitor both services. Keep Redis in persistent, no-eviction mode for sessions and queue state.

PowerShell provisioning:

```powershell
$env:ACCOUNT_NAME = 'Workspace Admin'
$env:ACCOUNT_EMAIL = 'admin@example.org'
$relaySecure = Read-Host 'New account password' -AsSecureString
$env:ACCOUNT_PASSWORD = [System.Net.NetworkCredential]::new('', $relaySecure).Password
$env:WORKSPACE_NAME = 'Project Office'
$env:WORKSPACE_SLUG = 'project-office'
docker compose exec -e ACCOUNT_NAME -e ACCOUNT_EMAIL -e ACCOUNT_PASSWORD -e WORKSPACE_NAME -e WORKSPACE_SLUG app node server/accounts.js workspace
Remove-Item Env:ACCOUNT_PASSWORD
```

On a Linux host, run the same setup from Bash:

```bash
read -rsp 'New account password: ' ACCOUNT_PASSWORD
printf '\n'
export ACCOUNT_PASSWORD
docker compose exec -e ACCOUNT_PASSWORD -e ACCOUNT_NAME='Workspace Admin' \
  -e ACCOUNT_EMAIL=admin@example.org -e WORKSPACE_NAME='Project Office' \
  -e WORKSPACE_SLUG=project-office app node server/accounts.js workspace
unset ACCOUNT_PASSWORD
```

Caddy on the host:

```caddyfile
relay.example.org {
    reverse_proxy 127.0.0.1:8080
}
```

Set up DNS and replace the hostname. Managed PostgreSQL and Redis are supported through their connection URLs when running the image outside Compose. Run the migration image once with the deployment database URL and run the same image separately with `node server/worker.js` for the worker. Keep credentials in your host's secret store and pass them at runtime.

## Permissions and collaboration

| Action | Admin | Manager | Contributor |
| --- | --- | --- | --- |
| Read assigned workspace, view audit, export PDF | Yes | Yes | Yes |
| Create a task | Yes | Yes | Yes, self or unassigned |
| Edit and move tasks | Any | Any | Own or unassigned |
| Delete task and manage sprints | Yes | Yes | — |
| Add an existing account or change a role | Yes | — | — |

“Assigned workspace” means a workspace with a membership record. Access checks run before every workspace HTTP route. The WebSocket handshake uses the same JWT and Redis session as the API. Joining a room requires a workspace membership. A server-side write compares the task version and rejects stale updates with HTTP 409 or the equivalent socket acknowledgement. Live cursors and editing indicators are ephemeral. Saved task edits are synchronized through a broadcast and a board refresh.

## Metrics and explanations

- **Completion** divides currently completed tasks by all current tasks in the workspace.
- **Sprint velocity** compares current assigned points with points currently marked done inside the sprint start and end timestamps. Later moves, reopening, deletion, or point edits can revise historical values.
- **Daily completions** count tasks currently marked done by UTC completion day over the last 14 days.
- **Workload** counts open tasks per current assignee. Any nonempty blocker field puts an open task in the blocked total.
- **Delivery risk** adds 3 points per overdue task, 4 per blocked open task in the active sprint, and 1 per active-sprint task due within three days. A task may count in more than one signal. Scores of 4 and 10 begin Watch and High. The score is a rule-based triage aid.
- **Explanation** uses the displayed rules by default. Set both `OPENAI_API_KEY` and `OPENAI_MODEL` to enable a labeled AI explanation of aggregate counts. Task titles, task text, assignees and audit entries stay in Relayboard. Provider errors or timeouts fall back to the labeled rules.

Analytics reads are cached for 45 seconds per workspace revision. Every board, sprint, and membership write creates an audit row and advances the revision in the same transaction. The report worker reads its own consistent snapshot and includes the latest 80 audit events. Report jobs are request-owner scoped and retain up to 100 completed results with a one-day BullMQ cleanup threshold. Download is immediate once the job finishes. Audit events are application activity records.

## Tests and API

```powershell
npm.cmd ci
npm.cmd test
npm.cmd run build
npm.cmd run test:integration
```

The integration test assumes a seeded demo stack at `http://127.0.0.1:8080`. Set `TEST_BASE_URL` to override it. It covers unauthenticated access, role and workspace boundaries, concurrent task creation, metrics caching, version conflicts, socket presence and cursors, live updates, audit writes, session revocation and the worker PDF. It creates ten parallel task writes that produce synthetic audit entries. Run it on a disposable stack. The Postman collection in `postman/` includes Admin, Manager and Contributor requests. Set its local `demoPassword` variable before running it.

## Project map

| Path | Purpose |
| --- | --- |
| `client/` | React, Vite, Tailwind CSS, Zustand, Chart.js, Socket.io client |
| `server/index.js` | Express REST boundary, session checks, rate limits |
| `server/board.js` | Workspace operations, transactional audit, metrics cache |
| `server/realtime.js` | Authenticated rooms, live cursors and editing |
| `server/worker.js` | BullMQ PDF worker |
| `server/schema.js` and `migrations/` | Drizzle schema and committed PostgreSQL migrations |
| `submission/` | Major-project report and slide deck |
| `tests/` | Unit and integration verification |

Reference documentation for [Drizzle migrations](https://orm.drizzle.team/docs/migrations) and [BullMQ Redis connections](https://docs.bullmq.io/guide/connections).
# relayboard
