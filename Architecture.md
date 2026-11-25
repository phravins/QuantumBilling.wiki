# Architecture

A short orientation to the code. Read the full guides before you change anything a business owns:

- [Technical architecture](https://github.com/phravins/QuantumBilling/blob/main/docs/technical-architecture.md): requests, jobs, documents, security.
- [Database](https://github.com/phravins/QuantumBilling/blob/main/docs/database.md): every table, the storage types and the migrations.
- [Tech stack](https://github.com/phravins/QuantumBilling/blob/main/docs/tech-stack.md): each dependency and why it's there.
- [Development](https://github.com/phravins/QuantumBilling/blob/main/docs/development.md): repository map, Mix commands, tests.

## The big picture

```mermaid
flowchart LR
  user["Browser"] --> app["Phoenix app<br/>LiveView pages + REST API"]
  api["API clients"] --> app
  app --> db[("PostgreSQL<br/>public + biz_1, biz_2, …")]
  app --> jobs["Oban jobs"]
  jobs --> db
  jobs --> ext["IRP e-invoice · NIC e-way bill<br/>Razorpay · SMTP email · webhooks"]
  app --> pdf["Chromium<br/>invoice PDFs"]
```

- **One set of rules.** The LiveView pages and the REST API call the same context modules. An invoice follows the same rules however it's created.
- **Background jobs.** Oban runs scheduled and slow work in the same PostgreSQL database, so there is no separate queue service. This covers recurring invoices, emails, e-invoice registration, webhook deliveries and nightly clean-up.
- **PDFs** are printed by headless Chromium on the server.

## One schema per business

This is the rule that matters most.

| Where | What lives there |
| --- | --- |
| `public` | Accounts, sessions, memberships, invitations, the business registry, installation settings, API keys, rate limits, Oban jobs |
| `biz_1`, `biz_2`, … | One business's books: settings, clients, invoices, quotations, credit notes, e-way bills, recurring profiles, custom fields, templates, notifications, audit log, webhooks, compliance tasks |

Business tables have **no fixed schema prefix**. A process must choose its business first, with `Repo.put_business/1` or `Repo.with_business/2`. If it doesn't, the query raises `NoBusinessError`. That's deliberate: there is no fallback to a shared schema.

How each entry point chooses its business:

| Entry point | Where the business comes from |
| --- | --- |
| Browser requests and LiveViews | The session and the user's memberships |
| Public invoice and quotation links, Razorpay callbacks | The slug in the URL |
| API requests | The API key, which belongs to one business |
| Background jobs | The `business_id` the job was queued with |
| Daily sweeps | One job queued for each active business |

Process state isn't inherited. So:

- a `Task` must be given the business and select it itself;
- workers `use QuantumBilling.Worker`, not `use Oban.Worker`, and implement `process/1`.

The [multi-business model](https://github.com/phravins/QuantumBilling/blob/main/docs/technical-architecture.md#multi-business-model) section explains this in detail.

## Migrations

| Directory | Applies to |
| --- | --- |
| `priv/repo/migrations` | The `public` schema |
| `priv/repo/tenant_migrations` | Every business schema |

`mix ecto.migrate` runs the public migrations first. Then it runs `mix quantum_billing.migrate_businesses` for every registered business, archived ones included.

Generate a tenant migration with:

```bash
mix ecto.gen.migration add_something --migrations-path priv/repo/tenant_migrations
```

Two rules for tenant migrations:

- Never edit the tenant baseline migration. Existing businesses have already run it.
- Raw SQL must name its schema explicitly. Ecto's prefix doesn't rewrite SQL strings.

## Money

- **Amounts are integers in the currency's smallest unit.** That's 100 per unit for most currencies and 1000 for KWD, BHD and OMR. There are no floats.
- **Quantities and percentages are separate.** Quantities are decimals, and percentages are basis points.
- **Use the `Money` and `Currency` modules** for parsing, rounding and display. The [database guide](https://github.com/phravins/QuantumBilling/blob/main/docs/database.md#money-and-quantities) has the details.

## Where things are

| Path | What it holds |
| --- | --- |
| `lib/quantum_billing/` | Contexts, schemas, integration clients, workers, encryption, `Repo` |
| `lib/quantum_billing_web/` | Router, authentication, LiveViews, components, controllers, document renderers |
| `lib/mix/tasks/` | The business-schema migration task |
| `config/runtime.exs` | Reads `.env`, the database settings, keys and deployment settings |
| `assets/` | Tailwind v4 CSS and the LiveView JavaScript |
| `priv/repo/` | Migrations, tenant migrations, seeds |
| `test/` | Domain tests, web tests and test support |
| `docs/` | The maintained documentation, and `openapi.json` |

The project's Phoenix, LiveView, Ecto and HEEx conventions are in [`AGENTS.md`](https://github.com/phravins/QuantumBilling/blob/main/AGENTS.md).
