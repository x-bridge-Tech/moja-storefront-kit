# AGENTS.md — Build a storefront powered by Moja

Status: draft integration instructions, derived from moja-platform `develop` on 4 December 2026. Repository contracts inspected; deployed behavior and external access not certified. The onboarding API base is already configured below. For new merchants, discover the slug through onboarding; do not require one in advance. Obtain consent before SMS or other live writes. Payment activation is separate from registration.

## Mission
Build a merchant-branded customer-facing website or mobile app on Moja. You own presentation, navigation, local cart UI, accessibility and customer experience. Moja owns catalogue, stock, customer identity, order creation, pricing, discounts, fulfillment and payment state. Do not create a competing backend or require access to Moja's private repository. Never call internal Medusa, merchant admin, wallet or finance endpoints. Do not invent API methods or fields.

## Start here: agent-led merchant onboarding (mandatory default)

If the user says they do not have a Moja account, **start onboarding in this conversation**, before building the storefront. Do not send them to moja.business, the admin login, an app download or a generic signup page as the first step. Do not ask for an existing slug, API key, payment arrangement or technical configuration. The website is informational, not a prerequisite.

For an existing merchant, ask for their storefront slug and verify the public catalogue. For a new merchant, follow the sequence below using your HTTP execution capability. Do not merely print instructions or curl commands for the merchant to run.

1. Ask for their Tanzanian mobile number and consent to send a real Moja registration SMS. Example: "I can set up your Moja account right here. What mobile number should I use, and may I send you a verification code?"
2. Check that protected OTP input and outbound HTTPS requests are supported before sending. With consent, POST https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/send with JSON {"phoneNumber":"<merchant phone>"}. Save challengeId transiently. Do not send an OTP to an example number.
3. Prompt for the six-digit OTP through protected input (never ordinary chat). POST https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/verify with JSON {"challengeId":"<challengeId>","code":"<protected OTP>"}. Retain only the returned statusToken for the session; never expose it. Do not log or retain the OTP.
4. Tell the merchant: "Moja has sent you a second SMS. Open that link, enter your business details and set your PIN privately. Tell me when you've submitted the form." The merchant, not the agent, submits registration. Never request the PIN, setup link or its fragment. Do not open the private setup link on the merchant's behalf.
5. Only after the merchant confirms successful submission, GET https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/status with Authorization: Bearer <statusToken>. The status window begins at registration submission and lasts 24 hours. Poll with bounded backoff for pending/in_progress. Stop on failed, expiry or persistent errors. Only completed with a slug permits storefront verification.
6. Verify the returned slug using the public storefront catalogue, then build the storefront. An empty catalogue is normal for a new business. After registration, explain how to add products and manage inventory/orders using https://admin.moja.onl (confirm routing) or the official merchant app. Billing, KYC and live payment activation are separate.

**Fallback only:** If your runtime cannot make HTTPS requests or cannot collect an OTP without exposing it to chat transcripts/logs, explain that specific limitation. Offer another agent/runtime with protected input, or the official Moja merchant app as an alternative. Do not claim the onboarding API is unavailable solely because you lack tools. Do not silently redirect to moja.business. Never bypass protected credential entry or use private provisioning APIs.

The onboarding contract is [onboarding.openapi.yaml](onboarding.openapi.yaml); detailed steps are in [merchant onboarding](docs/merchant-onboarding.md). Hosted setup reachability was confirmed; the complete live flow remains subject to acceptance testing. This preview status is not a reason to skip the supported flow when the user authorizes it. Use mocks for unapproved write tests and never initiate real payments without separate consent.

## Configuration
Use environment configuration for `MOJA_API_BASE_URL` and `MOJA_STORE_SLUG`. For storefront requests only (production routing not yet independently verified), the web reference client defaults to `https://control.usereli.tech`; its paths start `/v1/public/store/{slug}`. The mobile client uses a base including `/api`; confirm the correct externally supported base with Moja rather than adding or stripping `/api` by guesswork. URL-encode path segments. Use JSON request bodies and `Content-Type: application/json` only when sending a body. Control enforces an origin allowlist; use a same-origin server proxy for external web storefronts unless the origin is confirmed allowed. Public catalogue calls require no customer token; customer profile/order-history calls require `Authorization: Bearer <customer token>`. No merchant credentials belong in the client.

## Catalogue and merchandising
All endpoint suffixes below are relative to `/v1/public/store/{slug}`.

