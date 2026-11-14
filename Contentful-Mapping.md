# Contentful mapping and use cases

- **Purpose:** one-page map of Contentful's role across both repositories.
- **Main rule:** Medusa owns commerce; Contentful supplies editorial content and references.
- **Evidence:** frontend queries and types, backend plugin configuration and migrations. The live Contentful space was not inspected.

## Frontend content map

| Content type / structure | Lookup or link | Website use |
| --- | --- | --- |
| productContent | productHandle matches Medusa handle | Product copy, gallery, features and accordion content |
| productInfoPanels | productHandle; isActive=true | Ritual instructions, actives, fragrance notes, ingredients and custom panels |
| testimonialsSection | productHandle or sectionKey; isActive=true | Reviews/testimonials section |
| featuredRitualTwoSection | productHandle or sectionKey; active=true | Image, description and ritual call to action |
| afterlifeSection | productHandle or sectionKey; isActive=true | Reuse/afterlife content |
| fromTheLabSection | productHandle or sectionKey; isActive=true | Related editorial/product section; referenced handles resolve through Medusa |
| featuredSection | sectionKey | Reusable promotional section |
| candlesPageBanner | pageKey; isActive=true | Current getPageBanner lookup for category/page banners |
| pageBanner | Used by list/debug helpers | Older/alternate banner type; not an automatic successful fallback for getPageBanner |
| candlesCollectionSection | sectionKey; isActive=true | Curated collection using linked product cards |
| candlesCollectionItem | isActive=true, sorted by order | Fallback when collection section gives no usable items |
| productCategory | handle; productHandles; subCategory | Category trees, selected products and product ordering |
| navigation | Navigation entries with linked children | Site menus |
| pageLink | Referenced by category/navigation structures | Named links to custom pages |
| giftSets | Linked questions/options | Gift-set editorial selection; live sellable bundles are also managed in Medusa |
| blog, author, journalTag | Legacy article and related entry structures | Legacy Contentful helpers remain; current journal routes query Sanity |

- Supporting linked structures include assets, product cards, gift-set questions and options. Check the actual reference field and API identifier before creating a new type.
- API identifiers are case-sensitive; editor display labels are not a reliable substitute.
- Known mismatch: getAllGiftSets queries giftSets, but getGiftSetByHandle queries "Gift Sets". Verify the consuming route before relying on that detail helper.
- Current homepage sections come from Sanity, while its curated product selection still uses Contentful categories.
- Active flags differ: featuredRitualTwoSection uses active; several other sections use isActive.

## Backend model map

| Migrated type | Main fields | Purpose |
| --- | --- | --- |
| product | title, subtitle, handle, thumbnail, description, options, tags, collection, type, variants, medusaId | CMS representation linked to a Medusa product |
| productVariant | title, sku, options, prices, medusaId | Variant representation |
| collection | title, medusaId | Collection representation |
| productType | value, medusaId | Product type representation |
| region | name, currency_code, tax_rate, countries, medusaId | Region representation |

- These backend-created types are distinct from the storefront's productContent and other editorial types.
- Step 1: Backend startup loader looks for a store and the Contentful plugin credentials.
- Step 2: If store.metadata.ran_contentful_migrations is absent, it runs the five content-model migrations.
- Step 3: It records the completion flag on the store.
- Step 4: The medusa-plugin-contentful package is configured for integration. Do not infer a working live synchronization merely from that configuration.
- The custom POST /hooks/contentful checks signature headers and acknowledges the request. Its handler does not update commerce records or invalidate frontend caches.
- The custom GET /hooks/contentful is a health response only.
- Verify installed plugin behavior and actual delivery logs separately when diagnosing synchronization.

## Publishing a product section

- Step 1: Find the exact Medusa product handle.
- Step 2: Create or edit the matching Contentful type.
- Step 3: Set productHandle or sectionKey exactly as the consuming query expects.
- Step 4: Fill the content, linked entries and assets.
- Step 5: Set the appropriate active flag and publish the entry and its references.
- Step 6: Load the product page and check desktop/mobile layout.
- Step 7: If content is missing, check environment, type identifier, published state, key, active flag and unresolved references.

```mermaid
flowchart LR
    Product[Medusa product handle] --> Entry[Contentful entry reference]
    Editor[Editor publishes content] --> Entry
    Entry --> Query[Frontend Contentful query]
    Product --> Commerce[Medusa product query]
    Query --> Page[Combined product page]
    Commerce --> Page
```

## Configuration locations

- Frontend: NEXT_PUBLIC_CONTENTFUL_SPACE_ID, NEXT_PUBLIC_CONTENTFUL_ACCESS_TOKEN, NEXT_PUBLIC_CONTENTFUL_ENVIRONMENT; environment defaults to master.
- Backend: CONTENTFUL_SPACE_ID, CONTENTFUL_ACCESS_TOKEN, CONTENTFUL_ENV, CONTENTFUL_WEBHOOK_SECRET.
- Frontend delivery access and backend management/migration access serve different purposes. Never place a management token in a NEXT_PUBLIC variable.
- Keep the intended space and environment aligned across repositories.
- The backend loader changes Contentful models. Use a development space/environment for onboarding.

## Code references

- [Frontend queries](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/data/contentful.ts)
- [Frontend field types](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/types/contentful.ts)
- [Frontend client](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/contentful.ts)
- [Backend migrations](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/loaders/contentful-migrations)
- [Backend loader](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/loaders/index.ts)
- [Custom webhook](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/api/hooks/contentful/route.ts)
