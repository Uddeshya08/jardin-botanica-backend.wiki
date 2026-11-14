# Happy flow: checkout to delivery

- **Happy flow** means the expected successful path, with valid configuration and available external services.
- Example: customer buys one candle, selects delivery and pays prepaid or chooses COD.

## Step-by-step order lifecycle

- Step 1: Storefront retrieves products, available variants, prices and region from Medusa.
- Step 2: Customer adds a variant to a cart. Medusa owns the cart and recalculates totals.
- Step 3: Customer supplies email, address and phone; shipping serviceability and options are checked.
- Step 4: Customer chooses prepaid or COD. The selected shipping method carries paymentMethod information.
- Step 5, prepaid: Storefront initiates the configured payment session and uses Razorpay checkout. Backend/provider verifies payment information.
- Step 5, COD: Customer verifies the checkout phone using MSG91 OTP. Backend middleware blocks cart completion without the matching verification.
- Step 6: Storefront completes the cart through Medusa. An order is created and order.placed is emitted.
- Step 7: The order subscriber saves a readable order reference and invokes createOrderFulfillmentWorkflow for the order items.
- Step 8: The Delhivery provider creates the shipment and saves its waybill and tracking labels.
- Step 9: After fulfillment succeeds, the subscriber attempts the Resend confirmation email. Email failure is logged separately.
- Step 10: An independent Meta subscriber queues the order for conversion processing.
- Step 11: Delhivery tracking job later reads courier scans and updates the fulfillment.
- Step 12: A forward delivered scan invokes Medusa's delivered workflow.

```mermaid
flowchart TD
    Cart[Cart with valid address and shipping] --> Method{Payment method}
    Method -->|Prepaid| Pay[Razorpay payment flow]
    Method -->|COD| OTP[Verify checkout phone OTP]
    Pay --> Complete[Complete Medusa cart]
    OTP --> Complete
    Complete --> Order[Order placed]
    Order --> Fulfill[Create fulfillment and Delhivery waybill]
    Fulfill --> Email[Attempt confirmation email]
    Order --> Queue[Independent Meta queue]
    Fulfill --> Poll[Hourly tracking batch]
    Poll --> Shipped[Mark shipped on forward movement]
    Shipped --> Delivered[Mark delivered on forward delivery]
```

## Payment and fulfillment are different

| State or signal | Meaning | What it does not establish |
| --- | --- | --- |
| Payment authorized | Payment provider accepted authorization | Money captured or settled |
| Payment captured | Medusa records captured funds | Courier delivered the order |
| Fulfillment created | Shipment preparation/waybill exists | Courier picked it up |
| Shipped | A qualifying forward courier scan was seen | Customer received it |
| Delivered | Forward delivery scan was seen | COD remittance was reconciled |
| Meta COD Purchase | Order placed, when configured | Cash received |

- The custom Razorpay verify route validates a signature; it does not itself capture a Medusa payment.
- Delhivery status synchronization makes no payment authorization or capture calls.
- COD cash settlement/reconciliation remains a separate operational responsibility.

## Delhivery status mapping

| Delhivery status | Admin tracking label | Medusa action |
| --- | --- | --- |
| Manifested | Ready to ship | Save latest tracking metadata |
| Pending / Ready for pickup | Pending / Ready for pickup | Save latest tracking metadata |
| Picked up / In transit | Picked up / In transit | Mark shipped for qualifying forward status types |
| Dispatched / Out for delivery | Out for delivery | Mark shipped if not already shipped |
| Delivered with type DL | Delivered | Mark shipped if needed, then delivered |
| Return statuses | Return-prefixed label | Do not treat return movement as forward delivery |

- Tracking detail is stored in fulfillment.metadata.delhivery_tracking and shown by the custom Admin widget.
- Picked up and In transit are detailed tracking labels, not newly added Medusa core status values.
- Old scans are ignored; canceled/delivered fulfillments are excluded; terminal returns stop further useful polling.

## How and when tracking runs

- Schedule: 0 * * * * — once per hour at the scheduler's hour boundary.
- Gate: DELHIVERY_TRACKING_SYNC_ENABLED=true and a configured DELHIVERY_API_TOKEN.
- Each run loads up to 25 eligible fulfillments and uses up to four concurrent requests.
- Each eligible waybill gets its own tracking API request. This is not one bulk request for every order.
- An in-memory cursor continues through subsequent batches, then resets. More than 25 active fulfillments means an individual order may wait several hours for its next check.
- No inbound Delhivery tracking webhook was found. The current implementation polls.
- Failed requests log a warning and are retried when the fulfillment is revisited.
- Both COD and prepaid shipments use this flow.

## When the happy flow stops

- Invalid address/serviceability: resolve the cart or shipping choice.
- Failed OTP: COD completion remains blocked.
- Payment authorized but not captured: prepaid Meta Purchase remains waiting.
- Fulfillment API failure: inspect the order and waybill before retrying; avoid creating a duplicate shipment.
- Missing confirmation email: inspect fulfillment first, because this email attempt occurs after fulfillment success.
- Tracking not updating: inspect enable flag, token, waybill, job logs and batch backlog.

## Code references

- [Order subscriber](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/subscribers/order-placed.ts)
- [COD completion middleware](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/api/middlewares.ts)
- [Delhivery provider](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/modules/delhivery-fulfillment/service.ts)
- [Tracking job](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/jobs/delhivery-tracking.ts)
- [Tracking mapping](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/src/utils/delhivery-tracking.ts)
