# Local OAuth and Stripe

Configure your own Google Web OAuth client with the exact frontend origin and `/auth/callback/google`. A client registered for `localhost:5173` will not accept a callback on 5175 or `127.0.0.1`. Enter Google credentials in your normal browser; don't disable provider security checks to accommodate automation.

Use only Stripe sandbox/test credentials, a matching recurring Price and a local webhook listener forwarding to `/api/stripe/webhook`. Supply the listener's signing secret to the API process. Keep secrets out of screenshots, command history, frontend variables and Git.

Complete test checkout with Stripe's published test card, then verify the signed webhook and application entitlement. Test cancel-at-period-end and resume, and confirm an unsubscribed session cannot access document APIs. A success URL alone is insufficient.

Production credentials, billing policy and deployment are separate operational work. This distribution intentionally includes no inherited classroom deployment workflow.
