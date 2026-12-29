# WebHooks V2

# 1. Concept
When a sales order, stock or reservation changes in MetaKocka, MK sends a POST request to your endpoint. For sales
orders the request contains the whole document, with the same JSON as the REST `get_document` call
(see [get_document sales_order](documents_get_document_sales_order.md)); for stock and reservations it contains the
current stock of the changed products (see chapter 3.1). You no longer need to poll for changes.

* Requests are sent asynchronously, right after the change is saved in MK.
* Each company has its own sending queue. Queued events survive an MK restart.
* Supported documents: `sales_order`, `warehouse_stock` and `warehouse_reservation` (more document types will follow).

# 2. Setup
Go to Additional settings → API → **WebHooks V2**. You can add more than one endpoint. Each endpoint has:
* **URL**: the endpoint for the POST call.
* **Enabled**: turns sending on or off.
* **Document types**: `sales_order` (Sales order), `warehouse_stock` (Stock) and/or `warehouse_reservation`
  (Reservations). Stock and reservation events can be frequent, so select them only if you need them.
* **Sales order options** (only with `sales_order`): additional data in `data`, the same as the optional flags of
  [get_document sales_order](documents_get_document_sales_order.md): `return_delivery_service_events`,
  `return_delivery_stats`, `return_document_info`, `show_product_metadata`, `show_sum_credit`, `show_split_orders`,
  `return_stickers_url`, `read_product_serial_from_linked_invoice`, `show_tracking_url`, `return_purchase_price`,
  `return_associated_tracking_numbers`, `return_group_expedition`. Each endpoint has its own options, so two endpoints
  can receive a different `data` for the same event. Options are not used for `sales_order.delete`.
* **Client secret**: used to sign requests (see chapter 5). Use the "generate" button, or enter your own value.

Every request, with its response, is logged under **WebHooks V2 - Zahtevki**.

# 3. Events
| Event | When |
|---|---|
| `sales_order.insert` | a new sales order is created |
| `sales_order.update` | any change related to the sales order: status, payments, delivery events and tracking codes, buyer / recipient, products, linked documents (invoice, delivery note, ...), REST `update_document` |
| `sales_order.delete` | a sales order is deleted |
| `warehouse_stock.update` | stock of one or more products changed                                                                                                                                                            |
| `warehouse_reservation.update` | reserved amount of one or more products changed (only if the company uses reservations) |

Notes:
* **One event per order per save.** If one save changes the order several times (for example status and payment), you get one event.
* **`data` is the current state.** The document is read when the request is sent, not when the change happens. Rapid changes can therefore show up as several events that carry the same, latest state.
* **Sales orders are sent first.** Waiting `sales_order.*` events are sent before waiting `warehouse_stock.update` and
  `warehouse_reservation.update` events, even if the stock changed earlier.
* **Order of delivery is not guaranteed.** Use `created_at` (the time of the change) to order events. If several stock
  or reservation changes are combined into one event, `created_at` is the time of the last one (see chapter 3.1).
* **Duplicates are possible** (for example after a retry or restart). Use the `X-MetaKocka-Id` header to deduplicate: it stays the same on every retry of the same event.

## 3.1 warehouse_stock and warehouse_reservation
Both events have the same `data` (see the example below). They differ in what triggers them.

`warehouse_stock.update` is sent when the stock of a product changes:

* warehouse documents: acceptance note, delivery note (also one created from an invoice), transfer order, inventory, work order;
* stock recalculation.

`warehouse_reservation.update` is sent when the reserved amount of a product changes (only if the company uses
reservations):

* a sales order is created, changed, changes status, is shipped or deleted;
* invoices / delivery notes created from sales orders;
* transfer orders and work orders that reserve stock;
* a product changes between material and service, or two products are merged.

Notes:
* **Up to 100 products per event.** If more products change, they are split into several events, each with its own
  `X-MetaKocka-Id`.
* **Changes can be combined.** Changes from several saves that are still waiting to be sent can be combined into one
  event of the same type. A product that changes several times before sending can be sent only once, with its current
  state. Do not expect one event per save.
* **Both events for one save.** Some actions change stock and reservations at the same time (for example shipping a
  sales order). If you selected both types, the product is sent in both. The two events can contain different products,
  because each type is combined separately.
* **Current state.** `data` is read when the request is sent. It always contains the current stock and reservations, not the change.
* **No delete event.** If a product's stock or reservation drops, you get an update event with the new amounts.
* **Together with sales orders.** Saving a sales order can send `sales_order.*` and `warehouse_reservation.update`. The sales order is usually sent first, but the order is not guaranteed (see chapter 3).
* **Large recalculations.** A stock or reservation recalculation for many products can send many events, each with up to
  100 products. A reservation recalculation of all products of the company without a product list does not send events.
* **Which one to select.** For free stock (`free_amount`), which depends on both stock and reservations, select both types.

### warehouse_stock.update and warehouse_reservation.update
`data` has the same format for both events: the REST call [warehouse_stock](warehouse_stock.md), limited to the changed
products. The example shows `warehouse_stock.update`; `warehouse_reservation.update` differs only in `type`.

