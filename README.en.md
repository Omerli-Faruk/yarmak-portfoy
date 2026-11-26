<div align="center">

<img src="frontend/public/logo.png" alt="Yarmak" width="88" />

# Yarmak

A portfolio tracker for Borsa Istanbul stocks, TEFAS funds, gold and foreign currencies.

[Türkçe](README.md) · **English**

</div>

You enter your buys and sells by hand; the app calculates your average cost, realized and unrealized profit/loss, dividends, and how your portfolio's value changes over time. It does not connect to a bank or brokerage account and does not give investment advice.

![Portfolio overview](docs/screenshots/portfoy.png)

| Assets | Markets | Asset detail (dark theme) |
| --- | --- | --- |
| ![Assets](docs/screenshots/varliklar.png) | ![Markets](docs/screenshots/piyasalar.png) | ![Asset detail](docs/screenshots/varlik-detay.png) |

<sub>Screenshots are taken from the demo account. The interface is in Turkish.</sub>

## Features

- Stocks, funds, gram gold and foreign currencies in one portfolio
- Commission-aware weighted average cost, realized and unrealized profit/loss
- Bonus issues and reverse splits are applied to past transactions
- Dividend records with withholding tax
- Daily portfolio value records and period return charts
- Price alerts
- Market screen: indices, the day's top gainers and losers, an asset screener
- TRY / USD view (at the current USD/TRY rate)

## Quick start

