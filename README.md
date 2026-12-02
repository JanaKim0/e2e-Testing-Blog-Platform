# E2E Testing for Blog Platform

End-to-end tests for my Blog Platform project (Angular + Spring Boot). The tests open a real browser and click through the running app, without mocks. There are four scenarios: registering a new account, searching for a user and leaving a comment, trying to log in with an empty login field, and changing a password.

## How to run

You need Python 3.11+, Java 17+ and Node.js 20+. PostgreSQL is not needed, because the backend runs on the built-in H2 database.

1. Install the Blog Platform frontend dependencies (`npm install` in its frontend folder).
2. Create a virtual environment and install the test dependencies:

```bash
pip install -r requirements.txt
playwright install chromium
```

3. Run the tests:

```bash
pytest
```

pytest starts the backend and the frontend by itself, runs the tests and then stops both servers. You can also run a single test, watch the browser while it runs, or use Firefox or WebKit through command-line options.

## Architecture

The tests are written in Python with pytest and Playwright. I used the Page Object Model, so the code has three layers.

The tests in e2e/tests describe what the user does and don't contain any selectors. The page objects in e2e/pages have one class per page of the app and keep all the selectors. Where possible, fields are found by their label. conftest.py and app_runner.py prepare the environment: they start the servers, create test data and clean up after the run.

Test data is created through the REST API instead of clicking through the UI, and results are also checked through the API. There are no fixed waits (sleep), and each test gets its own browser context. The servers run on separate ports (18081 and 14300), and the database is reset before each run.

This was a self-study project. I used Claude (AI) as a helper for learning and debugging.
