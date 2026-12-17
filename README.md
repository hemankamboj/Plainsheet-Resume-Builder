# Plainsheet
Resume builder using [RenderCV](https://github.com/rendercv/rendercv) (MIT) for PDFs.

## Run locally (Python 3.12+)
    python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    cp .env.example .env      # fill in values
    flask run

## Environment variables
- SECRET_KEY: required. `python -c "import secrets;print(secrets.token_hex(32))"`
- BASE_URL: public address, no trailing slash
- DB_PATH: SQLite file
- COOKIE_SECURE: 1 when served over HTTPS
- ANTHROPIC_API_KEY, AI_MODEL: for AI editing
- STRIPE_SECRET_KEY, STRIPE_PRICE_ID, STRIPE_WEBHOOK_SECRET: test-mode values

## Stripe (test mode)
1. Create a product with a recurring price; copy its price ID.
2. Run `stripe listen --forward-to localhost:5000/webhook` and copy the signing secret.
3. Click Upgrade and pay with card 4242 4242 4242 4242, any future date and CVC.

## Deploy (any Docker host, e.g. Render, Railway, Fly.io)
1. Push to GitHub and create a web service from the Dockerfile.
2. Attach a persistent disk at /data and set DB_PATH=/data/app.db.
3. Set the variables above, with BASE_URL as your HTTPS address and COOKIE_SECURE=1.
4. Add a Stripe webhook to BASE_URL/webhook for checkout.session.completed, customer.subscription.updated and customer.subscription.deleted.

## Before charging real money
Add password reset, login and AI rate limits, a cancel-subscription link (Stripe customer portal), account deletion, and privacy and terms pages.
# Plainsheet-Resume-Builder
Resume Builder using Python Flask