| Method | Suffix | Response / parameters |
|---|---|---|
| GET | empty | `{store, products, total}`; query `page`, `limit`, `q`, `category`, `sort` (`newest`, `price_asc`, `price_desc`) |
| GET | `/products/{handle}` | `{product, store}` |
| GET | `/categories` | `{categories}`; hierarchy via `parentCategoryId`, `children` |
| GET | `/collections` | `{collections}`; marketing groups distinct from categories |
| GET | `/collections/{handle}` | `{collection, products, total, availableCategories?}`; `category`, `sort` |
| GET | `/home-collections?placement=tile` | `{collections}`; editorial tiles, no products |
| GET | `/home-collections?placement=row` | `{collections}`; labeled product rows |
| GET | `/home-row-categories` | `{collections}`; category-based product rows |

Product fields include `id`, `title`, `subtitle?`, `description?`, `thumbnail?`, `handle?`, `status`, `images?`, `imageColors?`, `categories?`, `options?`, `variants`. Variants include `id`, `title`, `calculated_price?.calculated_amount`, `prices?` (`amount`, `currency_code`), `inventory_quantity?`, `options?`. Resolve the exact variant for the selected option combination; send variant IDs, not product IDs. Missing inventory is not proof of availability. Do not fabricate prices or product media. Use the currency provided by Moja; never silently substitute another currency. Store fields include `businessName`, `slug`, `logoUrl`, `theme`, `collectionMetadata`, `storefrontBanners`, `baseCurrency`, `deliverySettings`, `openingHours`, `isCurrentlyOpen`, `acceptsOrdersWhenClosed?`, `paymentOptions?`, `whatsappContactNumber?`. Raw theme may be partial; apply safe defaults. Respect merchant-configured storefront content where relevant; custom design is allowed. Cache public catalogue only (reference TTL 60 seconds); distinguish unavailable API from empty catalogue. Do not cache customer, payment or order tracking responses in shared caches.

## Cart, quotes and discounts
Maintain a local cart scoped to store slug. Validate positive integer quantities; treat stock and displayed prices as provisional until server validation. Do not send client-computed total as an authoritative amount.

`POST /quote` body: `{items:[{variantId,quantity}],deliveryMode,deliveryLat?,deliveryLng?}`. Response: `{subtotal,deliveryCost,total,currency,missingVariantIds?,deliveryAvailable?,deliveryUnavailableReason?}`. Delivery modes: `bolt`, `manual`, `pickup`, `none`. Use only enabled options from store settings. Bolt may return `out_of_zone` or `bolt_unreachable`; block unavailable Bolt checkout and allow alternatives if enabled. Debounce quote updates (reference: 250–400 ms). Respect closed-store policy and `acceptsOrdersWhenClosed`.

`POST /preview-discount` body: `{items:[{variantId,quantity}],promoCode}`. Response: `{valid,discount,currency,message?}`. Preview is not authoritative application; include promoCode in checkout. Do not assume quote includes the promo (quote request has no promoCode field).

Money: storefront prepared cart totals are Medusa-native face value (TZS 1000 = 1000); the reference storefront formats catalogue amounts directly. Do not apply the internal financial API's ×100 convention to these fields. Verify all money fields against the approved contract/fixtures before release, particularly order history and delivery amounts. Display TZS without decimal places, with currency code.

## Checkout and payment
Use server-returned `paymentOptions.canPayMobileMoney`, `canPayCard`, `canPayOnDelivery` and `reasons`. `canPayNow` is deprecated. If capabilities are missing, do not assume payment rails are available; consult Moja or verified fallback behavior.

Common checkout body:
```json
{"customerName":"Test Customer","customerPhone":"<approved test phone>","deliveryMode":"pickup","items":[{"variantId":"<real test variant id>","quantity":1}]}
```
Optional fields: `customerEmail`, `deliveryAddress`, `deliveryLat`, `deliveryLng`, `promoCode`. Validate delivery details by mode. Keep contact phone separate from payer phone. Use canonical values, not legacy `delivery` or `pay_now` aliases.

### Payment first (when enabled)
1. `POST /prepare-checkout` with common body, no paymentMode. Successful raw response includes `cartId`, `cartTotal`, `currency`. Show authoritative total before collecting payment consent.
2. `POST /initiate-cart-payment` with `{cartId,phone,paymentMethod}` where paymentMethod is `mobile_money` or `card`. Raw success includes `attemptId` and optional `redirectUrl`. Redirect only to approved hosted payment destinations; never collect card PAN/CVV yourself.
3. `GET /payment-attempts/{attemptId}` (no-store). Response includes `status` (`PENDING`, `SUCCESS`, `FAILED`), `attemptId`, optional `captureStatus`, optional `orderId`. For cart-bound success wait for orderId before displaying completed order. Persist attempt reference securely across redirects/reloads, poll with bounded backoff, and handle unresolved payment without charging again.
4. `GET /orders/{orderId}` for confirmation and tracking.

