```markdown
# erp-api-sync

Short description
This repository contains services and scripts to synchronize local ERP data with external/cloud APIs. It combines T-SQL stored procedures for database-side logic with TypeScript sync workers and API adapters.

## Contents

- /sql/ — T-SQL scripts and stored procedures used by the ERP database
- /src/ — TypeScript sync workers and API adapters (NestJS or plain TS scripts)
- /docker/ — Docker Compose files for local testing
- /docs/ — architecture notes, diagrams and runbooks
- README.md — this file

## Quick start (local)

1. Clone repo:
   git clone https://github.com/Hogar77/erp-api-sync.git

2. Create a .env file (example shown, do NOT store real credentials here)
```

DB_HOST=localhost
DB_PORT=1433
DB_USER=example
DB_PASS=example
API_BASE_URL=https://api.example.com
API_KEY=your_api_key_here

````

3. Apply DB scripts (example for MS SQL / T-SQL):
- Execute SQL files in `/sql/` on your ERP database in the order indicated by filename prefixes.

4. Run sync worker locally:
- npm install
- npm run build
- npm run start

Or using Docker:
- docker compose up --build

## Configuration & env
- Provide DB connection string and API credentials via environment variables.
- Example `docker/.env.example` contains the minimal variables used by compose files (do not commit real secrets).

## Example API call (testing)
Request:
```bash
curl -X POST "http://localhost:3000/sync/run" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-d '{"entity":"customers"}'
````

Response:

```json
{ "status": "ok", "synced": 42, "errors": 0 }
```

## Architecture notes

- Database-side: Stored procedures handle data normalization, change capture and conflict resolution (T-SQL).
- Worker-side: TypeScript service(s) poll the DB for pending changes and push/pull to external APIs using retry/backoff and idempotency keys.
- Connectivity patterns: supports Reverse SSH / Cloudflare Tunnel / WireGuard for on-premise ERP systems without a fixed IP. Use secure tokens and TLS for all external connections.
- Logging & observability: sync jobs include structured logs, retry metrics and error queues for manual inspection.

## Deployment

- Use Docker Compose for simple deployments; for production prefer container orchestration (Docker Swarm / Kubernetes) or systemd + docker on a VPS.
- Recommended infra: public VPS for API endpoints, Nginx as reverse proxy, Certbot (Let's Encrypt) for TLS.
- For on-premise connectivity, options:
  - Cloudflare Tunnel (cloudflared) — secure, no port forwarding required
  - autossh reverse tunnel to VPS + nginx reverse proxy
  - WireGuard VPN between VPS and on-premise host

## Security & secrets

- DO NOT commit real `.env` files, private keys, or credentials.
- If secrets were accidentally committed, remove them from history (BFG / git filter-repo) and rotate the keys immediately.
- Use short-lived tokens where possible and limit scope/permissions on integration accounts.

## Troubleshooting & runbooks

- Healthcheck endpoint: `/health` (returns service and DB connectivity status)
- Common issues:
  - DB connectivity — verify network and credentials
  - Auth failures — check token validity and scopes
  - Stuck sync jobs — inspect error queue logs and re-run idempotent job

## Links & related repos

- Backend API example: https://github.com/Hogar77/sql-api
- Frontend demo: https://github.com/Hogar77/front-b2b

## Contributing / testing

- Run unit tests:
  - npm run test
- Lint and formatting:
  - npm run lint
  - npm run format
