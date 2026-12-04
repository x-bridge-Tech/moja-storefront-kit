# AGENTS.md — Build a storefront powered by Moja

Status: draft integration instructions, derived from moja-platform `develop` on 4 December 2026. Repository contracts inspected; deployed behavior and external access not certified. Obtain an approved API base URL, merchant store slug and approved payment arrangements from Moja before enabling writes.

## Mission
Build a merchant-branded customer-facing website or mobile app on Moja. You own presentation, navigation, local cart UI, accessibility and customer experience. Moja owns catalogue, stock, customer identity, order creation, pricing, discounts, fulfillment and payment state. Do not create a competing backend or require access to Moja's private repository. Never call internal Medusa, merchant admin, wallet or finance endpoints. Do not invent API methods or fields.

## Merchant setup (before building)
1. Ask whether the merchant already has a Moja account. If yes, obtain the actual storefront slug and confirm the public catalogue matches their business.
2. New merchants can register through the official Moja merchant mobile app or the agent onboarding flow described in [onboarding.openapi.yaml](onboarding.openapi.yaml) and [merchant onboarding](docs/merchant-onboarding.md). Do not confuse merchant signup with storefront customer signup.
3. Agent onboarding requires merchant consent and secure OTP input. Send the registration OTP, verify it and ask the merchant to open the second SMS from Moja to complete business registration and set their PIN directly on Moja's secure setup page. Never ask for their PIN or setup link in chat. The agent receives a restricted status token, not the registration proof. If secure OTP input is unavailable, use the mobile app.
4. Use the production onboarding API base `https://control.moja.usereli.tech/api`. Start polling the restricted status endpoint only after the merchant confirms successful submission of the hosted form. The 24-hour status window begins at registration submission, not provisioning completion. Continue bounded polling for `pending` or `in_progress`; only `completed` with a slug permits storefront verification. Stop on `failed`, expiry or persistent errors. Do not guess a slug, request merchant credentials, or invoke private provisioning APIs.
5. Direct the merchant to https://admin.moja.onl (confirm live routing) or the Moja merchant mobile app to add products, variants, prices and inventory, manage orders, configure delivery, and activate eligible payment methods. Moja website: https://moja.business. Successful registration alone does not activate live payments or waive billing/KYC requirements.
6. Verify the catalogue for the returned slug before building. Use local mocks for write-path tests unless the merchant explicitly authorizes a controlled real transaction. No sandbox is assumed.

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
