# Set up your Moja business

Merchant registration and catalogue management are self-service. The AI agent's role is to build and integrate your customer-facing e-commerce website.

## 1. Register
Open [Moja business registration](https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/setup) and follow the instructions. Enter your mobile number and verification code on the Moja page, then open the secure link sent by SMS, enter your business details and choose your PIN. Allow provisioning to complete. If you already have a Moja account, skip registration.

## 2. Prepare your catalogue
Sign in to [Moja Admin](https://admin.moja.onl) and add your products, variants, images, prices and stock. Configure delivery and activate payment methods as appropriate. Manage orders and inventory in Moja, not in your custom website. Billing, KYC and payment activation are separate from registration.

## 3. Connect your storefront
Provide your AI agent the public storefront slug or the public Moja storefront URL. If you cannot locate it, contact Moja support. The agent verifies the store name and retrieves your catalogue using the [public storefront API](../openapi.yaml), then builds your website using [AGENTS.md](../AGENTS.md). A new catalogue may be empty until you add products.

Never share your Moja PIN, OTP, private SMS link or merchant login token with the agent. The agent does not initiate merchant registration or need any merchant credentials.

The registration page has been verified reachable by the maintainer. Admin routing and end-to-end storefront checkout remain subject to live verification. For more information, visit https://moja.business.
