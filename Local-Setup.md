# Local Setup

This page explains how to run WatchTower locally for development.

## Prerequisites

Before starting, make sure you have:

* Node.js installed
* npm installed
* Access to the project’s environment variables
* A PostgreSQL-compatible database connection string for the current `main` branch

WatchTower uses a Node/Express backend, a static frontend served by the backend, and a PostgreSQL database through Drizzle ORM.

## 1. Clone the Repository

```bash
git clone https://github.com/cse110-sp26-group08/WatchTower.git
cd WatchTower
```

## 2. Install Dependencies

From the root `WatchTower/` directory, install the backend dependencies:

```bash
npm install --prefix backend
```

This installs the packages needed by the Express backend.

## 3. Add Environment Files

Create the following two files inside the `backend/` directory:

```text
WatchTower/
└── backend/
    ├── .env
    └── .env.test
```

Both files should use this general structure:

```env
DATABASE_URL=<your-postgres-connection-string>
PORT=3000
SESSION_SECRET=<your-session-secret>
```

### Environment Variable Notes

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Connection string for the PostgreSQL database |
| `PORT` | Local port for the Express server |
| `SESSION_SECRET` | Secret used by Express sessions |

Do not commit `.env` or `.env.test`.

## 4. Start the App

From the root directory, run:

```bash
npm start
```

Then open:

```text
http://localhost:3000
```

You should see the WatchTower landing page.

## 5. Alternative Backend Start Command

If the app needs database migrations before starting, run the backend start script directly:

```bash
npm --prefix backend start
```

The backend start script runs Drizzle migrations first, then starts the Express server.

Use this command if you see database table or schema-related errors when running the app.

## 6. Run Tests

From the root directory:

```bash
npm test
```

This delegates to the backend test command.

You can also run the backend tests directly:

```bash
npm --prefix backend test
```

## 7. Local Development Flow

A typical local development workflow is:

```bash
git pull
npm install --prefix backend
npm --prefix backend start
```

Then visit:

```text
http://localhost:3000
```

After the app is running, you can:

1. Create a user account.
2. Log in.
3. Register an app to monitor.
4. Copy the generated API key.
5. Add `collector.js` to a test frontend project.
6. View collected errors and performance metrics in the dashboard.

## 8. Useful Local Routes

| Route | Description |
|---|---|
| `/` | Landing page |
| `/login` | Login page |
| `/signup` | Signup page |
| `/apps` | App selection page |
| `/dashboard` | Main dashboard |
| `/docs` | Collector setup docs |
| `/advanced-performance-metrics` | Detailed performance metrics |
| `/advanced-error-metrics` | Detailed error metrics |
| `/settings` | User settings page |

Some routes require an active login session.

## 9. Troubleshooting

### `DATABASE_URL` Error

If the app cannot connect to the database, check that:

* `backend/.env` exists
* `DATABASE_URL` is filled in
* The database URL is valid
* The database service is running and reachable

### Port Already in Use

If port `3000` is already being used, change the port in `backend/.env`:

```env
PORT=3001
```

Then open:

```text
http://localhost:3001
```

### Missing Tables or Schema Errors

Run the backend start command so migrations are applied:

```bash
npm --prefix backend start
```

### Login or Session Issues

If login does not persist, check that `SESSION_SECRET` is set in `backend/.env`.

For local development, the backend has a fallback session secret, but using an explicit value is better.

### Dependency Issues

If packages seem outdated or missing, reinstall backend dependencies:

```bash
rm -rf backend/node_modules
npm install --prefix backend
```

On Windows PowerShell, use:

```powershell
Remove-Item -Recurse -Force backend/node_modules
npm install --prefix backend
```

