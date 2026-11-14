# Backend developer guide

## Local onboarding

- Step 1: Install Node.js 22 and enable Corepack.
- Step 2: Clone the backend and use its declared Yarn 4.3.1 version.
- Step 3: Obtain development environment values through the team's secure channel. Do not copy production credentials into documentation.
- Step 4: Configure a development PostgreSQL DATABASE_URL, JWT_SECRET, COOKIE_SECRET and local CORS origins.
- Step 5: Configure only the integrations needed for your test. The Contentful loader may change the configured space's models.
- Step 6: Install dependencies and apply migrations against the development database.
- Step 7: Start Medusa; check /health on port 9000 and Admin at /app.
- Step 8: Configure products, stock location, inventory, region, sales channel, shipping options, payment providers and publishable key before testing checkout.

```powershell
corepack enable
yarn install --immutable
npx medusa db:migrate
yarn dev
```

- yarn seed writes sample configuration/data. Read src/scripts/seed.ts before using it.
- A functioning API with an empty catalog is not a complete checkout setup.

## Code map

| Area | What to change there |
| --- | --- |
| medusa-config.ts | Modules, auth, CORS, payment/fulfillment providers and storage |
| src/api/store | Customer-facing custom endpoints |
| src/api/admin | Admin bundle endpoints |
| src/api/hooks | Custom Contentful webhook |
| src/modules/product-bundle | Bundle, fixed items, choice slots/options and text models |
| src/modules/customer-preferences | email_updates and newsletter preferences |
| src/modules/phone-otp-auth | MSG91-backed phone authentication |
| src/modules/delhivery-fulfillment | Shipping availability, pricing, creation, cancellation and tracking client |
| src/modules/meta-conversion | Persistent Purchase and browser-event queues |
| src/subscribers | Order placed, Meta order queue, password reset and product-created handling |
| src/jobs | Hourly tracking and minute-level Meta processors |
| src/services | Email, OTP and Meta business logic |
| src/admin | Bundle management and order widgets |
| src/links | Relationships between custom modules and Medusa entities |
| src/loaders | Contentful model bootstrap |
| ops/logging | Separate server log collection/export deployment |

## Main custom API groups

| Route family | Use |
| --- | --- |
| /store/bundles; /store/bundles/:id/add-to-cart | Browse bundles and add a configured bundle to a cart |
| /admin/bundles; /admin/bundles/:id | Admin bundle management |
| /store/custom/delhivery/serviceability | Check destination availability |
| /store/custom/delhivery/calculate-shipping | Shipping calculation |
| /store/custom/delhivery/track/:waybill | Tracking lookup |
| /store/custom/razorpay/checkout; /verify | Razorpay checkout support and signature verification |
| /store/custom/auth/phone-otp/request | Phone login OTP request |
| /store/custom/auth/google-identity; /google-resolve | Google account resolution |
| /store/custom/checkout/phone-otp/request; /verify | COD checkout verification |
| /store/custom/email/req-email; /verify | Email change verification |
| /store/custom/password/change | Password change |
| /store/customers/me/preferences | Customer communication preferences |
| /store/custom/meta/events | Authenticated server relay for browser events |
| /store/custom/meta/purchase/:id | Canonical Purchase information for browser tracking |
| /hooks/contentful | Signed webhook acknowledgment |

- Standard Medusa product/cart/order APIs also remain in use.
- Review the actual route handler and middleware for request shape and authentication before adding a client. Route names alone do not describe authorization.

## Bundles: simple use case

- Step 1: Admin creates a bundle with title, price and associated Medusa product/variant.
- Step 2: Add fixed items and any allowed choice slots/options.
- Step 3: Storefront fetches the bundle and resolves variant details.
- Step 4: Customer chooses options and submits through the custom add-to-cart endpoint.
- Step 5: Inspect bundle metadata and selected items in cart/order/Admin widgets.
- Changing editorial gift-set text in Contentful does not automatically change Medusa bundle rules.

## Accounts and messages

- Email/password and Google are configured auth providers alongside custom phoneotp.
- Phone login and COD checkout OTP are different flows; successful login is not a substitute for matching checkout verification.
- Customer preferences are stored in Medusa. Brevo newsletter subscription is a separate frontend integration; automatic two-way synchronization is not established here.
- Order confirmation and password-reset logic use backend services.
- A product.created notification subscriber exists, while the notification-provider example in configuration is commented out. Do not assume that notification is configured merely because the subscriber exists.

## Validation before a change ships

- Step 1: Run TypeScript checks.
- Step 2: Run focused unit tests for the changed business rule.
- Step 3: Use integration tests with a development/test database for API or module changes.
- Step 4: Exercise prepaid, COD, bundle and failure paths affected by the change.
- Step 5: Review migrations separately; obtain commit approval under the repository guidelines.

```powershell
npx tsc --noEmit
$env:TEST_TYPE = "unit"
$env:NODE_OPTIONS = "--experimental-vm-modules"
yarn jest --runInBand --forceExit
```

- On Unix shells, yarn test:unit and the integration scripts provide the environment setup.
- yarn build and yarn start run migrations first. They are not read-only validation commands against a configured database.
- Current Docker startup follows a different path; see [Operations](Operations).

## Code references

- [Package scripts](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/package.json)
- [Modules](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/modules)
- [Routes](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/api)
- [Tests](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/services/__tests__)
