# FAQ

## Is it free?

Yes. QuantumBilling is open source under the [MIT licence](https://github.com/phravins/QuantumBilling/blob/main/LICENSE). You run it on your own server, and your data stays in your own database.

## Does it file my GST returns?

No.

- **GSTR-1:** it produces the export file. You mark a return as filed yourself.
- **Compliance dates and HSN rates** are built into the app. They don't come live from the GST portal.

## Are the IRNs and e-way bills real?

Not until you configure the government portals. Until then they're **demo results**: generated locally, labelled as demo wherever they appear, and never filed.

- **Settings → Integrations** shows the mode each portal is in.
- [Configuration → Government portal clients](https://github.com/phravins/QuantumBilling/blob/main/docs/configuration.md#government-portal-clients) explains how to connect them.

## Which countries and currencies does it support?

**Tax:**

- India GST;
- VAT for the UAE, Saudi Arabia, Bahrain, Oman, the UK and the 27 EU member states.

**Currencies:** INR, AED, SAR, QAR, KWD, BHD, OMR, GBP, EUR and USD.

KWD, BHD and OMR have three decimal places and work only under VAT. That means a business in Kuwait, which has no VAT, can't be set up yet.

## Can customers pay online?

For **INR** invoices, yes: through Razorpay payment links or a direct UPI QR code. Online payment for the other currencies is proposed in [#96](https://github.com/phravins/QuantumBilling/issues/96).

## Can it record part of a payment?

Not yet. An invoice is either Paid or unpaid. Partial payments are proposed in [#24](https://github.com/phravins/QuantumBilling/issues/24).

## Can I run several businesses?

Yes. One installation holds any number of businesses, each in its own database schema. You can belong to several businesses and switch between them, which suits an accountant who looks after many clients.

## Who can do what?

There are two roles:

- **Owners** manage the settings, team, API keys, webhooks and backups.
- **Staff** do the day-to-day billing.

An owner can make two-factor sign-in mandatory for everyone.

## How do I back up my data?

There are two ways:

- **A JSON export for each business**, from the app. It's a selective backup of that business's data.
- **A full PostgreSQL backup** of the whole installation, together with the uploads folder and your encryption keys.

[Deployment → Backups and recovery](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md#backups-and-recovery) explains both.

## Do I need Node.js, Redis or a separate job server?

No.

- **Assets:** Mix downloads standalone Tailwind and esbuild binaries.
- **Background jobs:** they run on Oban inside the app, using the same PostgreSQL database.

## What does it need to make PDFs?

Chromium or Chrome on the server.

## Can I connect my own systems?

Yes:

- a REST API with scoped keys;
- signed webhooks.

See [API and Webhooks](API-and-Webhooks).

## I found a bug. What should I do?

Check the [open issues](https://github.com/phravins/QuantumBilling/issues), then open a new one with the steps to reproduce it.

**For a security problem, don't open a public issue.** Report it privately from the repository's **Security** tab.

## Who do I ask about something else?

Email [phravin@icloud.com](mailto:phravin@icloud.com).

## How do I start contributing?

See [Contributing](Contributing). In short:

1. Register for Winter of Code Social.
2. Pick an issue and comment on it.
3. Wait to be assigned.
4. Run `mix precommit` before you open your pull request.
