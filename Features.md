# Features

A tour of what QuantumBilling does, by area. Each heading links to the matching section of the [business guide](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md), which has the exact rules.

## Businesses and people

- **Several businesses on one installation.** Each business keeps its books in a separate PostgreSQL schema. An accountant can run many clients' businesses from one login and switch between them. ([§2](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#2-business-account-and-customer-boundaries))
- **Owner and Staff roles, and invitations.** Owners control settings, keys, webhooks, the team and backups. Staff do the day-to-day billing. ([§3](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#3-people-roles-and-sign-in))
- **Two-factor sign-in (TOTP).** It's optional, and an owner can make it mandatory for everyone.

## Tax and currencies

- **India GST or VAT.** Each business picks one regime. ([Tax regime](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#tax-regime-india-gst-or-vat))
  - **GST:** the app works out CGST and SGST, or IGST, from the place of supply.
  - **VAT:** there are preset rates for the UAE, Saudi Arabia, Bahrain, Oman, the UK and the 27 EU member states. Standard, reduced, zero-rated, exempt and reverse-charge rates are included where they apply.
  - **Under VAT, the India-only features are hidden:** e-invoices, e-way bills, GSTR-1, the HSN finder and the GST calendar.
- **Ten currencies:** INR, AED, SAR, QAR, KWD, BHD, OMR, GBP, EUR and USD.
  - KWD, BHD and OMR have three decimal places, and they work only under VAT.
  - Amounts are stored as whole numbers of the smallest unit (paise, fils, cents), never as floating point.

## Clients

A directory with GSTIN or VAT number, contacts, addresses, credit limit, opening balance and outstanding amount. Clients can be imported from CSV or Excel and exported. ([§5](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#5-client-directory))

## Invoices and quotations

([§6](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#6-prepare-and-issue-an-invoice))

- **Numbered series.**
  - Each invoice takes the next number in the same database transaction that saves it.
  - GST numbers are kept within the 16-character limit, and Settings previews the next number as you type.
- **Snapshots.** An invoice keeps a copy of the client and company details from when it was made. Later edits to Settings don't change invoices that were already issued.
- **Statuses:** Draft, Pending E-Invoice, E-Invoice Generated, E-Invoice Failed, Paid, Credited (credit notes cleared the amount owed) and Cancelled.
- **Quotations.** The client can accept or decline a quotation on its own link, and an accepted quotation turns into an invoice.
- **The Bin.** Deleted records go to the Bin first, and can be restored from it. ([§16](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#16-bin-restoration-and-backup))

## Credit and debit notes

Credit and debit notes are raised against an invoice. They follow that invoice's tax regime and have their own number series. ([§11](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#11-credit-and-debit-adjustments))

## Getting paid

([§7](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#7-customer-delivery-and-payment))

- **Email** with the PDF attached.
- **A public invoice page** for each customer.
- **For INR invoices:** Razorpay payment links or a direct UPI QR code.

## India compliance

- **E-invoices.** Registration with the government's Invoice Registration Portal (IRP), which returns an IRN and a signed QR code. ([§8](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#8-e-invoice-registration-and-exports))
- **E-way bills** on Form GST EWB-01, with Part-B updates for each change of vehicle. ([§9](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#9-goods-movement-and-e-way-bills))
- **The GSTR-1 export**, a file for the monthly return of sales. ([§12](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#12-dashboard-exports-and-return-data))
- **An HSN/SAC finder** and a **compliance calendar** with your own reminders and Google Calendar sync. ([§13](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#13-compliance-calendar-and-hsnsac-reference))

> IRNs and e-way bills are **demo results** until you configure the government portals. They're labelled as demo wherever they appear, and nothing is filed.

## Recurring billing

Monthly, quarterly and annual profiles raise invoices on a daily schedule and email the PDF. ([§10](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#10-recurring-billing))

## Invoice designer

The designer has starting designs and controls for:

- type, spacing and page size;
- layout blocks, logo and frame;
- letterhead and watermark;
- payment details and printable custom fields.

It shows a live preview as you change them. ([§14](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#14-invoice-designs-and-branding))

## Custom fields

Owners can add eleven field types to six record types:

- clients;
- invoices;
- invoice lines;
- credit notes;
- e-way bills;
- recurring profiles.

A field can show as a list column or a filter, print on invoices and pass through the API. ([Custom fields](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#custom-fields))

## Reports and data

- **A dashboard** with invoices issued, tax liability, receivables, tax by month, invoices by status and top clients.
- **CSV exports:** a sales register and a tax summary.
- **A JSON backup and restore** for each business.
- **An audit log** of every change: who made it, when, and from where. ([§15](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#15-notifications-audit-trail-and-integration-events))

## Integrations

- **A REST API** with scoped keys and idempotent writes.
- **Signed outgoing webhooks.**
- **Google Calendar sync** for compliance dates.

See [API and Webhooks](API-and-Webhooks).

## Security

- A nonce-based Content Security Policy.
- Rate limits.
- Security alert emails.
- Encrypted secrets.
- Outbound requests that are checked against internal network addresses.

The [architecture guide](https://github.com/phravins/QuantumBilling/blob/main/docs/technical-architecture.md#security-and-operational-controls) covers the controls in detail.

Every page also has a **dark theme**. It follows the system setting, or the choice in Settings → Preferences.

What QuantumBilling doesn't do yet is listed on [Roadmap and Limits](Roadmap-and-Limits).
