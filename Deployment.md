# Deployment

How to run QuantumBilling for real. This page is an overview. The step-by-step guides are:

- [docs/deployment.md](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md): releases, Docker Compose, systemd, nginx, upgrades, backups;
- [docs/configuration.md](https://github.com/phravins/QuantumBilling/blob/main/docs/configuration.md): every environment variable and secret.

## What you're running

```mermaid
flowchart LR
  Browser[Browser] --> Proxy[TLS reverse proxy]
  Proxy --> App[Phoenix / LiveView release]
  App --> DB[(PostgreSQL 16)]
  App --> Uploads[Persistent uploads]
  Jobs[Oban workers in the release] --> DB
  Jobs --> Providers[SMTP / payment / portal / webhook services]
```

- **One OTP release** serves the web app and the API, and runs the background jobs.
- **PostgreSQL 16** holds everything, including the job queue. You don't need Redis, a separate worker service or an object store.
- **Chromium** on the server prints the PDFs.
- **A persistent uploads folder** holds logos and other design assets.
- **A TLS reverse proxy** such as nginx sits in front. The repository doesn't configure it for you.

> **Never expose the app's port directly.** The app trusts `x-forwarded-proto`, so the proxy must overwrite that header on every request.

## Ways to deploy

- **[Docker Compose](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md#docker-compose).** Configure it, start it, then seed. Migrations run before the new app starts.
- **[A release as a service](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md#run-as-a-service).** Run it under systemd, with an environment file and an [nginx configuration](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md#reverse-proxy-nginx).

## Configuration you'll need

| What | Notes |
| --- | --- |
| Database credentials | `DB_*` variables |
| `SECRET_KEY_BASE`, `TOTP_ENCRYPTION_KEY`, `SECRETS_ENCRYPTION_KEY` | **Required.** Back them up, because losing an encryption key makes stored secrets unreadable. |
| SMTP | For invoices, invitations and security emails |
| Razorpay | Optional. For online payment of INR invoices. |
| Government portals (IRP, NIC e-way bill) | Optional. Without them, IRNs and e-way bills stay in demo mode. |
| Google Calendar | Optional. For syncing compliance dates. |

The [settings versus environment secrets](https://github.com/phravins/QuantumBilling/blob/main/docs/configuration.md#settings-versus-environment-secrets) section explains what goes in the environment and what goes in the app's Settings.

## Upgrading

1. **Back up first**: the database, the uploads folder and the keys.
2. **Run the migrations.** `mix ecto.migrate`, or the release's migrate command, applies the public migrations and then every business schema.
3. **Start the new release.**

The guide's [migration and upgrade process](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md#migration-and-upgrade-process) covers rollback limits and what a version change means.

## Keeping it healthy

- **Health check.** `GET /health` returns `{"status":"ok","database":"ok"}`, or 503 if the database is down. It checks only the database connection.
- **Logs.** The release writes logs to standard output, for example `journalctl -u quantum_billing`. Slow queries are logged above `SLOW_QUERY_MS`.
- **Background jobs** are retried, and old jobs are pruned. See [background jobs and retention](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md#background-jobs-and-retention).
- **Hardening.** The guide's [security hardening](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md#security-hardening) section covers the database, host and network, secrets and monitoring.

## Backups

- **The full backup** is a PostgreSQL dump of the whole database, plus the uploads folder and the keys. Restore from this one.
- **The per-business JSON export** comes from the app. It's a selective copy of one business's data, not the whole installation.

See [backups and recovery](https://github.com/phravins/QuantumBilling/blob/main/docs/deployment.md#backups-and-recovery).
