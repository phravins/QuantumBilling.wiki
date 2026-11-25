# Roadmap and Limits

## What it doesn't do yet

This is a summary of the business guide's [current implementation limits](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#18-current-implementation-limits), which is the maintained list.

- **Government portals run in demo mode until configured.** IRNs and e-way bills are produced locally, they're labelled as demo, and nothing is filed.
- **Returns aren't filed.** GSTR-1 is an export file, and returns are marked as filed by hand. Compliance dates and HSN rates are built into the app.
- **It isn't full accounting.** There's no:
  - Cess or TDS;
  - purchase bills or input tax credit;
  - general ledger;
  - bank reconciliation;
  - inventory.
- **Payments.** An invoice is either Paid or unpaid, with no partial payments, refunds or fees. Online payment works for INR only.
- **VAT.** It covers invoicing, rates, credit notes and reports. There's no VAT return filing, no VAT e-invoicing and no currency conversion.
- **Three-decimal currencies.** KWD, BHD and OMR work only under VAT. So a business in Kuwait, which has no VAT, can't be set up yet.
- **Custom fields** extend the six existing record types. You can't create new record types or fields that link to another record.
- **Quotations** can't be converted, edited or deleted through the API.
- **A business can be archived, but not deleted.**

## Open work

This list is grouped by area as of **25 November 2026**. The [issues page](https://github.com/phravins/QuantumBilling/issues) is the live list. Claim an issue by commenting on it, as [Contributing](Contributing) explains.

### Money, tax and accounting

| Issue | | Level |
| --- | --- | --- |
| [#90](https://github.com/phravins/QuantumBilling/issues/90) | Dashboard, reports and client balances add up invoices in different currencies | 3 |
| [#93](https://github.com/phravins/QuantumBilling/issues/93) | Purchase bills and input tax (GST input tax credit, VAT input tax) | 3 |
| [#95](https://github.com/phravins/QuantumBilling/issues/95) | The Cess and TDS switches in Settings → Tax do nothing | 2 |
| [#79](https://github.com/phravins/QuantumBilling/issues/79) | Reverse charge (RCM) totals, API and reports | 3 |
| [#24](https://github.com/phravins/QuantumBilling/issues/24) | Record partial payments against an invoice | 3 |
| [#89](https://github.com/phravins/QuantumBilling/issues/89) | Verify the EU preset VAT rates against official sources | 2 |

### Billing workflow

| Issue | | Level |
| --- | --- | --- |
| [#91](https://github.com/phravins/QuantumBilling/issues/91) | Saved products and services for invoice lines | 3 |
| [#92](https://github.com/phravins/QuantumBilling/issues/92) | Client statements and an ageing report | 3 |
| [#44](https://github.com/phravins/QuantumBilling/issues/44) | Paid, cancelled and e-invoiced invoices can still be edited | 1 |
| [#81](https://github.com/phravins/QuantumBilling/issues/81) | Recurring billing: failure loops, circuit breaker and alerts | 3 |
| [#20](https://github.com/phravins/QuantumBilling/issues/20) | A recurring profile with no valid items bills a hard-coded ₹100 line | 2 |

### Country compliance

| Issue | | Level |
| --- | --- | --- |
| [#94](https://github.com/phravins/QuantumBilling/issues/94) | Saudi Arabia: ZATCA e-invoicing QR code and Arabic invoices | 3 |
| [#60](https://github.com/phravins/QuantumBilling/issues/60) | The 24-hour e-invoice (IRN) cancellation workflow | 3 |
| [#80](https://github.com/phravins/QuantumBilling/issues/80) | E-way bill expiry, the validity extension and IST midnight | 3 |

### Payments

| Issue | | Level |
| --- | --- | --- |
| [#96](https://github.com/phravins/QuantumBilling/issues/96) | Online payments for AED, SAR, GBP, EUR and USD invoices (Stripe) | 3 |
| [#33](https://github.com/phravins/QuantumBilling/issues/33) | A Razorpay webhook that fails once is never retried | 3 |
| [#34](https://github.com/phravins/QuantumBilling/issues/34) | One payment can send two receipts and two `invoice.paid` webhooks | 2 |
| [#53](https://github.com/phravins/QuantumBilling/issues/53) | Two "Pay now" clicks can leave an invoice unpayable online | 2 |
| [#45](https://github.com/phravins/QuantumBilling/issues/45) | A binned invoice keeps its payment link open | 1 |

### Security and privacy

| Issue | | Level |
| --- | --- | --- |
| [#58](https://github.com/phravins/QuantumBilling/issues/58) | Staff can change the GSTIN, PAN and legal name, rewind numbering and delete invoices | 3 |
| [#26](https://github.com/phravins/QuantumBilling/issues/26) | Let users delete their own account (DPDP right to erasure) | 3 |
| [#27](https://github.com/phravins/QuantumBilling/issues/27) | Keep security and processing logs for a year (DPDP Rules 2025) | 2 |
| [#54](https://github.com/phravins/QuantumBilling/issues/54) | Staff can change the bank account printed on every invoice | 2 |
| [#56](https://github.com/phravins/QuantumBilling/issues/56) | Inviting an existing account adds that person without asking them | 2 |
| [#55](https://github.com/phravins/QuantumBilling/issues/55) | The client import's zip-bomb guard trusts the declared size | 2 |
| [#48](https://github.com/phravins/QuantumBilling/issues/48) | The sign-up page shows the SMTP server details | 2 |
| [#46](https://github.com/phravins/QuantumBilling/issues/46) | Password reset has no rate limit and leaks which emails exist | 1 |

### PDFs and performance

| Issue | | Level |
| --- | --- | --- |
| [#47](https://github.com/phravins/QuantumBilling/issues/47) | Public links have no rate limit, and each PDF starts a new Chromium | 1 |
| [#66](https://github.com/phravins/QuantumBilling/issues/66) | Public PDF routes should return 503 when the renderer is busy | 1 |
| [#68](https://github.com/phravins/QuantumBilling/issues/68) | A separate rate-limit bucket for public documents | 1 |
| [#65](https://github.com/phravins/QuantumBilling/issues/65) | Email attachments should wait for a render slot | 2 |
| [#67](https://github.com/phravins/QuantumBilling/issues/67) | Chromium keeps running after a PDF render times out | 2 |

### API, webhooks and interface

| Issue | | Level |
| --- | --- | --- |
| [#21](https://github.com/phravins/QuantumBilling/issues/21) | Credit note custom fields in the REST API | 2 |
| [#29](https://github.com/phravins/QuantumBilling/issues/29) | Webhooks for bin, restore and permanent delete | 2 |
| [#49](https://github.com/phravins/QuantumBilling/issues/49) | Error messages show raw Elixir terms | 2 |
| [#52](https://github.com/phravins/QuantumBilling/issues/52) | "More actions" menus with a keyboard and screen reader | 2 |

### Project tooling and docs

| Issue | | Level |
| --- | --- | --- |
| [#16](https://github.com/phravins/QuantumBilling/issues/16) | Issue and pull request templates | 1 |
| [#18](https://github.com/phravins/QuantumBilling/issues/18) | A docker-compose.yml for local PostgreSQL 16 | 1 |
| [#19](https://github.com/phravins/QuantumBilling/issues/19) | GitHub Actions CI that runs the precommit checks | 2 |
| [#51](https://github.com/phravins/QuantumBilling/issues/51) | The docs wrongly say backup restore has no owner check | 2 |

### C4GT Community

These issues belong to the C4GT programme, not WoCS:

- [#39](https://github.com/phravins/QuantumBilling/issues/39): a "Copy" button for the payment link;
- [#40](https://github.com/phravins/QuantumBilling/issues/40): keep public invoice pages out of search engines;
- [#41](https://github.com/phravins/QuantumBilling/issues/41): warn when an invoice takes a client over their credit limit;
- [#42](https://github.com/phravins/QuantumBilling/issues/42): automatic payment reminder emails.
