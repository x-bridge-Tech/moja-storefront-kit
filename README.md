# Your storefront. Powered by Moja.

Build a custom e-commerce website with Moja Commerce as your backend. Moja manages your catalogue, stock, orders, checkout and payments. Your website handles the customer experience.

## Getting started

1. **Register your business:** [Create a Moja account](https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/setup). Complete registration and phone verification directly on Moja's secure page. Existing merchants can skip this step.
2. **Add your products:** Sign in to [Moja Admin](https://admin.moja.onl) to manage products, images, variants, prices, inventory, delivery and payment settings. A brand store can have its agent import them instead (see below).
3. **Connect your storefront:** Give your AI coding agent your public Moja storefront slug or public storefront URL, then use [AGENTS.md](AGENTS.md) and the [Storefront API reference](openapi.yaml) to build your store.

Your agent does not register your business. It changes your products, dealers and settings only with an agent key that you approve. Never share your merchant PIN, OTP or login credentials with it.

## Build with an AI agent

> Build a custom e-commerce website for my business using Moja Commerce as the backend. Follow https://github.com/x-bridge-Tech/moja-storefront-kit. If I haven't registered, direct me to the Moja registration page. I'll add my products in Moja Admin and provide my public storefront slug for integration.

## Set up a brand store with an agent

A brand store sells your brand online and sends shoppers to your nearest dealers. An agency's AI agent can set it up from your price list, photos and dealer list, without the admin panel:

1. The agent asks to connect. You get a code (by SMS in Tanzania) and approve it in Moja Admin or the Moja app. You choose what it may do. It can never touch payments, payouts, wallets or refunds.
2. The agent adds Moja's MCP server to its tools:

   ```bash
   claude mcp add --transport http moja-brand-store \
     https://control.moja.usereli.tech/api/v1/agent/mcp \
     --header "Authorization: Bearer $MOJA_AGENT_KEY"
   ```

3. It adds your markets, uploads photos, previews then imports your products and dealers, and sets the checkout mode. It shows you each preview before it applies.

You see every change in your agent audit log and can revoke the key at once. Full steps: [AGENTS.md, "Set up a brand store"](AGENTS.md#set-up-a-brand-store).

> Set up a brand store for my brand on Moja. Follow the "Set up a brand store" section of https://github.com/x-bridge-Tech/moja-storefront-kit/blob/main/AGENTS.md. My store slug is <slug>. Here are my price list, photos and dealer list.

## Documentation

- [Agent integration instructions](AGENTS.md)
- [Storefront API reference (OpenAPI)](openapi.yaml)
- [Merchant setup](docs/merchant-onboarding.md)

Learn more at https://moja.business.

## Verification

The registration URL above is the existing Moja-hosted registration page (HTTP 200 verified by the maintainer on 4 December 2026). The storefront API reference is source-derived; live storefront routing, merchant admin access and checkout must be verified before launch. Do not execute live orders or payments without authorization.
