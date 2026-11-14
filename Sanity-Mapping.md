# Sanity mapping and use cases

- **Purpose:** one-page map for editors and developers.
- **Owner:** storefront repository. Medusa has no direct Sanity module configured.
- **Storage:** documents and assets live in the Sanity project/dataset, not in Medusa PostgreSQL.
- **Editing:** open /studio on the storefront and sign in with an authorized Sanity account.

## Document mapping

| Document | Key fields | Website use |
| --- | --- | --- |
| homePage | Fixed document ID homePage | Homepage singleton; use the Homepage item in Studio |
| homePage.heroSlides | headline, description, image, video/videoUrl, ctaLabel, ctaAction, ctaLink | Hero carousel and first-banner share image |
| homePage.philosophy | eyebrow, heading, description, image, ctaLabel, ctaLink | Brand philosophy section |
| homePage.products | heading | Product-section heading; product selection still comes through Contentful and Medusa |
| homePage.ritual | heading, description, image, CTA/form labels | Ritual/early-access section |
| homePage.gifting | heading, description, secondaryText, image, contactEmail, emailSubject | Gifting/contact section |
| homePage.journal | heading, ctaLabel | Journal section labels; articles are queried separately |
| homePage.newsletter | heading, description, emailPlaceholder, submitLabel | Newsletter text; submission goes to Brevo |
| blog | title, slug, description, publishedDate, isFeatured, coverImage, category, tags, author, content, featuredProducts | Rich journal template |
| blogTemplate1 | title, slug, description, publishedDate, isFeatured, coverImage, imageAlt, category, author, content, featuredProducts | Classic single-column journal template migrated from Contentful |
| pageSeo | pageSlug, pageType, metaTitle, metaDescription, keywords, shareImage | Metadata lookup by pageSlug |

- Portable Text means structured article content. Schema objects include image, gallery, CTA, quote, statement and accordion blocks; each article template declares its allowed block types.
- featuredProducts contains Medusa product handles. The storefront resolves these to sellable products.
- Both journal types feed the current journal listing.
- Journal URLs follow /{countryCode}/journal/{category-slug}/{article-slug}. Missing category falls back to archive.
- Homepage journal selection takes the latest three articles with a cover image.
- The homepage query requires both type homePage and document ID homePage. A second document with another ID will not replace it.

## Change the homepage banner

- Step 1: Open Studio → Homepage.
- Step 2: Edit the first hero slide; upload an image and fill alternative text.
- Step 3: If using video, provide the intended image/poster too.
- Step 4: Check CTA action and destination, then publish.
- Step 5: Check the homepage and its rendered Open Graph/Twitter metadata.
- Step 6: Allow the page cache to revalidate. Social platforms may keep their own cached previews.
- Homepage metadata explicitly follows banner 1, with /assets/welcome-banner-poster.webp as fallback. It overrides the generic pageSeo shareImage for this route.

## Publish a journal article

- Step 1: Choose blog or blogTemplate1.
- Step 2: Set a unique slug, category, title, date and cover image.
- Step 3: Add supported content blocks and optional Medusa featured-product handles.
- Step 4: Mark isFeatured if it should appear in featured filtering.
- Step 5: Publish, then check the journal listing, article route and product links.

```mermaid
flowchart LR
    Editor[Editor in Studio] --> Doc[Published Sanity document]
    Doc --> Query[GROQ query in storefront]
    Query --> Page[Homepage or journal or SEO]
    Handles[Featured product handles] --> Medusa[Medusa product API]
    Medusa --> Page
```

## Configuration and freshness

- NEXT_PUBLIC_SANITY_PROJECT_ID selects the project.
- NEXT_PUBLIC_SANITY_DATASET selects the dataset.
- NEXT_PUBLIC_SANITY_API_VERSION defaults to 2024-01-01.
- Development disables CDN use and requests no-store reads.
- Production uses Sanity CDN; most page/article queries set 60-second Next.js revalidation and SEO queries set 3,600 seconds.
- These are cache policies, not a guaranteed publication-to-screen deadline; CDN and page caching also affect freshness.
- No Sanity publish webhook for instant invalidation was found in the custom API routes.
- scripts/seed-homepage-sanity.mjs and scripts/migrate-blog-template1-from-contentful.mjs are maintenance tools. Review target project, dataset and writes before running them.

## Backend relevance

- No order, payment, customer or shipment record should be authored in Sanity.
- Backend product handle changes may require editorial updates in featuredProducts.
- Sanity publication is not a Medusa order event and does not trigger fulfillment.

## Code references

- [Studio configuration](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/sanity.config.ts)
- [Document schemas](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/sanity/schemaTypes/documents)
- [Client configuration](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/sanity/lib/client.ts)
- [Queries and cache policies](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/sanity.ts)
- [Homepage and share metadata](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/app/%5BcountryCode%5D/%28main%29/page.tsx)
