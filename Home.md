# WatchTower Wiki

Welcome to the WatchTower project wiki. This wiki explains what WatchTower does, how the repository is organized, how to run the app locally, and how developers can integrate the WatchTower collector into their own web apps.

## Wiki Pages

* [[Home](https://chatgpt.com/c/Home)](Home)
* [[Local Setup](https://chatgpt.com/c/Local-Setup)](Local-Setup)
* [[Setting up collector](https://chatgpt.com/c/Setting-up-collector)](Setting-up-collector)
* [[Testing](https://chatgpt.com/c/Testing)](Testing)

## Project Overview

WatchTower is a web monitoring application for developers who want a simple way to track the health of their web apps. After creating an account, users can register one or more applications, monitor their uptime, collect frontend error data, collect performance metrics, and receive alerts when a monitored app appears to be down.

The goal of WatchTower is to make monitoring lightweight and easy to add to an existing project. Developers should only need to register their app, copy a small collector script into their project, and view the results in the WatchTower dashboard.

## Main Features

### Uptime Monitoring

WatchTower can periodically check whether a registered app URL is reachable. The app stores the status history and can use repeated failed checks to determine whether a site is actually down instead of immediately alerting on a single temporary failure.

### Error Tracking

The collector can capture JavaScript errors from a monitored frontend app and send them to WatchTower. These events may include an error message, stack trace, URL, severity, release version, and timestamp.

For setup instructions, see [[Setting up collector](https://chatgpt.com/c/Setting-up-collector)](Setting-up-collector).

### Performance Tracking

WatchTower can collect frontend performance data such as page load time, DOM content loaded time, time to first byte, API latency, and memory usage. This helps developers identify slow pages or performance regressions.

### Multi-App Dashboard

A single user can monitor multiple apps. The dashboard flow is intended to be simple: log in, select an app, and view uptime, errors, and performance data for that app.

### Email Alerts

WatchTower includes downtime notification logic. The intended behavior is to avoid spamming users by only sending downtime alerts after repeated failed checks, and then sending a recovery email once the app is reachable again.

## Tech Stack

### Frontend

* HTML
* CSS
* Client-side JavaScript
* Dashboard pages for app selection, metrics, documentation, login, and signup

### Backend

* Node.js
* Express
* Drizzle ORM
* PostgreSQL / Neon database support
* Express sessions
* bcrypt for password handling
* Jest and Supertest for testing

For test instructions, see [[Testing](https://chatgpt.com/c/Testing)](Testing).

### Monitoring Collector

* `collector.js`
* Added directly to a monitored web app
* Sends error and performance events to the WatchTower backend

For collector setup, see [[Setting up collector](https://chatgpt.com/c/Setting-up-collector)](Setting-up-collector).

## Repository Structure

```text
WatchTower/
├── backend/
│   ├── app.js                  # Express server entry point
│   ├── controllers/            # Business logic for users, apps, and events
│   ├── endpoints/              # Express route handlers
│   ├── schema/                 # Drizzle ORM database schema
│   ├── util/                   # Shared utilities, database setup, email, downtime logic
│   ├── migrations/             # Database migrations
│   └── tests/                  # Backend integration tests
├── frontend/
│   ├── webpages/               # HTML pages
│   ├── js/                     # Frontend JavaScript
│   ├── styling/                # CSS stylesheets
│   └── assets/                 # Static assets
├── documentation/
│   ├── rest-api.md             # REST API reference
│   └── backend-utils.md        # Backend utility documentation
├── planning/
│   ├── architecture_decisions/  # Architecture notes
│   ├── backlogs/               # Project backlog
│   ├── frontend_design/        # Frontend planning/design files
│   └── project_planning/       # Project planning documents
├── collector.js                # Client-side monitoring script
├── package.json
└── README.md
```

## Getting Started

For full setup instructions, see [[Local Setup](https://chatgpt.com/c/Local-Setup)](Local-Setup).

### Prerequisites

Before running WatchTower locally, make sure you have:

* Node.js installed
* npm installed
* Access to the required environment variables
* A PostgreSQL-compatible database connection string for the current `main` branch

### Install Dependencies

From the root `WatchTower/` directory, install backend dependencies:

```bash
npm install --prefix backend
```

### Configure Environment Variables

Create the following files inside the `backend/` directory:

```text
backend/
├── .env
└── .env.test
```

For the current SQL/PostgreSQL setup, the files should include:

```env
DATABASE_URL=<your-postgres-connection-string>
PORT=3000
SESSION_SECRET=<your-session-secret>
```

Do not commit `.env` or `.env.test`.

### Start the App

From the root directory:

```bash
npm start
```

This starts the Express backend and serves the frontend pages. Then open:

```text
http://localhost:3000
```

### Run Tests

From the root directory:

```bash
npm test
```

This delegates to the backend test script.

For more details, see [[Testing](https://chatgpt.com/c/Testing)](Testing).

## Using WatchTower

### 1. Create an Account

Open WatchTower locally and sign up for an account. After creating an account, log in to access the app selection and dashboard flow.

### 2. Register an App

On the app selection page, create a monitored app by entering its name and, optionally, the URL that WatchTower should check for uptime.

After the app is created, WatchTower associates the app with an API key. This API key is used by the collector script to send telemetry data to the backend.

### 3. Add the Collector to Your App

For full collector setup instructions, see [[Setting up collector](https://chatgpt.com/c/Setting-up-collector)](Setting-up-collector).

Copy `collector.js` into the web app you want to monitor. For example:

```text
your-project/
└── scripts/
    └── collector.js
```

Then add the script tag to the HTML page you want to monitor:

```html
<script
  id="collector-script"
  src="/scripts/collector.js"
  data-apikey="YOUR_API_KEY"
  data-release="1.0.0">
</script>
```

Replace:

* `YOUR_API_KEY` with the API key generated by WatchTower
* `1.0.0` with your app version, release name, or commit SHA

Once added, the collector can send error and performance data to WatchTower.

### 4. View Metrics

After data is collected, use the WatchTower dashboard to inspect:

* Current app status
* Recent downtime events
* JavaScript error events
* Performance metrics
* API latency data
* App-specific monitoring history

## REST API Summary

WatchTower exposes API routes under:

```text
/api
```

Main API groups include:

### User Routes

```http
POST   /api/users
GET    /api/users/:id
PATCH  /api/users/:id
DELETE /api/users/:id
```

These routes create, fetch, update, and delete WatchTower users.

### App Routes

```http
POST   /api/apps
GET    /api/apps/:id
GET    /api/apps/users/:ownerId
DELETE /api/apps/:id
POST   /api/apps/:id/forceStatus
```

These routes create monitored apps, fetch app information, list apps by owner, delete apps, and manually trigger a status check.

### Error Event Routes

```http
POST   /api/events/error
GET    /api/events/error/:id
GET    /api/events/error/apps/:appId
DELETE /api/events/error/:id
```

These routes ingest, fetch, list, and delete error events.

### Performance Event Routes

```http
POST   /api/events/performance
GET    /api/events/performance/:id
GET    /api/events/performance/apps/:appId
DELETE /api/events/performance/:id
```

These routes ingest, fetch, list, and delete performance events.

For full request/response examples, see `documentation/rest-api.md`.

## Downtime Alert Behavior

WatchTower is designed to avoid false alarms. Instead of notifying the user after one failed check, the backend can wait for multiple failed checks before sending a downtime email.

Current intended behavior:

* If there are fewer than three checks, WatchTower does not alert yet.
* If the site is up and no alert is active, WatchTower does nothing.
* If the site is down for the required number of checks, WatchTower sends a downtime email.
* If the site later recovers, WatchTower sends a recovery notification.
* If an alert has already been sent for the same outage, WatchTower avoids sending repeated downtime emails.

This keeps notifications useful without overwhelming the user.

## Development Notes

### Backend Development

The backend is organized around controllers, endpoints, database schema files, and utility modules.

Useful backend areas:

* `backend/app.js` — Express app setup and route registration
* `backend/endpoints/` — HTTP route handlers
* `backend/controllers/` — business logic
* `backend/schema/` — database schema
* `backend/util/` — database, email, and downtime utilities
* `backend/tests/` — Jest/Supertest test coverage

For backend test instructions, see [[Testing](https://chatgpt.com/c/Testing)](Testing).

### Frontend Development

The frontend is currently served as static pages through Express.

Important frontend pages include:

* `index.html` — landing page
* `login.html` — login page
* `signup.html` — signup page
* `app_selection.html` — app selection / app creation page
* `dashboard.html` — main monitoring dashboard
* `docs.html` — setup documentation page
* `advanced_error_metrics.html` — detailed error metrics page
* `advanced_performance_metrics.html` — detailed performance metrics page

### Collector Development

The collector should stay lightweight so it does not slow down the monitored app. Its main responsibility is to collect useful browser-side data and send it asynchronously to WatchTower.

Collector responsibilities may include:

* Capturing unhandled JavaScript errors
* Capturing unhandled promise rejections
* Measuring page performance
* Measuring API latency
* Sending event data with the app API key
* Including release/version information when available

For setup instructions, see [[Setting up collector](https://chatgpt.com/c/Setting-up-collector)](Setting-up-collector).

## Roadmap / Future Ideas

Check the `backlog.md` file for future features we did not get to.
