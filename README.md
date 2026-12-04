# Your storefront. Powered by Moja.

Build a custom e-commerce website with Moja Commerce as your backend. Moja manages your catalogue, stock, orders, checkout and payments. Your website handles the customer experience.

## Getting started

1. **Register your business:** [Create a Moja account](https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/setup). Complete registration and phone verification directly on Moja's secure page. Existing merchants can skip this step.
2. **Add your products:** Sign in to [Moja Admin](https://admin.moja.onl) to manage products, images, variants, prices, inventory, delivery and payment settings.
3. **Connect your storefront:** Give your AI coding agent your public Moja storefront slug or public storefront URL, then use [AGENTS.md](AGENTS.md) and the [Storefront API reference](openapi.yaml) to build your store.

Your agent does not register your business or manage your products. Never share your merchant PIN, OTP or login credentials with it.

## Build with an AI agent

> Build a custom e-commerce website for my business using Moja Commerce as the backend. Follow https://github.com/x-bridge-Tech/moja-storefront-kit. If I haven't registered, direct me to the Moja registration page. I'll add my products in Moja Admin and provide my public storefront slug for integration.

## Documentation

- [Agent integration instructions](AGENTS.md)
- [Storefront API reference (OpenAPI)](openapi.yaml)
- [Merchant setup](docs/merchant-onboarding.md)

Learn more at https://moja.business.

## Verification

The registration URL above is the existing Moja-hosted registration page (HTTP 200 verified by the maintainer on 4 December 2026). The storefront API reference is source-derived; live storefront routing, merchant admin access and checkout must be verified before launch. Do not execute live orders or payments without authorization.
