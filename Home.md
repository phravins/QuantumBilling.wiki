<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/phravins/QuantumBilling/main/docs/assets/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/phravins/QuantumBilling/main/docs/assets/logo-light.svg" alt="QuantumBilling" width="340">
  </picture>
</p>

**Free, open-source billing for small and medium businesses.** QuantumBilling raises India GST invoices, e-invoices and e-way bills, or VAT invoices for the UAE, Saudi Arabia, Bahrain, Oman, the UK and the EU. It runs on a server you control, and your records stay in your own PostgreSQL database.

It's built with Elixir and Phoenix LiveView and released under the MIT licence. It's a community project under [OSWORKS](https://osworks.in) and part of **Winter of Code Social 2026**.

![The QuantumBilling dashboard: invoices issued, tax liability, receivables, GST by month, invoices by status, top clients and the compliance calendar](https://raw.githubusercontent.com/phravins/QuantumBilling/main/docs/assets/screenshots/dashboard.png)

> **This wiki is a map.** The detailed guides live in the repository's [`docs/`](https://github.com/phravins/QuantumBilling/tree/main/docs) folder and change along with the code. Each page here gives a summary and links to the right section of those guides. If the wiki and the docs disagree, the docs are right. Please open an issue so the wiki can be fixed.

## Start here

| I want to… | Read |
| --- | --- |
| Find out what it does | [Features](Features) |
| Run it on my own computer | [Getting Started](Getting-Started) |
| Contribute code or docs | [Contributing](Contributing) |
| Understand how the code is organised | [Architecture](Architecture) |
| Connect another system to it | [API and Webhooks](API-and-Webhooks) |
| Run it on a server | [Deployment](Deployment) |
| Know what it can't do yet | [Roadmap and Limits](Roadmap-and-Limits) |
| Look up a tax or project term | [Glossary](Glossary) |
| Get a quick answer | [FAQ](FAQ) |

## At a glance

| | |
| --- | --- |
| **Version** | v0.1.0 (the `version` in [`mix.exs`](https://github.com/phravins/QuantumBilling/blob/main/mix.exs)) |
| **Runtime** | Elixir 1.18.3 / Erlang OTP 27, Phoenix 1.8, LiveView 1.2, PostgreSQL 16, Oban 2.24 |
| **Tax** | India GST (CGST, SGST, IGST), or VAT for the UAE, Saudi Arabia, Bahrain, Oman, the UK and the 27 EU member states |
| **Currencies** | INR, AED, SAR, QAR, KWD, BHD, OMR, GBP, EUR, USD |
| **API** | REST under `/api/v1` with scoped keys, OpenAPI document 1.4.0, and signed webhooks |
| **PDFs** | Headless Chromium on the server |
| **Hosting** | One OTP release behind a TLS reverse proxy. It needs no Redis and no separate worker service. |
| **Licence** | [MIT](https://github.com/phravins/QuantumBilling/blob/main/LICENSE) |

## Demo

There's an [11-minute walkthrough video](https://github.com/phravins/QuantumBilling/blob/main/docs/assets/Video/QuantumBilling.mp4?raw=true). It shows how to create a business, fill in the company details and bill a client.

## Links

- [Repository](https://github.com/phravins/QuantumBilling)
- [Documentation index](https://github.com/phravins/QuantumBilling/blob/main/docs/README.md)
- [Open issues](https://github.com/phravins/QuantumBilling/issues)
- [Beginner issues (`level 1`)](https://github.com/phravins/QuantumBilling/issues?q=is%3Aissue+is%3Aopen+label%3A%22level+1%22)
- [CONTRIBUTING.md](https://github.com/phravins/QuantumBilling/blob/main/CONTRIBUTING.md)
- [Code Social Discord](https://discord.gg/MSTNyRSPYW): the QuantumBilling post in **#find-a-project**

## Questions

Email [phravin@icloud.com](mailto:phravin@icloud.com) with any questions about QuantumBilling.

- **Contributing questions:** ask on the issue or on Discord, so others can learn from the answers.
- **Security problems:** report them privately from the repository's **Security** tab.
