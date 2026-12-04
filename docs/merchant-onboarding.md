# Merchant onboarding

## Existing Moja merchant
Ask for the actual public storefront slug. Fetch the catalogue and check that the returned store name matches the merchant. Do not guess the slug from the business name.

## New merchant
Use the official Moja merchant app, or the agent-facing flow below if secure OTP entry is available. Confirm the API base first; see the server candidates in onboarding.openapi.yaml.

1. With the merchant's consent, POST /v1/businesses/agent-onboarding/send with {"phoneNumber":"<merchant phone>"} (Tanzanian mobile numbers). Save the returned challengeId only for the session. An SMS is sent; never send unsolicited OTPs.
2. Ask the merchant to enter the six-digit code through a protected input. POST /v1/businesses/agent-onboarding/verify with challengeId and code. Keep the returned statusToken private and transient. Never retain the OTP.
3. Moja sends a second SMS with the secure setup link. Ask the merchant to open it on their own device, set their PIN and complete the business details. Do not ask for the link or its fragment. Do not call the registration submission endpoint on their behalf.
4. GET /v1/businesses/agent-onboarding/status with Authorization: Bearer <statusToken>. Poll with bounded backoff only while the merchant is completing registration/provisioning. A 400 may mean registration has not been completed or the token is invalid. Stop on expiry, failure or persistent errors and direct the merchant to Moja support.
5. Once status is completed and slug is present, fetch the public storefront catalogue. Confirm the merchant identity. If not accessible, check storefront settings with the merchant.

OTP challenge and setup proof are valid for ten minutes each; the resend interval is 60 seconds. Respect server rate limits. Request a new OTP only with merchant consent. The status credential is scoped to onboarding and is not a merchant login token.

If secure OTP input is unavailable, use the mobile app instead. Do not enter PINs, OTPs or setup links into ordinary chat, logs, repositories or persistent memory.

## Manage the business
Merchant admin: https://admin.moja.onl (production routing not yet independently verified). Website: https://moja.business. Use the merchant admin or official merchant mobile app to manage products, inventory, prices, collections, orders, delivery and payment settings. Do not build a second commerce administration system. Confirm the applicable plan, payment activation and KYC in Moja.

The source-derived contract has not yet passed live onboarding acceptance testing. No dedicated sandbox is assumed.
