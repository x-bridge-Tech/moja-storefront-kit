# AGENTS.md — Build a storefront powered by Moja

Status: source-derived storefront integration documentation, reviewed 4 December 2026; "Set up a brand store" added 6 December 2026 from the as-built Moja control code. Merchant registration is self-service through Moja. This repository documents customer-facing storefront integration and, with an agent key the store owner approves, brand store set-up. Live storefront routing and end-to-end checkout remain subject to verification. Obtain merchant authorization before live writes.

## Mission
Build a merchant-branded customer-facing website or mobile app on Moja. You own presentation, navigation, local cart UI, accessibility and customer experience. Moja owns catalogue, stock, customer identity, order creation, pricing, discounts, fulfillment and payment state. Do not create a competing backend or require access to Moja's private repository. Never call internal Medusa, merchant admin, wallet or finance endpoints. The only merchant routes you may call are the brand store routes in "Set up a brand store" below, with an agent key the owner approved. Do not invent API methods or fields.

## Merchant prerequisites (self-service, not agent onboarding)

1. If the merchant does not have a Moja account, direct them to [Register your business](https://control.moja.usereli.tech/api/v1/businesses/agent-onboarding/setup). They complete phone verification, follow the SMS setup link, set their PIN and register directly with Moja. Wait for them to confirm registration and provisioning are complete before connecting a live store.
2. Products: a brand store can have its agent import them (see "Set up a brand store"). Otherwise direct the merchant to [Moja Admin](https://admin.moja.onl) to sign in, create their products and variants, upload images, set prices and inventory, and configure delivery and eligible payment methods. The merchant handles these operations independently. Billing, KYC and payment activation remain subject to Moja's requirements.
3. Ask the merchant for their public storefront slug (or their public Moja storefront URL, from which the slug can be identified). Verify the catalogue and store name using the public storefront API. Never guess a slug from a business name. If the merchant cannot locate the slug, ask them to obtain it from Moja support.
4. Build the custom storefront using the API contract in [openapi.yaml](openapi.yaml). An empty catalogue is valid; display an empty state until the merchant adds products. Do not create a separate product database or administrative dashboard.

Do not call merchant onboarding APIs, request merchant phone verification codes, collect PINs, initiate registration SMS, poll registration status, or handle merchant credentials. Account registration takes place entirely on Moja's hosted page. Customer registration within the finished storefront is a separate API capability described below.

## Set up a brand store

A brand store sells one brand's products and sends shoppers to nearby dealers ("where to buy"). An agency's agent can set it up end to end: markets, product photos, products and prices, dealers, checkout mode and a theme. Nobody needs the admin panel. The owner approves the agent once and can revoke it at any time.

### What the agent key can and cannot do

| Scope | Lets you |
|---|---|
| `catalogue:write` | Upload photos, import products and prices, list products |
| `dealers:write` | Import and change dealers and what each one stocks |
| `store:settings` | Change store settings, theme and markets |
| `requests:read` | Read purchase requests, with shoppers' names and phone numbers. Only when the owner ticks it. Every read is in the owner's audit log |

No scope reaches payments, payouts, wallets, refunds, orders or customers. The key never changes a purchase request. Only the owner can change the Meta Conversions API setting: the store answers `403 agent_field_forbidden`.

Every change you make is in the owner's audit log with your agent name. Treat the key as a password: keep it in a secret store, never in a repository, a chat or a log.

### Base URL

Use `MOJA_API_BASE_URL` with the `/api` prefix, for example `https://control.moja.usereli.tech/api` in production. On staging, ask Moja for the staging host; staging issues `mak_test_` keys and refuses `mak_live_` keys (and the reverse in production).

### Step 1. Connect and get the owner's approval

This runs before you have a key, so it is plain HTTP, not an MCP tool.

1. Ask the owner for the store slug. Never guess it.
2. Ask for the scopes you need. Ask for `requests:read` only if the owner wants you to read requests.

```bash
curl -s -X POST "$MOJA_API_BASE_URL/v1/agent-connect/requests" \
  -H 'Content-Type: application/json' \
  -d '{"storeSlug":"nuru-mobile","agentName":"Claude (Kijani Digital)","agencyName":"Kijani Digital",
       "scopes":["catalogue:write","dealers:write","store:settings"]}'
```

3. The answer has `userCode` (for example `BCDF-GHJK`), `approveUrl`, `requestId`, `pollSecret` and `pollIntervalSeconds`. Show the owner the `approveUrl` and the code. In Tanzania the owner also gets an SMS with the code. The owner approves in Moja Admin or the Moja app and may untick scopes.
4. Poll every `pollIntervalSeconds` seconds:

```bash
curl -s -X POST "$MOJA_API_BASE_URL/v1/agent-connect/token" \
  -H 'Content-Type: application/json' \
  -d '{"requestId":"<requestId>","pollSecret":"<pollSecret>"}'
```

5. While waiting you get `{"status":"pending"}`. After approval you get `{"status":"approved","key":"mak_live_...", "scopes":[...], "expiresAt":"..."}` **once**. Save the key as a secret at once. Errors: `403 connect_request_denied`, `410 connect_request_expired` (after 15 minutes: start again), `410 connect_request_claimed`.
6. The key works for 90 days. To renew, connect again.

### Step 2. Add the Moja MCP server

The MCP server is at `$MOJA_API_BASE_URL/v1/agent/mcp` (Streamable HTTP). It takes the key as a bearer header. For Claude Code:

```bash
claude mcp add --transport http moja-brand-store \
  https://control.moja.usereli.tech/api/v1/agent/mcp \
  --header "Authorization: Bearer $MOJA_AGENT_KEY"
```

Or in `.mcp.json` (the key comes from the environment, not the file):

```json
{
  "mcpServers": {
    "moja-brand-store": {
      "type": "http",
      "url": "https://control.moja.usereli.tech/api/v1/agent/mcp",
      "headers": { "Authorization": "Bearer ${MOJA_AGENT_KEY}" }
    }
  }
}
```

Send one message per request: the server refuses JSON-RPC batches. Every tool calls the REST route in [openapi.yaml](openapi.yaml) (tag "Brand store agent") with your key. You may call those routes directly instead; the rules are the same. Tool errors carry the REST error `code` (for example `agent_scope_missing`: ask the owner to approve a new key with that scope).

### Step 3. Check the store

Call `get_store`. It shows the store name, slug, your scopes, the key's expiry, the markets and the settings. Confirm the store name with the owner before you change anything.

### Step 4. Add markets

A market is a country with one currency. The first market already exists (the store's country). Add others with `set_market`, for example `{"countryCode":"KE","currency":"KES"}`. The currency must be the country's currency and cannot change later. Switch a market off with `active: false`; there is no delete. Pay now works only in TZS today; in other markets shoppers use dealers.

### Step 5. Upload photos

Call `upload_image` once per photo with a `fileName` and either `base64` (at most 5 MB) or `url` (a public https address; Moja downloads it, at most 10 MB). JPEG, PNG or WebP only. Product rows then name photos by `fileName`. A photo named after a SKU (`A15.jpg`, `A15-2.jpg`) is matched to a row with that SKU and no `images`.

### Step 6. Import products: preview, then apply

1. Read the brand's price list, whatever its format, and turn it into rows: `handle`, `title`, `category`, `prices` per currency (for example `{"TZS":459000,"KES":21999}`), and optional `sku`, `images`, `model`, `brand`, `specs`, `warranty`, `stock`, `inventoryMode`.
2. Call `preview_catalogue_import` with up to 1,000 rows. Nothing changes yet. Show the owner the summary: how many products are created, updated, unchanged and blocked, and why each blocked row is blocked.
3. Fix blocked rows and preview again. When the owner agrees, call `apply_catalogue_import` with the `importId` within 30 minutes.
4. Apply runs in the background. Poll `get_catalogue_import` until `status` is `applied`. If it is `failed`, apply again: it resumes.
5. Check with `list_products` (and `market` to see one market).

Before the import, set `inventoryModeDefault` to `unmanaged` (step 8) for a brand whose stock sits with dealers.

### Step 7. Import dealers with what they stock

1. Turn the dealer list into rows: `name` and `region` are required; add `code`, `phone`, `whatsapp` (or `true` for the same as phone), `district`, `area`, `landmark`, `address`, `lat` and `lng` (Moja does not geocode; find them yourself), `openingHours` and `availability`.
2. Set `showPhone: true` only when the dealer agreed to show the phone to shoppers. Leave it out when you do not know.
3. `availability` is `{"mode":"all"}`, `{"mode":"only","categories":["a-series"],"products":[]}` or `{"mode":"except",...}`, with category and product handles.
4. Call `preview_dealer_import` (up to 5,000 rows) and show the owner the summary, including `noLocation` and `notReachable`. Then call `apply_dealer_import`. If it answers `import_stale`, preview again.
5. Later changes: `update_dealer` for one dealer (`active: false` hides it) and `set_dealer_availability` for what it stocks.

### Step 8. Choose the checkout mode

Call `update_store_settings`:

- `checkoutMode`: `pay` (Pay now and pay on delivery), `dealer` (shoppers send a request to a nearby dealer) or `both`. In a market without Pay now, `pay` and `both` act as `dealer`.
- `dealerContacts`: `public` shows a consenting dealer's phone in the list; `after_request` shows it only after the shopper sends a request.
- `inventoryModeDefault`: `unmanaged` for new products whose stock Moja does not count.
- Optional: `dealerSearchRadiusKm`, `helpPhone`, `requestLanguage` (for example `{"TZ":"sw","KE":"en"}`).

A warning `no_reachable_dealers` means shoppers cannot reach any dealer yet: add dealers with phones.

### Step 9. Theme (optional)

Call `apply_theme_preset` with `festive` for a holiday campaign, `editorial_basics` for a calm editorial look, or `moja_default` for the plain look. Uploaded logos are kept.

### Step 10. Read requests (only if the owner granted `requests:read`)

`list_purchase_requests` (filters: `status`, `dealerId`, `market`, `region`, `source`, `productId`, `from`, `to`, `q`, `stale`), `get_purchase_request` and `export_purchase_requests` (CSV). They show full shopper names and phone numbers. Use them only for what the owner asked, do not copy them elsewhere, and remember that each read is in the owner's audit log.

### Limits

About 120 calls per minute per key, 20 previews and 6 applies per minute, and 240 photo uploads per minute. Over the limit you get `rate_limited`: wait a minute.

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

## Contract provenance
Source-derived storefront baseline: 04cd2c7142def5c41659501b1cf3d4215758a701. Use openapi.yaml alongside these instructions; report discrepancies rather than inventing API behavior.
