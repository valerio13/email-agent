# Email agent

Reads new mail every day, writes a prioritized summary (urgent, needs a reply, informational) and prepares reply drafts. A human reviews and approves every draft in a dashboard. The agent never sends email.

Status: complete, working end to end in both demo mode and with a real Gmail mailbox.

- Done: settings, domain models, persistence (PostgreSQL, Alembic migrations, repositories), provider interfaces with demo and fake implementations, services, the factory, the REST API, the daily scheduler, the dashboard (reviewed, tested, accessible), the Gmail provider, the LangChain model provider (through OpenRouter) and the Docker image with its Compose setup.
- Next: the app has no login, so it is not deployed publicly. Adding authentication would be the next step to do so.

## Architecture

See [docs/architecture.md](docs/architecture.md).

## Stack

Python 3.12, FastAPI, Pydantic, LangChain, SQLAlchemy 2, Alembic, APScheduler, PostgreSQL, React.

## Run locally

Requires Docker and [uv](https://docs.astral.sh/uv/).

```bash
cp .env.example .env   # then fill in the values
docker compose up -d db
cd backend && uv sync
uv run alembic upgrade head   # create the database tables
uv run fastapi dev            # API at http://127.0.0.1:8000, docs at /docs
```

Dashboard (Node 24 and npm), in a second terminal:

```bash
cd frontend && npm install
npm run dev                   # http://localhost:5173, proxies /api to the API on port 8000
```

To run everything as one process, the way it is served in production, build the dashboard and let the API serve it:

```bash
cd frontend && npm run build
cd ../backend && uv run fastapi run   # dashboard and API at http://127.0.0.1:8000
```

Frontend checks: `npm run lint`, `npm run build` (type-checks the app and its tests) and `npm test`.

## Run with Docker

Needs only Docker. One image holds the API and the compiled dashboard, and the stack starts PostgreSQL next to it:

```bash
cp .env.example .env   # fill in POSTGRES_USER, POSTGRES_PASSWORD (no special characters) and POSTGRES_DB
docker compose up -d --build   # dashboard and API at http://127.0.0.1:8000
```

The app creates its tables when it starts, and it starts in demo mode unless `.env` sets `DEMO_MODE=false`. Compose builds the database URL itself, so the `DATABASE_URL` line of `.env` is only for running outside Docker.

`docker-compose.override.yml`, which `docker compose up` loads by itself, publishes the ports on 127.0.0.1 only: the app on 8000 and the database on 5432, or `APP_PORT` and `DB_PORT` when they are set. On a server, start the stack with `docker compose -f docker-compose.yml up -d --build` so that nothing is published, and have a reverse proxy send a domain to port 8000 of the `app` service. The app has no login: on a public server keep `DEMO_MODE=true`, so that nobody can reach a real mailbox through it.

### Test stack next to production

A test stack uses the production ports plus 10000 and its own project name, so it has its own containers and its own database volume and never touches production:

```bash
APP_PORT=18000 DB_PORT=15432 docker compose -p email-agent-test up -d --build   # http://127.0.0.1:18000, database on 127.0.0.1:15432
docker compose -p email-agent-test down                                         # stop it (add -v to also delete the test database)
```

In PowerShell:

```powershell
$env:APP_PORT = "18000"; $env:DB_PORT = "15432"; docker compose -p email-agent-test up -d --build
docker compose -p email-agent-test down; Remove-Item Env:APP_PORT, Env:DB_PORT
```

## Demo mode

Runs on fictitious emails and needs no mailbox credentials (`DEMO_MODE=true`). Open `/docs` and call `POST /api/demo/run` to load and analyse the demo emails. They are dated relative to today, so the demo always looks current. `POST /api/demo/reset` wipes the data and loads them again.

## Real Gmail mode

Use a dedicated test account, never your own mailbox.

1. In Google Cloud Console create a project, enable the Gmail API and set up the OAuth consent screen as External. Add the test account as a test user.
2. Create an OAuth client of type Desktop app and put its client id and secret in `.env` (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`).
3. Run `uv run python -m app.cli authorize-gmail` from `backend/`, sign in, and paste the printed `GOOGLE_REFRESH_TOKEN=...` line into `.env`.
4. Set `DEMO_MODE=false`. Keep `LLM_PROVIDER=fake` to try the mailbox without a real model, or connect one (next section).
5. Click Check new mail in the dashboard to fetch and analyse the mail now (it can take a minute with a real model), or run `uv run python -m app.cli run-pipeline`. Otherwise the daily run does it. Each run reads the inbox mail that `GMAIL_QUERY` matches (by default the last 2 days, at most `GMAIL_MAX_EMAILS`) and skips what is already stored.

The app asks for `gmail.readonly` and `gmail.compose`. Approving a draft creates it in the Gmail account and never sends it. While the Google Cloud app is in Testing, the refresh token expires after 7 days and the step 3 command has to be repeated. Publishing the app (In production, unverified, only for your own account) avoids that.

## Real model

The model is reached through [OpenRouter](https://openrouter.ai), which gives access to many vendors with one key. In `.env` set:

```
LLM_PROVIDER=openrouter
LLM_MODEL=anthropic/claude-haiku-5.5
OPENROUTER_API_KEY=<a key from https://openrouter.ai/keys>
```

Any OpenRouter model that supports structured outputs works as `LLM_MODEL`. It is only used outside demo mode. The model has no tools: it answers with a structured analysis that is validated before anything is stored, and the email is handed to it as untrusted data. Each email goes to OpenRouter and the vendor behind the model, so use a test mailbox.

## Security

- No credentials in the repository. Configuration is read from environment variables only.
- Gmail access uses the minimum OAuth scopes. The mail provider has no send operation.
- Secrets are scanned with gitleaks on every commit and in CI.

## License

MIT