``` javascript
{
  "type": "warehouse_stock.update",
  "created_at": "2026-12-15T09:12:44.512Z",
  "data": {
    "opr_code": "0",
    "stock_list_count": "3",
    "stock_list": [
      {
        "warehouse_id": "1600303267",
        "mk_id": "1600094857",
        "count_code": "PA-4020",
        "code": "150974832263",
        "title": "Apple",
        "unit": "kos",
        "amount": "12",
        "reserved_amount": "5",
        "free_amount": "7",
        "last_change": "15.12.2026"
      },
      {
        "warehouse_id": "1600004367",
        "mk_id": "1600094857",
        "count_code": "PA-4020",
        "code": "150974832263",
        "title": "Orange",
        "unit": "kos",
        "amount": "0",
        "reserved_amount": "0",
        "free_amount": "0"
      },
      {
        "warehouse_id": "1600303267",
        "mk_id": "1600094858",
        "count_code": "PA-4021",
        "code": "150974832264",
        "title": "Pineapple",
        "unit": "kos",
        "amount": "4",
        "lot_number": "L-2026-11",
        "exp_date": "31.12.2027",
        "reserved_amount": "1",
        "free_amount": "3"
      }
    ]
  }
}
```

`stock_list` fields:
| Field | Description |
|---|---|
| `warehouse_id` | MK warehouse id |
| `mk_id`, `count_code`, `code`, `title` | MK product identification |
| `unit` | unit of measure; `unit2` and `unit_factor` if the product has a second unit |
| `amount` | stock amount |
| `reserved_amount` | reserved amount (only if the company uses reservations) |
| `free_amount` | `amount - reserved_amount` (only if the company uses reservations; also minus safety stock if the company uses safety stock) |
| `lot_number`, `serial_number`, `exp_date`, `microlocation` | only if the stock has these values (`exp_date` as dd.MM.yyyy) |
| `status` | warehouse stock group (only if the company uses stock groups) |
| `last_change` | date of the last stock change (dd.MM.yyyy) |

* For every changed product you get **all active warehouses**, also those where the stock is 0. Rows with stock 0 have amounts `"0"` and no lot / serial / expiration date.
* If one product in one warehouse has stock with different lot numbers, serial numbers, expiration dates or microlocations, there is one row for each combination.

# 4. Request
`POST`, `Content-Type: application/json`, UTF-8 body.

``` javascript
{
  "type": "sales_order.update",
  "created_at": "2026-12-14T10:15:30.123Z",   // time of the change, ISO-8601 UTC
  "data": {
    // same as REST get_document for sales_order
  }
}
```

On delete, `data` contains only the order identification:
``` javascript
{
  "type": "sales_order.delete",
  "created_at": "2026-12-14T10:20:00.000Z",
  "data": {
    "mk_id": "1600123456",
    "count_code": "PN-2026-00123",
    "buyer_order": "WEB-98765"   // omitted if the order has no buyer order number
  }
}
```

# 5. Headers and signature
| Header | Value |
|---|---|
| `X-MetaKocka-Event` | event name, for example `sales_order.update`, `warehouse_stock.update`, `warehouse_reservation.update` |
| `X-MetaKocka-Id` | unique event id (UUID), the same on every retry |
| `X-Webhook-Timestamp` | unix time in seconds, when this attempt was sent |
| `X-Webhook-Signature` | HMAC-SHA256 signature, hex encoded (lowercase) |

`X-Webhook-Timestamp` and `X-Webhook-Signature` are sent only if a client secret is set for the endpoint.

## How to verify a request
1. Take the value of `X-Webhook-Timestamp`, a dot (`.`) and the raw request body exactly as received (UTF-8): `<timestamp>.<body>`. Do not parse the body and serialize it again, because the signature would no longer match.
2. Compute HMAC-SHA256 over this string, using your client secret as the key, and hex-encode the result.
3. Compare the result with `X-Webhook-Signature`. If they differ, reject the request. Use a constant-time comparison.
4. Check that `X-Webhook-Timestamp` is no more than **5 minutes** away from your current time. Reject older requests: this protects you against replayed requests. Keep your server clock synchronised (NTP).

The timestamp and signature are generated again on every delivery attempt, so retries (chapter 6) also pass the 5-minute check. The time of the original change is in `created_at` in the body.

# 6. Response, timeouts and retries
* Any HTTP **2xx** response means the event was delivered. The response body is not checked.
* Timeouts: connect 5 s, read 30 s. Reply quickly and do heavy processing asynchronously.
* HTTP **5xx**, **429**, a timeout or an unreachable endpoint means MK retries after 1 min, 5 min, 30 min, 2 h, 12 h and 24 h. After the last failed attempt the event is dropped, and "retry exhausted" is logged in WebHooks V2 - Zahtevki.
* Any other response (4xx except 429, 3xx) means the event is dropped without a retry.
* Retries are handled separately for each endpoint. A failing endpoint does not hold back new events or other endpoints.

# 7. IP allowlisting
If you want to restrict access to your endpoint by IP, ask MetaKocka support for the list of outgoing IP addresses.

# 8. Tutorial: test with webhook.site
1. Open https://webhook.site/ and copy "Your unique URL".
2. In MetaKocka, open Additional settings → API → WebHooks V2, add a new endpoint with this URL, select `sales_order`, generate a client secret and enable it.
3. Create or change a sales order in MetaKocka and save it.
4. Check webhook.site for the request: look at the headers and the body.
5. Check the log in MetaKocka under WebHooks V2 - Zahtevki.
