# Local setup

1. Install Node compatible with the lockfile and Docker, then run `npm ci`.
2. Copy `.env.example` to `.env`; fill the actual variable names consumed by the server. Provide a PostgreSQL connection, an independent long random auth secret, Google OAuth credentials, Stripe **test** credentials and the configured AI provider credentials. Never prefix server secrets with `VITE_`.
3. Start the `postgres` and `nlp` Compose services. Use a new Compose project name if you need an isolated database volume. Run the project’s database migrations against that database.
4. Set `APP_ORIGIN` to the exact frontend origin. Register that origin and `/auth/callback/google` in the Google Web OAuth client. `localhost` and `127.0.0.1` are different callback addresses.
5. Keep the Vite `/api`, `/auth` and `/socket.io` proxies pointed at the chosen API port. Ensure the NLP service URL uses the host/container address appropriate to where the API runs.
6. For Stripe testing, forward local webhook events to `/api/stripe/webhook` and configure the resulting webhook signing secret on the server. A checkout redirect alone does not prove the subscription database was updated. Never use a real card for a demonstration.
7. Sign in through Google in your own browser, then verify subscription state and one complete document loop. Use a synthetic or anonymized working copy of a document, not a private coursework paper in a public screenshot.

The local portfolio capture assigns Paper to `http://localhost:5173` because that callback is already registered; API 3102, NLP 8081, PostgreSQL 5432. The personal website uses 5175 during capture. Those are local choices, not hardcoded production requirements.
