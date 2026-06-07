# Testing

This page explains how to run the WatchTower test suite and how the current tests are organized.

## Overview

WatchTower uses backend tests to check that the main server-side functionality works correctly.

The current test setup uses:

* Jest
* Supertest
* Node.js test environment
* Backend integration and controller tests

Most tests are located in:

```text
backend/tests/
```

## 1. Install Dependencies

Before running tests, make sure backend dependencies are installed.

From the root `WatchTower/` directory, run:

```bash
npm install --prefix backend
```

## 2. Add Test Environment Variables

Create a `.env.test` file inside the `backend/` directory.

```text
WatchTower/
└── backend/
    └── .env.test
```

The file should include the test database connection string and any other required test values.

Example:

```env
DATABASE_URL=<your-test-postgres-connection-string>
PORT=3000
SESSION_SECRET=<your-test-session-secret>
```

Use a separate test database when possible so tests do not affect development or production data.

## 3. Run All Tests

From the root directory, run:

```bash
npm test
```

This command delegates to the backend test script.

You can also run the backend tests directly:

```bash
npm --prefix backend test
```

## 4. What the Test Command Does

The backend test command runs Jest in the Node environment.

The backend test script is:

```bash
node --experimental-vm-modules node_modules/jest/bin/jest.js --runInBand
```

The `--runInBand` flag makes Jest run tests one at a time instead of in parallel.

This is useful for backend tests that share database setup, environment variables, or server-side resources.

## 5. Test File Organization

Current backend tests are stored in:

```text
backend/tests/
```

Important test files include:

| File | Purpose |
|---|---|
| `appController.test.js` | Tests app creation, lookup, deletion, API keys, and owner-based app queries |
| `appEndpoints.test.js` | Tests app-related API routes |
| `downtimeNotificationEnsurer.test.js` | Tests downtime alert and recovery notification behavior |
| `emailService.test.js` | Tests email utility behavior |
| `eventController.test.js` | Tests error and performance event controller logic |
| `eventEndpoints.test.js` | Tests event-related API routes |
| `userController.test.js` | Tests user creation, lookup, update, and deletion logic |
| `userEndpoints.test.js` | Tests user-related API routes |
| `jest.setup.js` | Shared Jest setup file |

## 6. Controller Tests

Controller tests focus on backend business logic.

Examples of controller behavior that should be tested:

* Creating users
* Creating monitored apps
* Generating app API keys
* Looking up apps by owner ID
* Looking up apps by API key
* Deleting apps
* Saving error events
* Saving performance events
* Handling invalid input

Controller tests are useful because they test logic without needing to manually use the frontend.

## 7. Endpoint Tests

Endpoint tests check the Express API routes.

These tests usually make HTTP requests against the backend and verify that the response is correct.

Examples of endpoint behavior that should be tested:

* `POST /api/users`
* `GET /api/users/:id`
* `PATCH /api/users/:id`
* `DELETE /api/users/:id`
* `POST /api/apps`
* `GET /api/apps/:id`
* `GET /api/apps/users/:ownerId`
* `DELETE /api/apps/:id`
* `POST /api/events/error`
* `POST /api/events/performance`

Endpoint tests help confirm that the API works the way the frontend and collector expect.

## 8. Event Tests

WatchTower tracks two main event types:

* Error events
* Performance events

Event tests should check that the backend can:

* Accept a valid event payload
* Reject an invalid event payload
* Associate events with the correct app
* Fetch events for a specific app
* Delete events when needed

These tests are important because the collector depends on the event API to send monitoring data to WatchTower.

## 9. Downtime Notification Tests

Downtime notification tests check the logic for alerting users when an app appears to be down.

These tests should verify behavior such as:

* No alert is sent after only one failed check
* An alert is sent after repeated failed checks
* Duplicate downtime alerts are avoided
* A recovery email is sent when the app comes back online
* No recovery email is sent when no downtime alert was active

This helps prevent users from receiving too many emails for temporary or repeated failures.

## 10. Email Service Tests

Email service tests check the email utility code.

These tests should verify that:

* Email messages are created correctly
* Required email fields are included
* The correct recipient is used
* The correct subject is used
* Errors are handled safely

For local testing, email sending should usually be mocked so tests do not send real emails.

## 12. Running a Single Test File

To run one test file, use Jest directly from the backend folder.

Example:

```bash
cd backend
node --experimental-vm-modules node_modules/jest/bin/jest.js tests/appController.test.js --runInBand
```

You can replace `appController.test.js` with the test file you want to run.




