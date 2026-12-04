# Merchant onboarding

## Existing Moja merchant
Ask for the actual public storefront slug. Fetch the catalogue and check that the returned store name matches the merchant. Do not guess the slug from the business name.

## New merchant
Agent-led onboarding is the default for a new merchant. Start in the current conversation: ask for the mobile number and consent to send an SMS, then execute the API calls yourself. Do not redirect the merchant to moja.business, an app download or a login page before attempting this flow. Confirm your runtime supports HTTPS requests and protected OTP input before sending an SMS. Production onboarding API base: https://control.moja.usereli.tech/api. The hosted setup route at https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/setup returned HTTP 200 with no-store and no-referrer headers in maintainer verification on 2026-12-04. Full registration and provisioning are not yet live-certified.

1. Ask for the merchant's Tanzanian mobile number and explicit consent to send the SMS. With that consent, execute POST /v1/businesses/agent-onboarding/send with {"phoneNumber":"<merchant phone>"} (Tanzanian mobile numbers). Save the returned challengeId only for the session. An SMS is sent; never send unsolicited OTPs.
2. Ask the merchant to enter the six-digit code through a protected input. POST /v1/businesses/agent-onboarding/verify with challengeId and code. Keep the returned statusToken private and transient. Never retain the OTP.
3. Moja sends a second SMS with the secure setup link. Ask the merchant to open it on their own device, set their PIN and complete the business details. Do not ask for the link or its fragment. Do not call the registration submission endpoint on their behalf.
4. GET /v1/businesses/agent-onboarding/status with Authorization: Bearer <statusToken>. Start polling only after the merchant confirms successful submission of the hosted registration form. The 24-hour status window starts at registration submission, even if provisioning is still pending. A pending or in_progress status means provisioning is not finished; continue with bounded backoff. A 400 may mean the form has not been submitted or the token is invalid/expired. Stop on expiry, failure or persistent errors and direct the merchant to Moja support.
5. Only once status is completed and slug is present, fetch the public storefront catalogue. Confirm the merchant identity. If not accessible, check storefront settings with the merchant.

OTP challenge and setup proof are valid for ten minutes each; the resend interval is 60 seconds. Respect server rate limits. Request a new OTP only with merchant consent. The status credential is scoped to onboarding and is not a merchant login token.

Only if HTTPS execution or protected OTP input is unavailable, explain the specific limitation and offer a compatible agent/runtime or the official merchant mobile app as a fallback. Do not treat the fallback as the default. Do not enter PINs, OTPs or setup links into ordinary chat, logs, repositories or persistent memory.

## Manage the business
Merchant admin: https://admin.moja.onl (production routing not yet independently verified). Website: https://moja.business. Use the merchant admin or official merchant mobile app to manage products, inventory, prices, collections, orders, delivery and payment settings. Do not build a second commerce administration system. Confirm the applicable plan, payment activation and KYC in Moja.

The source-derived contract has not yet passed live onboarding acceptance testing. No dedicated sandbox is assumed.
