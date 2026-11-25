# Glossary

The terms you'll meet in the code, the docs and the issues. The tax definitions are short explanations, not legal advice. For the exact rules, check the official sources or ask a tax professional.

## India GST

| Term | Meaning |
| --- | --- |
| **GST** | Goods and Services Tax, India's tax on supplies of goods and services |
| **CGST / SGST** | Central and State GST. Both are charged together on a supply within one state. |
| **IGST** | Integrated GST. It's charged instead of CGST and SGST on supplies between states, and on exports. |
| **Place of supply** | The state where a supply is treated as made. It decides whether CGST and SGST apply, or IGST. |
| **GSTIN** | The 15-character GST registration number. The first two digits are the state code, and the next ten are the PAN. |
| **HSN / SAC** | Classification codes: HSN for goods and SAC for services. Invoices show them and returns group by them. |
| **IRP** | Invoice Registration Portal, the government service that registers e-invoices |
| **IRN** | Invoice Reference Number, the unique reference the IRP returns along with a signed QR code. Until the portal is configured, QuantumBilling's IRNs are demo values. |
| **E-invoice** | A B2B invoice registered with the IRP |
| **E-way bill** | An electronic permit for moving goods, raised on Form GST EWB-01 |
| **Part A / Part B** | The two parts of an e-way bill. Part A holds the invoice and goods details, and Part B the vehicle. Each change of vehicle is a new Part-B update. |
| **GSTR-1** | The return of outward supplies (sales). QuantumBilling exports the file; it doesn't file it. |
| **GSTR-3B** | The summary return, filed with the tax payment |
| **LUT** | Letter of Undertaking. It lets an exporter supply without paying IGST. |
| **RCM** | Reverse charge mechanism: the recipient pays the GST instead of the supplier |
| **Composition scheme** | A simpler scheme for small taxpayers, who pay a flat rate on their turnover |
| **CMP-08** | The quarterly statement that a composition taxpayer files |
| **SEZ** | Special Economic Zone. Supplies to an SEZ are treated like exports. |
| **Cess** | An extra levy on certain goods on top of GST. QuantumBilling doesn't calculate it yet ([#95](https://github.com/phravins/QuantumBilling/issues/95)). |
| **TDS** | Tax deducted at source. It isn't implemented yet ([#95](https://github.com/phravins/QuantumBilling/issues/95)). |
| **ITC** | Input tax credit: GST paid on purchases, set off against the GST charged on sales. It isn't implemented yet ([#93](https://github.com/phravins/QuantumBilling/issues/93)). |
| **Rule 46(b)** | The CGST rule that limits an invoice number to 16 characters: letters, digits, `-` and `/` |

## VAT

| Term | Meaning |
| --- | --- |
| **VAT** | Value-added tax. QuantumBilling has presets for the UAE, Saudi Arabia, Bahrain, Oman, the UK and the 27 EU member states. |
| **Standard / reduced rate** | The country's main rate, and its lower rates for particular goods |
| **Zero-rated** | Taxable at 0%. The supply still counts as taxable. |
| **Exempt** | Outside VAT altogether |
| **Reverse charge** | The customer accounts for the VAT, for example on intra-EU B2B supplies |
| **TRN / VAT number** | The business's VAT registration number. Its format depends on the country. |
| **ZATCA** | Saudi Arabia's tax authority, which runs e-invoicing there. Support is proposed in [#94](https://github.com/phravins/QuantumBilling/issues/94). |

## Money

| Term | Meaning |
| --- | --- |
| **Minor units** | The smallest unit of a currency: paise, fils, baisa, pence or cents. Every amount is stored as a whole number of these. |
| **Exponent** | How many decimal places a currency has. It's 2 for most currencies and 3 for KWD, BHD and OMR, which is why those three have 1000 fils or baisa to the unit. |
| **Basis points (bp)** | Hundredths of a percent, used for rates. 1800 bp is 18%. |

## QuantumBilling

| Term | Meaning |
| --- | --- |
| **Business** | One set of books, with its own `biz_N` schema, settings, number series and team |
| **Installation** | One running copy of QuantumBilling. It can hold many businesses. |
| **Membership** | A user's link to a business, with a role |
| **Owner / Staff** | The two roles. Owners manage settings, the team, API keys, webhooks and backups. Staff do the billing. |
| **Scope** (`current_scope`) | The signed-in user and their selected membership. The code passes it to the context functions. |
| **Slug** | A business's short name in public URLs, such as payment links and callbacks |
| **Tenant migration** | A migration that runs in every business schema (`priv/repo/tenant_migrations`) |
| **Sweep** | A daily job that queues one job for each active business |
| **Snapshot** | The copy of the client and company details stored on a document when it's made |
| **Bin** | Where deleted records go before they're deleted for good. They can be restored from it. |
| **Demo mode** | IRNs and e-way bills that are produced locally because no government portal is configured. They're labelled wherever they appear. |
| **Idempotency key** | A header that makes an API write safe to retry without creating a duplicate |
| **Thin webhook** | A webhook event that names only the record that changed. The receiver fetches the record through the API. |
| **WoCS** | Winter of Code Social, the contribution programme. See [Contributing](Contributing). |
