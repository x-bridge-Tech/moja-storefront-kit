# Your storefront. Powered by Moja.

Build a custom online store using Moja Commerce for catalogue, inventory, checkout, payments and orders. No access to the private platform repository is required.

Start with [AGENTS.md](AGENTS.md), the [storefront API contract](openapi.yaml) and [merchant onboarding contract](onboarding.openapi.yaml).

## Build with an AI agent — no account required

> Build an e-commerce website for my business using Moja Commerce. Follow https://github.com/x-bridge-Tech/moja-storefront-kit and help me connect my existing Moja account or register a new one.

Your agent should ask for your mobile number and permission to send a verification SMS, initiate onboarding using the production API, and stay with you until your storefront is connected. You only leave the conversation to complete the secure form sent by SMS; your PIN stays with you. No prior visit to Moja's website or app installation is required when the agent supports secure OTP input and HTTP requests.

After registration, manage products, stock, pricing and orders in [Moja Admin](https://admin.moja.onl) or the Moja merchant mobile app. Learn more at https://moja.business.

## Release status

Initial source-derived developer preview. Production onboarding API: https://control.moja.usereli.tech/api. The hosted setup route at https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/setup was verified HTTP 200 with no-store and no-referrer headers on 2026-12-04 (maintainer feedback). Storefront API routing, merchant admin access and end-to-end registration/checkout remain unverified. For storefront calls, confirm the externally routed base before use. No sandbox is required; use mocks for writes unless explicitly authorized.

Onboarding contract reviewed against platform main commit 045e2629179a887f89618f7a7a21ede58bea36c2 (2026-12-04). Storefront baseline reviewed against 04cd2c7142def5c41659501b1cf3d4215758a701. No private credentials or platform source included.
