# Set up your Moja business

Merchant registration and catalogue management are self-service. The AI agent's role is to build and integrate your customer-facing e-commerce website.

## 1. Register
Open [Moja business registration](https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/setup) and follow the instructions. Enter your mobile number and verification code on the Moja page, then open the secure link sent by SMS, enter your business details and choose your PIN. Allow provisioning to complete. If you already have a Moja account, skip registration.

## 2. Prepare your catalogue
Sign in to [Moja Admin](https://admin.moja.onl) and add your products, variants, images, prices and stock. If you run a brand store, your agent can import them for you instead (see "Brand stores" below). Configure delivery and activate payment methods as appropriate. Manage orders and inventory in Moja, not in your custom website. Billing, KYC and payment activation are separate from registration.

## 3. Connect your storefront
Provide your AI agent the public storefront slug or the public Moja storefront URL. If you cannot locate it, contact Moja support. The agent verifies the store name and retrieves your catalogue using the [public storefront API](../openapi.yaml), then builds your website using [AGENTS.md](../AGENTS.md). A new catalogue may be empty until you add products.

Never share your Moja PIN, OTP, private SMS link or merchant login token with the agent. The agent does not initiate merchant registration or need any merchant credentials.

## Brand stores: let an agent set up your store
If you sell a brand through dealers, an agency's agent can set up your store from your price list, photos and dealer list.

1. The agent sends a request to connect to your store. You get a code by SMS (in Tanzania) and a link.
2. Open the link in Moja Admin or the Moja app. Check that the code matches. Choose what the agent may do: products, dealers, store settings, and, only if you want, reading purchase requests (this shows your shoppers' names and phone numbers). The agent can never reach payments, payouts, wallets or refunds.
3. The agent sets up markets, photos, products, dealers and the checkout mode. Ask it to show you each preview before it applies.
4. See every change in the agent audit log in Moja Admin. Revoke the key there at any time; it stops working at once. A key ends after 90 days.
5. The Meta Conversions API setting stays with you: only you can turn it on.

Full steps for the agent: [AGENTS.md, "Set up a brand store"](../AGENTS.md#set-up-a-brand-store).

The registration page has been verified reachable by the maintainer. Admin routing and end-to-end storefront checkout remain subject to live verification. For more information, visit https://moja.business.
