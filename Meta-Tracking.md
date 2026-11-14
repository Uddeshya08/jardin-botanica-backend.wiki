# Meta events and browser identifiers

## What is collected

- PageView, ViewContent, AddToCart and Purchase support paired browser Pixel and server Conversions API reporting.
- fbp is the browser identifier read from _fbp.
- fbc is the click identifier associated with a real fbclid landing; the code also supports its first-party click-cookie fallback.
- fbp and fbc are event matching parameters, not separate event names.
- Missing identifiers are omitted. A direct visit can legitimately have no fbc.
- Both sides must use the same dataset/Pixel ID and event name/event ID for deduplication.

## Browser event flow

- Step 1: Shopper loads a page or successfully adds a product.
- Step 2: Browser tracking builds an event and sends the Pixel event when enabled.
- Step 3: Browser posts the paired event to the storefront /api/meta/events route.
- Step 4: The server route validates the request and forwards it to /store/custom/meta/events using the private relay secret.
- Step 5: Backend validates and persists the browser event.
- Step 6: A scheduled processor runs every minute and sends pending events to Meta.
- Step 7: Queue state records success/failure and supports retry.

## Purchase flow

- Step 1: During checkout, placeOrder can persist meta_capi_consent and available meta_fbp/meta_fbc on cart metadata when a boolean consent value is passed.
- Step 2: Order metadata supplies those identifiers to the Purchase builder.
- Step 3: The independent order.placed subscriber queues Purchase.
- Step 4: The minute-level job checks order/payment eligibility.
- Step 5: Prepaid Purchase waits for full capture and completed payment collections.
- Step 6: COD Purchase is sent at order placement only when META_CAPI_COD_PURCHASE=order_placed.
- Step 7: Browser confirmation uses canonical Purchase data with event ID purchase_<order_id>.
- Explicit meta_capi_consent=false skips Purchase. Current backend logic does not require an affirmative opt-in when that field is absent.
- Valid fbp/fbc values are sent as identifiers; personal match fields such as email/phone are normalized and hashed.
- Advertising failure must not block checkout. A successful order does not guarantee that a failed queue insert can be recovered automatically.

```mermaid
flowchart TD
    Browser[Browser event with real identifiers] --> Pixel[Meta Pixel]
    Browser --> Relay[Next.js server relay]
    Relay --> Queue[Backend browser-event queue]
    Order[Order placed] --> Purchase[Backend Purchase queue]
    Purchase --> Eligible[Check refusal and payment eligibility]
    Queue --> Job[Minute-level processing]
    Eligible --> Job
    Job --> Dataset[Same Meta dataset]
    Pixel --> Dataset
```

## Configuration

| Location | Values |
| --- | --- |
| Frontend public configuration | NEXT_PUBLIC_META_PIXEL_ID |
| Frontend server-only configuration | META_CAPI_RELAY_SECRET |
| Backend secrets | META_PIXEL_ID, META_CAPI_ACCESS_TOKEN, META_CAPI_RELAY_SECRET |
| Backend switches | META_CAPI_ENABLED=true, META_CAPI_BROWSER_EVENTS_ENABLED=true |
| COD definition | META_CAPI_COD_PURCHASE=order_placed if agreed |
| Temporary test routing | META_TEST_EVENT_CODE |
| API/destination configuration | META_GRAPH_API_VERSION, META_STOREFRONT_URL |

- Relay secret must match across frontend and backend.
- CAPI access token stays on the backend.
- The checked-in stack enables COD order-placement reporting. This does not measure COD cash collection.
- A canceled order after a sent event does not automatically retract that Meta event.

## Quick test

- Step 1: Open the intended dataset's Test Events screen and copy its server test code.
- Step 2: Temporarily set META_TEST_EVENT_CODE on the backend service.
- Step 3: Visit through a real Meta ad click for fbc testing; allow the configured tracking behavior and open a product page.
- Step 4: Check browser cookies for _fbp and a valid click identifier. Do not invent identifiers for a real attribution test.
- Step 5: Inspect the browser /api/meta/events request and wait for the scheduled backend processor.
- Step 6: In Meta Test Events, inspect the matching Server event and available customer matching parameters.
- Step 7: Add a product or place an approved test order to exercise additional events.
- Step 8: Remove the test code and verify the service is healthy.

```sh
docker service update --env-add META_TEST_EVENT_CODE=YOUR_TEST_CODE jd-backend_api
# After the test:
docker service update --env-rm META_TEST_EVENT_CODE jd-backend_api
```

- This temporarily affects events queued by the shared backend, not only your browser.
- Queue records can retain their originally selected test code.
- Missing fbc on a non-ad visit is expected; missing all server events suggests relay, configuration, migration or queue issues.
- Exact Events Manager labels can change. The evidence to look for is the correct dataset, event ID, Server source and matching parameters.
- Use the repository's validate-meta-capi script for a synthetic connection check; it does not prove real browser identifiers are being collected.

## Code references

- [Frontend tracking utility](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/util/meta-pixel.ts)
- [Frontend click cookie](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/util/meta-click-cookie.ts)
- [Frontend relay](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/app/api/meta/events/route.ts)
- [Checkout metadata](https://github.com/Uddeshya08/jardin-botanica-uat/blob/32c4e48/src/lib/data/cart.ts)
- [Backend identifier validation](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/services/meta-browser-identifiers.ts)
- [Purchase builder](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/services/meta-capi.ts)
- [Queue processors](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/jobs)

## Existing documentation note

- docs/meta-conversions-api.md contains useful rollout commands but also historical statements saying server Purchase does not yet capture browser identifiers.
- Current source at 0537068 and later includes validated order.metadata.meta_fbp and meta_fbc. Follow current source for this behavior.