The prepare endpoint is feature-gated. Fall back to order-first only on `pre_order_payment_disabled` or `pre_order_payment_not_allowlisted` and before any payment attempt, not on ambiguous network errors. The current web wrapper adds an `ok` discriminator locally; do not assume raw server responses contain it. Pending attempts against the same cart are deduplicated according to controller/client comments; do not infer blanket idempotency for order creation or all retries. Prevent double submissions, and require explicit confirmation before a new charge. Do not mark paid from redirect, timeout or client state alone.

### Order first
`POST /orders` with common body plus `paymentMode` (`mobile_money`, `card`, `pay_on_delivery`). Response includes `orderId`, `displayId`, optional `trackingUrl`, `paymentLinkUrl`. Follow the returned payment link or approved payment path when needed. `POST /orders/{orderId}/pay-now` with `{phone?}` initiates mobile-money payment for an existing order and returns `attemptId`; poll status. Never automatically initiate a second payment after a link or attempt is returned. Pay-on-delivery is not paid at order placement.

## Customer identity
All suffixes relative to store namespace; auth routes use POST.

| Suffix | Body |
|---|---|
| `/auth/phone-register/send-otp` | `{phone}` |
| `/auth/phone-register/verify-and-create` | `{phone,otp,password,first_name,last_name?,email?}` |
| `/auth/phone-login` | `{phone,password}` |
| `/auth/email-register` | `{email,password,first_name,last_name?}` |
| `/auth/email-login` | `{email,password}` |
| `/auth/phone-reset-password/send-otp` | `{phone}` |
| `/auth/phone-reset-password/verify-and-reset` | `{phone,otp,password}` |

Phone PIN is sent as `password`; successful registration/login returns `{token}` in the reference client. Use secure per-store token storage (server-side HttpOnly secure cookies for web where applicable; OS secure storage for native). Never log PINs, OTPs or tokens. Do not require email for phone registration. Implement rate-limited UI, logout, session expiry and error states. `GET /customers/me` returns `{customer}`; `POST /customers/me` updates `{first_name,last_name}`; do not send email for profile updates. `GET /customers/me/orders?limit=20&offset=0` returns `{orders,...}`. These three requests require customer Bearer token. Guest orders may not automatically appear in a registered customer's history; verify linking behavior instead of promising it.

## Tracking
`GET /orders/{orderId}` returns `orderId`, `displayId`, `status`, `fulfillmentStatus`, `items`, `total`, `currency`, `delivery`, `payment`. `payment.status` is `pending` or `paid`. Delivery may include Bolt `step`, `etaMinutes`, `trackingUrl`, driver/car info. Show canonical steps where returned; never invent ETAs. Protect order identifiers and personal data; do not index tracking pages, log responses, or expose one customer's orders to another. The current controller exposes tracking by slug and order ID without customer auth; Moja must review authorization/capability-token controls before approving external integrations. Do not use legacy unscoped tracking.

## Implementation and verification
Use a typed API adapter, a merchant configuration layer, and a checkout state machine. Separate HTTP errors from network failures; use structured `code`, `message`, `details` where returned; do not string-match errors to infer payment success. Handle unavailable variants, invalid promo, disabled payment methods, closed store, expired sessions, delayed payment, redirect return, and failed delivery quotes. Sanitize merchant content and validate links. Build accessible, responsive UI with loading, empty and error states. Use mocked writes during development; do not send real OTPs, create production orders or initiate real payments during agent development. Test cross-store isolation, auth expiry, duplicate taps, interrupted payment, stale inventory, totals, and tracking privacy. Report blocked capabilities; do not invent a workaround using internal APIs.

## Before production (Moja owner sign-off)
Confirm supported base URL, CORS/allowed origins or server proxy, API schema and version policy, merchant authorization for any real transactions, rate limits and abuse controls, order/payment attempt authorization, retry/idempotency guarantees, redirect policy, data protection, and cache rules. Do not enable real writes until the merchant approves controlled end-to-end verification. This file is not evidence of a public API SLA or third-party access approval.

## Internal source provenance (for Moja maintainers; remove private links from public edition if desired)
- `control/src/businesses/controllers/public-store.controller.ts` — routes and DTOs
- `checkout-app/src/lib/publicStore.ts` — request/response handling, cache, checkout fallback
- `checkout-app/src/lib/publicStore.types.ts` — wire types
- `checkout-app/src/lib/data/customer.ts`, `data/orders.ts`, `format.ts` — auth, order history, money formatting
- `store-app/README.md`, `AGENTS.md` — app boundary and contract drift process
- Repository: (private implementation reference omitted)

Maintain this document alongside a reviewed OpenAPI schema, fixtures and contract tests. Do not treat stale README instructions as current architecture.
