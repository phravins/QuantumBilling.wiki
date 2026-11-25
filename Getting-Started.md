# Getting Started

This page gets QuantumBilling running on your own computer. The complete guide, with the reasons behind each step, is [docs/getting-started.md](https://github.com/phravins/QuantumBilling/blob/main/docs/getting-started.md).

## 1. Install the prerequisites

| Tool | Version and use |
| --- | --- |
| Git | To get the source |
| Elixir and Erlang | Elixir 1.18.3 on Erlang/OTP 27. The project declares Elixir `~> 1.17`. |
| PostgreSQL | 16. Your database user must be able to create the dev and test databases. |
| Chromium or Chrome | For generating PDFs |
| OpenSSL | For generating keys (`mix phx.gen.secret` also works) |

If you use asdf or mise, run `asdf install` or `mise install` in the repository folder. It installs the versions pinned in `.tool-versions`.

**You don't need Node.js.** Mix downloads standalone Tailwind and esbuild binaries, so there is no `npm install` step.

## 2. Create your `.env`

Copy the template, but **only if `.env` doesn't exist yet**:

```bash
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env`.

Then fill in:

- `DB_USERNAME` and `DB_PASSWORD` for PostgreSQL. Also set `DB_HOSTNAME` and `DB_PORT` if the server isn't at `localhost:5432`.
- `SECRET_KEY_BASE`, `TOTP_ENCRYPTION_KEY` and `SECRETS_ENCRYPTION_KEY`. Use a different value for each, generated with `openssl rand -base64 48`.

> **Keep your keys.** On an installation that already has data, don't replace the encryption keys. Data stored with the old keys can't be read with new ones.

`.env` is ignored by Git. Never commit it.

## 3. Set up and start

The short way:

```bash
mix setup        # dependencies, database, migrations, seeds, assets
mix phx.server   # http://localhost:4000
```

Or step by step:

```bash
mix deps.get
mix ecto.create
mix ecto.migrate     # public migrations first, then every business schema
mix assets.setup
mix assets.build
mix phx.server
```

`iex -S mix phx.server` gives you an interactive shell alongside the server.

## 4. Sign in

There are two ways to get the first account.

**Seed it.** Add these to `.env` before you run seeds, and choose your own password (8 to 72 characters):

```dotenv
SEED_ADMIN_EMAIL=demo@example.test
SEED_ADMIN_USERNAME=demo
SEED_ADMIN_PASSWORD=
```

Then run `mix run priv/repo/seeds.exs`. You don't need this if you used `mix setup`, which already runs the seeds. Sign in at <http://localhost:4000/users/log-in> with the **email** and password.

**Register it.** On an empty database, the first person to register at `/users/register` becomes the owner of business 1. The confirmation email appears at <http://localhost:4000/dev/mailbox>. Anyone who registers after that needs an invitation.

The seed creates only the account and the company settings of business 1. It adds no clients or invoices, so you enter your own.

## Useful pages in development

| Path | What it shows |
| --- | --- |
| `/health` | Whether the database is reachable |
| `/dev/mailbox` | Emails the app would have sent |
| `/dev/dashboard` | Phoenix LiveDashboard |

## When something goes wrong

- **Restart the server after changing `.env`.** The server reads it only when it starts.
- **Migrations fail on a new business schema.** The PostgreSQL `pg_trgm` extension must be available. See the [database guide](https://github.com/phravins/QuantumBilling/blob/main/docs/database.md).
- **`NoBusinessError`.** Code touched business data without selecting a business first. See [Architecture](Architecture).
- **Emails don't reach `/dev/mailbox`.** Leave `SMTP_HOST` empty, and clear any `SMTP_HOST` your shell sets. A configured relay replaces the local mailbox.

## Next

- [Features](Features) walks through what to try first.
- [Contributing](Contributing) explains how to make your first change.
- The [business guide's suggested operating sequence](https://github.com/phravins/QuantumBilling/blob/main/docs/Business.md#17-suggested-operating-sequence) gives the order in which to set up a new business.
