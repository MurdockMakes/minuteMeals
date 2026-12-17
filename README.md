# Minute Meals

A campus food ordering prototype for UMass Amherst. Customers and student deliverers have separate views for browsing food and managing orders. Our eight-person team built it for COMPSCI 320 in spring 2026.

[Run locally](#run-locally) · [Test the app](#test-the-app) · [CI workflow](.github/workflows/ci.yml) · [Team](#team)

## My contributions

I’m Alex Murdock. I worked on deployment, automated testing and code review.

- **Local development.** I configured [Docker Compose](docker-compose.yml) and [Nginx](nginx/dev.conf) to serve the Vue app and proxy API requests to FastAPI.
- **Test isolation.** I wrote a [Bash runner](end2endTest/run-clone-db) that copies the local PostgreSQL database, points the API at the temporary copy and cleans it up when the run exits. Playwright runs registration and login against its own database.
- **Continuous integration.** I set up [GitHub Actions](.github/workflows/ci.yml), wrote integration and browser tests, and reviewed teammates’ pull requests. The browser job waits for both the backend checks and frontend linting.

## How a request moves through the app

```mermaid
flowchart LR
    Browser --> Nginx
    Nginx -->|Pages| Vue["Vue 3 and Vite"]
    Nginx -->|/api/| API["FastAPI"]
    Browser -->|Login and registration on port 8000| API
    API --> DB[("PostgreSQL 16")]
```

Nginx forwards `/api/health` to [FastAPI](backend/app/main.py) as `/health`. The [Vue router](frontend/src/main.ts) handles navigation between customer and delivery views. [Registration](frontend/src/components/Register.vue) and [login](frontend/src/components/Login.vue) call `http://localhost:8000` directly by default, so the development stack exposes that port too.

## Run locally

> [!IMPORTANT]
> Use an isolated, disposable database. The [development initializer](backend/app/init_db.py) drops and recreates the application tables when FastAPI starts, including after a restart or reload. The browser test runner restarts services too. Keep any data you need in a separate database.

Install Git and Docker with Compose. The containers provide Python, Node.js and PostgreSQL. Leave host ports 80 and 8000 available.

```sh
git clone https://github.com/MurdockMakes/minuteMeals.git
cd minuteMeals
```

Create a file named `.env` next to `docker-compose.yml`. These example values are for a local development database. If you change the database user, password or name, update `DATABASE_URL` to match.

```dotenv
POSTGRES_USER=postgres
POSTGRES_PASSWORD=local_meals
POSTGRES_DB=myapp
DATABASE_URL=postgresql+psycopg2://postgres:local_meals@db:5432/myapp
```

```sh
docker compose up --build -d
docker compose ps
```

1. Check [API health](http://localhost/api/health). Once startup finishes, it should return `{"ok":true}`.
2. Visit [the home page](http://localhost/) and try [registration](http://localhost/Register) with a test account.
3. Open the [interactive API docs](http://localhost:8000/docs) to inspect the available routes.

If the app is still starting, check `docker compose logs backend db`. Stop the stack with `docker compose down`. Compose keeps the named volume, but the API still resets its tables at startup.

## Test the app

| Layer | What it checks | Source |
| --- | --- | --- |
| Backend | API health and user profiles against PostgreSQL | [pytest suite](backend/tests) |
| Frontend | Vue code style and lint rules | [Package scripts](frontend/package.json) |
| Browser | Homepage, registration, login and the customer landing page | [Playwright specifications](end2endTest/tests) |

### Browser tests against a temporary database

GitHub Actions starts an isolated PostgreSQL service named `test_db` using the [test Compose configuration](docker-compose.test.yml). It checks both the API and the home page before running the Chromium tests. The local runner below takes a different approach and creates a temporary copy of the development database.

Use a development checkout with the local database initialized. The runner needs Bash, curl, Docker Compose, Node.js and npm. It temporarily restarts the local app services, so finish any manual testing first.

```sh
cd end2endTest
npm ci
npm test
```

For an existing disposable stack, `npm run test:plain` runs Playwright against `http://127.0.0.1` without making a database copy. Install Chromium first with `npx playwright install chromium` if necessary. These tests write data to whichever database the running API uses.

### Backend and frontend checks

The [CI workflow](.github/workflows/ci.yml) has the complete setup, including Python 3.14, a PostgreSQL test instance, formatting checks, Pyright and pytest. To run the frontend checks from the repository root with Node.js and npm installed, use the following commands.

```sh
cd frontend
npm ci
npm run lint
```

## Team

UMass Amherst COMPSCI 320, Team 3, spring 2026. Course manager Dr. Perretta.

Ayman Blanco, Alex Murdock, Colin Kirn, Grace Huang, Gruia Pascale, Isabelle Neves, Rama Bachimanchi and Samuel Parkin.
