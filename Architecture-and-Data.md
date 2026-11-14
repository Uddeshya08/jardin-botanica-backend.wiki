# Technology and data ownership

- **Purpose:** explain which system owns each part of the shop.
- **Reviewed:** 14 November 2026, backend commit 17a1a4a and frontend commit 32c4e48.
- These pages describe repository configuration. Cloud account settings, live database contents, and currently deployed images were not inspected.

## Where each technology runs

| Technology | Location | Responsibility |
| --- | --- | --- |
| Next.js 15.3.6, React 19 RC, TypeScript | Storefront repository; Vercel hosting described in project context | Website pages, server actions, browser interactions and SEO |
| Tailwind CSS, Radix UI, Framer Motion | Storefront | Styling, accessible UI primitives and animations |
| Medusa 2.8.8, Node.js 22, TypeScript | Backend Docker Swarm service | Store/Admin APIs, orders, payments, fulfillment and scheduled jobs |
| PostgreSQL with MikroORM | Database addressed by backend DATABASE_URL | Commerce records and custom module tables |
| Contentful | Hosted CMS; read by storefront, plugin configured in backend | Product storytelling, category/navigation mapping and related content |
| Sanity | Hosted dataset; Studio UI at storefront /studio | Homepage, journal articles and SEO documents |
| Cloudflare R2 via Medusa S3 provider | Hosted object storage | Backend-uploaded media; PostgreSQL keeps references |
| Razorpay | External payment platform | Prepaid payment processing |
| Delhivery | External courier platform | Serviceability, shipping quotes, waybills and shipment scans |
| MSG91 | External messaging platform | Phone OTP delivery |
| Resend | External email platform | Backend transactional emails |
| Brevo | External marketing platform | Storefront newsletter and early-access contacts |
| Meta Pixel and Conversions API | Browser plus backend relay/jobs | Advertising event measurement |
| Google Analytics | Browser | Page and purchase analytics |
| Traefik, Docker Hub, GitHub Actions | Backend deployment infrastructure | HTTPS routing, image registry and build/deploy pipeline |
| Alloy and Loki | Separate logging deployment on server | Backend log collection and eight-day archive |

- Package versions above are declared versions, not a claim that they are the latest releases.
- Backend declares Yarn 4.3.1; frontend declares Yarn 3.2.3. Use each repository's own lockfile and package manager.
- Redis is listed as a deployment secret, but medusa-config.ts does not explicitly configure Redis providers. Do not assume a shared Redis cache, event bus or lock service from that secret alone.
- PostHog and Stripe-related packages exist, but package presence alone does not prove an active production integration. Current configured prepaid backend provider is Razorpay.

## Data ownership

| Data | Primary owner | How other systems use it |
| --- | --- | --- |
| Products, variants, prices, inventory, regions | Medusa/PostgreSQL | Frontend queries commerce APIs; CMS references products |
| Carts, customers, addresses, orders, payment records | Medusa/PostgreSQL | Storefront displays data through APIs |
| Bundle rules, choice slots, customer preferences | Custom Medusa modules/PostgreSQL | Custom APIs and Admin UI |
| Product descriptions beyond commerce fields, ingredients, testimonials, navigation | Contentful | Frontend reads published entries |
| Homepage sections, journal articles, page SEO | Sanity | Frontend queries published documents |
| Uploaded media | R2, Contentful assets, or Sanity assets depending on upload location | Pages store/render asset URLs |
| Actual payment transaction | Razorpay | Medusa keeps payment state and provider references |
| Actual courier movement | Delhivery | Backend copies latest scan into fulfillment metadata |
| Marketing contact list | Brevo | Newsletter server action creates or updates contacts |
| Event delivery receipts/retry state | Medusa Meta queue tables | Jobs send events to configured Meta dataset |
| Login/cart/browser attribution cookies | Shopper's browser | Identify session/cart or provide event matching context |

## How systems connect

```mermaid
flowchart TD
    Shopper[Shopper browser] --> Web[Next.js storefront]
    Editor[Content editor] --> CF[Contentful]
    Editor --> Studio[Sanity Studio]
    Studio --> Sanity[Sanity dataset]
    CF --> Web
    Sanity --> Web
    Web --> API[Medusa APIs]
    Admin[Store operator] --> API
    API --> DB[(PostgreSQL)]
    API --> R2[R2 media]
    API --> Pay[Razorpay]
    API --> Courier[Delhivery]
    API --> Message[MSG91 and Resend]
    Web --> Brevo[Brevo contacts]
    Web --> Pixel[Meta Pixel and Google Analytics]
    API --> Meta[Meta Conversions API]
```

## Example: one candle, several systems

- Step 1: Create the sellable candle, variants, price and stock in Medusa.
- Step 2: Use its handle, for example santal-pepper, in Contentful productHandle fields.
- Step 3: Add that handle to a Contentful productCategory.productHandles list to curate product selection.
- Step 4: Add the same handle to a Sanity article's featuredProducts when linking editorial content to the candle.
- Step 5: Frontend combines CMS content with Medusa commerce data.
- Step 6: Checkout submits commerce identifiers to Medusa. Editing CMS copy does not change stock, payment or order totals.
- Keep handles stable. Renaming a Medusa handle requires reviewing CMS references and URLs.

## What is not automatic

- Contentful and Sanity are separate content stores; they are not automatic mirrors of each other.
- An asset uploaded to Sanity does not automatically appear in R2 or Contentful.
- A successful CMS publish does not prove that a page query matches its type, key or handle.
- Shipment delivery does not prove COD settlement.
- A successful Meta API receipt does not prove campaign attribution.

## Code references

- [Backend configuration](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/medusa-config.ts)
- [Backend deployment](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/docker-stack.yml)
- [Frontend dependencies](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/package.json)
- [Frontend data access](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/data)