All you need is [Docker](https://docs.docker.com/get-docker/) (Docker Desktop, or Docker Engine with Compose v2).

```bash
git clone https://github.com/Omerli-Faruk/yarmak-portfoy.git
cd yarmak-portfoy
docker compose up -d --build
```

The first build takes a few minutes. Then:

| | Address |
| --- | --- |
| Web app | http://localhost:3000 |
| API | http://localhost:8080/v1 |
| Swagger | http://localhost:8080/swagger/index.html |

The database starts empty. To load the BIST 100 stocks and a list of commonly used TEFAS funds:

```bash
docker compose run --rm seed
```

To try an account that already has transactions, create the demo account and log in with `demo` / `demo12345`:

```bash
docker compose run --rm demo_seed
```

Fund price history is not there on first start; it is downloaded in the background when you open a fund. To download five years of history for all mutual funds up front (takes 20-30 minutes):

```bash
docker compose run --rm deep_seeder
```

If you also want pension fund history, choose fund types with `FON_TIPLERI` (this roughly doubles the time):

```bash
docker compose run --rm -e FON_TIPLERI=YAT,EMK deep_seeder
```

To stop, run `docker compose down`; to delete the database as well, `docker compose down -v`.

### Where is the data stored?

Users, transactions and price history live only in a Docker volume on your own computer (`yarmak_postgres_data`). The repository contains no database dump; every installation starts with an empty database and fetches prices itself from the sources listed below.

## Configuration

No settings are required when running with Docker. To change any values:

```bash
cp .env.example .env
```

| Variable | Default | Description |
| --- | --- | --- |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `postgres` / `postgres` / `yarmak` | Database credentials |
| `DB_PORT` / `PORT` / `FRONTEND_PORT` | `5432` / `8080` / `3000` | Ports opened on your computer. The database is reachable only on `127.0.0.1`. |
| `JWT_SECRET` | empty | If empty, the API generates a temporary key on every start. On a server, set a permanent one with `openssl rand -hex 32`. |
| `ALLOWED_ORIGINS` | `http://localhost:3000,...` | Frontend addresses the API accepts (CORS) |
| `COOKIE_SECURE` | `false` | Must be `true` behind HTTPS |
| `ENABLE_SWAGGER` | `true` | Set to `false` to turn off the Swagger UI |
| `TRUSTED_PROXIES` | `172.20.0.10` | Addresses whose `X-Real-IP` header the API trusts (comma-separated, CIDR allowed). The default is the frontend container's fixed address in Docker, so the rate limit applies to each user's own IP. The header is ignored from any other address. |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8080/v1` | The API address used by the browser. It is baked into the code at build time, so after changing it run `docker compose up -d --build frontend`. |

These settings are meant for local use. If you run it on a server that is reachable from the internet, at least set `JWT_SECRET`, `POSTGRES_PASSWORD`, `COOKIE_SECURE=true` and `ENABLE_SWAGGER=false`, and put a reverse proxy that provides HTTPS in front of it.

## Development

While working on the code, the backend and frontend run directly on your computer, so changes show up without rebuilding images. Requirements: Go 1.25+, Node.js 22 and [goose](https://github.com/pressly/goose).

If the whole app is running in Docker, stop the API and frontend first, otherwise ports 8080 and 3000 will clash:

```bash
docker compose stop api frontend
```

### 1. Database

The easiest option for PostgreSQL is the database in Docker:

```bash
docker compose up -d db
```

If you use your own PostgreSQL 16 installation, create a database named `yarmak` and change `DB_URL` in the `backend/.env` file below to match.

### 2. Backend

```bash
cd backend
cp .env.example .env
goose -dir sql/schema postgres "postgres://postgres:postgres@localhost:5432/yarmak?sslmode=disable" up
go run ./cmd/seed          # asset list (optional)
go run ./cmd/seed -demo    # demo / demo12345 account (optional)
go run .                   # http://localhost:8080
```

### 3. Frontend

```bash
cd frontend
npm ci
npm run dev                # http://localhost:3000
```

By default the frontend connects to the API at `http://localhost:8080/v1`. For a different address, set `NEXT_PUBLIC_API_URL` in `frontend/.env.local`.

### Generated code

`backend/internal/database` and `backend/docs` are not edited by hand; regenerate them in the `backend` folder:

```bash
sqlc generate                                                                        # when SQL queries change (sqlc v1.31.1)
go run github.com/swaggo/swag/cmd/swag@v1.16.6 init --parseDependency --parseInternal  # when handler comments change
```

## How it works

`docker compose up` starts PostgreSQL, applies the migrations in `backend/sql/schema` with goose, then starts the API and the frontend.

The API runs as a single Go process and updates prices in the background:

- BIST, gold and currencies: every 5 minutes between 10:00 and 18:15 on business days
- TEFAS funds: at 09:00, at 18:15, and every half hour between 18:00 and 21:00
- Missing fund history: funds in the queue are downloaded one by one
- Portfolio value: recorded once a day after 18:00

The `/api/*` routes in Next.js fetch Yahoo Finance and Truncgil data on the server for the market screen and asset details, and keep it in a short-lived cache. If gram gold can't be fetched from Truncgil, it is calculated from the ounce price and the USD/TRY rate.

The average cost calculation lives in one place, the `backend/internal/wac` package; both the API and the daily portfolio record use it.

### Data sources

Prices are fetched from public pages and services: TEFAS, Yahoo Finance, Bigpara, Google Finance and Truncgil. These sources have no official API contract; if their format changes, the related fetcher may break. The project is for personal and educational use; check each source's terms of use before using the data commercially.

## API

All endpoints are under `/v1`; see the Swagger UI for details. Authentication uses HttpOnly cookies.

| Group | Endpoints |
| --- | --- |
| Account | `POST /register`, `POST /login`, `POST /refresh`, `POST /revoke`, `POST /revoke-all`, `GET /me` |
| Assets | `GET /assets`, `GET/POST /assets/lookup`, `GET /assets/daily-changes`, `GET /assets/{id}/summary`, `GET /assets/{id}/price-history`, `POST /assets/{id}/backfill` |
| Transactions | `GET/POST /transactions`, `PUT/DELETE /transactions/{id}` |
| Portfolio | `GET /portfolio/holdings`, `GET /portfolio/summary`, `GET /portfolio/value-history`, `DELETE /portfolio/holdings/{symbol}` |
| Dividends | `GET/POST /dividends`, `PUT/DELETE /dividends/{id}` |
| Splits | `GET /assets/{id}/splits` |
| Alerts | `GET/POST /alerts`, `DELETE /alerts/{id}` |
| Admin | `POST /assets`, `POST /splits` |
| Health | `GET /healthz` |

`GET /assets/lookup` searches only the database. A symbol that isn't in the system can be looked up from external sources and added with `POST /assets/lookup`, only for logged-in users and a limited number of times per user.

The refresh token is replaced on every refresh. If an old, revoked token is used again, it is treated as stolen and all of the user's sessions are closed. With `POST /revoke-all` a user can log out of all devices.

New accounts get the `USER` role. To use the admin endpoints, change the account's role in the database:

```bash
docker compose exec db psql -U postgres -d yarmak -c "UPDATE users SET role = 'ADMIN' WHERE email = 'you@example.com';"
```

## Project structure

```
.
├── docker-compose.yml
├── .env.example
├── backend/
│   ├── main.go              # HTTP server and background jobs
│   ├── cmd/
│   │   ├── seed/            # asset list and demo account
│   │   ├── tefas_deep_seeder/
│   │   └── tefas_sync/      # manual fund catalog/history sync
│   ├── internal/
│   │   ├── auth/            # JWT, passwords, refresh tokens
│   │   ├── database/        # code generated by sqlc
│   │   ├── handlers/        # HTTP handlers
│   │   ├── router/          # routes, CORS, rate limit
│   │   ├── scraper/         # price fetchers and scheduled jobs
│   │   ├── services/        # portfolio, transaction and asset logic
│   │   └── wac/             # weighted average cost
│   ├── sql/schema/          # goose migrations
│   ├── sql/queries/         # sqlc queries
│   └── docs/                # Swagger (generated by swag)
└── frontend/
    └── src/
        ├── app/             # pages and /api routes
        ├── components/
        ├── context/ hooks/
        └── lib/
```

## Tests

Backend (in the `backend` folder):

```bash
go test -race ./...
```

Frontend (in the `frontend` folder):

```bash
npx next typegen && npx tsc --noEmit && npm run lint
```

On every push and pull request, GitHub Actions runs golangci-lint, the tests and the build for the backend, and the type check, lint and build for the frontend.

## License

[MIT](LICENSE)

<sub>Yarmak is not an investment advice tool. Prices shown may be delayed or incorrect.</sub>
