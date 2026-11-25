# API and Webhooks

QuantumBilling has a JSON API and outgoing webhooks for your own systems, such as an accounting package, a website checkout or an internal dashboard. This page summarises both. The full references are:

- [docs/api.md](https://github.com/phravins/QuantumBilling/blob/main/docs/api.md): every endpoint, scope and error;
- [docs/openapi.json](https://github.com/phravins/QuantumBilling/blob/main/docs/openapi.json): the OpenAPI document, version 1.4.0;
- [docs/webhooks.md](https://github.com/phravins/QuantumBilling/blob/main/docs/webhooks.md): events, signatures and retries.

## API

### Keys

- **An owner creates keys** under **Settings › API keys**.
- **A key belongs to one business.** It can never reach another business's records.
- **Each key has** a name, a set of scopes and an expiry: 30 days, 90 days, 1 year or never.
- **A key is shown once.** Only its fingerprint is stored, so if you lose a key, revoke it and create another.
- **Writes are audited.** Every write made with a key is in the audit log under that key, with the caller's IP address.
- **Server to server only.** Keep keys in your other system's server configuration, never in a web page, an app or a URL.

### Making a request

```
GET https://billing.example.com/api/v1/invoices
Authorization: Bearer qb_live_…
Accept: application/json
```

- **HTTPS only.** A plain-HTTP request is refused with `403 https_required`. Treat a key sent that way as exposed.
- **The key goes in the `Authorization` header only.** A key in the URL is refused with `400 key_in_url`.
- **No cookies and no CORS.** A browser can't call the API from a web page, by design.

### What you can do

| Resource | Read | Write |
| --- | --- | --- |
| Invoices | List, get | Create, cancel, record a payment, register an e-invoice (GST only) |
| Credit notes | List, get | Raise against an invoice |
| Clients | List, get | Create |
| Quotations | List, get | Create, send, accept, decline |
| E-way bills | List, get | None |

`GET /api/v1/me` works with any key. Each action needs its own scope, for example `invoices:read`, `invoices:payments` or `clients:write`.

### Rules worth knowing

- **Every `POST` needs an `Idempotency-Key` header**, such as a UUID.
  - Resending the identical request with the same key returns the original response and creates nothing twice.
  - This matters because each invoice uses up the next number in a statutory series.
- **Unknown fields are refused by name**, not silently ignored.
- **Amounts are integers in minor units.** Invoice, quotation and credit note responses include `currency_exponent`: 2 for most currencies and 3 for KWD, BHD and OMR.
- **Rate limits** are 600 reads and 60 writes per key per minute. Responses carry `x-ratelimit-*` headers.
- **Pagination.**
  - **Pages:** `page` and `per_page`, at most 100 per page.
  - **Cursors** for syncing: send `paginate=cursor`, then pass back `next_cursor`.
- **Errors** always have the shape `{"error": {"code", "message", "fields"}}`. Branch on `code`.
- **Records in the Bin** look the same as missing ones: `404 not_found`.

## Webhooks

### Setting up

An owner adds endpoints under **Settings › Webhooks**. Each endpoint has:

- an `https://` URL;
- a signing secret;
- a list of events.

### Events

Events are **thin**. They say what happened and to which record, and nothing more:

```json
{
  "id": "evt_Qm9yZXN0IGd1bXAgZmFj",
  "type": "invoice.paid",
  "created_at": "2026-10-30T14:05:11Z",
  "data": {"object": "invoice", "id": 42}
}
```

To get the record, call the API with a key from the same business. You then get the record as it is now, and never more than your key may read.

The events are:

| Area | Events |
| --- | --- |
| Invoices | `invoice.created`, `.updated`, `.paid`, `.cancelled`, `.e_invoice_generated`, `.e_invoice_failed` |
| Clients | `client.created`, `client.updated` |
| E-way bills | `e_way_bill.generated`, `e_way_bill.cancelled` |
| Credit notes | `credit_note.created` |
| Quotations | `quotation.created`, `.updated`, `.sent`, `.accepted`, `.declined`, `.converted` |
| Testing | `webhook.test` |

### Receiving them

- **Answer quickly.** Reply with any 2xx within 10 seconds, and do slow work afterwards.
- **Verify every delivery.**
  - Check that the `t=` timestamp in `x-quantumbilling-signature` is within 5 minutes of your clock.
  - Compute `HMAC-SHA256(secret, t + "." + raw_body)` and compare it with each `v1=` value in constant time.
- **Expect retries.** Failed deliveries are retried nine times over about a day, with the same body and the same event id, so de-duplicate on the id.
- **Endpoints can switch off.** A `410 Gone`, or ten failures in a row, switches the endpoint off, and the owners get a notification.
- **Rotating a secret** keeps the old one signing for 24 hours alongside the new one.
- **Internal addresses are refused.** Endpoints can't point at the server's own network, and redirects aren't followed.

The [webhooks guide](https://github.com/phravins/QuantumBilling/blob/main/docs/webhooks.md#verifying-a-delivery) has the exact verification steps.
