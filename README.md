# Your storefront. Powered by Moja.

Build a custom online store using Moja Commerce for catalogue, inventory, checkout, payments and orders. No access to the private platform repository is required.

Start with [AGENTS.md](AGENTS.md), the [storefront API contract](openapi.yaml) and [merchant onboarding contract](onboarding.openapi.yaml).

## Build with an AI agent

> Build an e-commerce website for my business using Moja Commerce. Follow https://github.com/x-bridge-Tech/moja-storefront-kit and help me connect my existing Moja account or register a new one.

Manage products, stock, pricing and orders in [Moja Admin](https://admin.moja.onl) or the Moja merchant mobile app. Learn more at https://moja.business.

## Release status

Initial source-derived developer preview. Production endpoint routing, merchant admin URL and end-to-end live registration/checkout have not been independently verified for this publication. The reference web client uses https://control.usereli.tech; Control also defines an /api global prefix. Confirm the externally routed base before use. No sandbox is required; use mocks for writes unless explicitly authorized.

Onboarding contract reviewed against platform main commit 045e2629179a887f89618f7a7a21ede58bea36c2 (2026-12-04). Storefront baseline reviewed against 04cd2c7142def5c41659501b1cf3d4215758a701. No private credentials or platform source included.
