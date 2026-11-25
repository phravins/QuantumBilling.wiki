# Contributing

First-time contributors are welcome. This page is a summary. The rules that reviewers apply are in [CONTRIBUTING.md](https://github.com/phravins/QuantumBilling/blob/main/CONTRIBUTING.md), so read it before your first pull request.

## Winter of Code Social 2026

QuantumBilling is a project in [Winter of Code Social](https://woc.codesocial.tech) 2026.

1. **Register** at [woc.codesocial.tech](https://woc.codesocial.tech) before your first pull request. Merged pull requests from people who haven't registered don't earn points.
2. **Pick an issue** labelled `level 1`, `level 2` or `level 3`. For a first contribution, start with a [`level 1` issue](https://github.com/phravins/QuantumBilling/issues?q=is%3Aissue+is%3Aopen+label%3A%22level+1%22).
3. **Comment on the issue** to ask for it, and say briefly how you plan to solve it.
4. **Wait until a maintainer or mentor assigns it to you** before you start.
   - If there's no update from you for about a week, the issue may be given to someone else.
   - For a big issue, say in your comment which part you're taking.
5. **Fork, branch from `main`, make the change, run the checks**, and open a pull request against `main` with `Closes #<number>`.

### Points

Maintainers and mentors add the labels. Each merged pull request gets `wocs` and one level:

| Label | Points |
| --- | --- |
| `level 1` | 2 |
| `level 2` | 5 |
| `level 3` | 11 |

The level is final once the pull request is merged.

Issues labelled **C4GT Community** belong to a different programme, and they don't earn WoCS points.

### Getting help

Ask on the issue itself, or in the QuantumBilling post in **#find-a-project** on the [Code Social Discord](https://discord.gg/MSTNyRSPYW). Please don't use private messages, so that others can learn from the answers.

## AI policy

AI tools are allowed, with these limits:

- **Understand every line you submit.** If you can't explain your change in review, it won't be merged.
- **Say how you used AI** in the pull request description. "None" is fine too.
- **You're responsible for correctness.** Test the change and run the checks. Generated code that breaks a data rule is treated like any other code that does.
- **No bulk generated changes:** no large rewrites, no mass reformatting, and no pull requests that don't solve a real issue.

## Before you write code

- **For anything bigger than a small fix, open or discuss an issue first.** This applies especially to new features, schema changes, new dependencies, and anything that touches money, tax or permissions.
- **Get the app running** with [Getting Started](Getting-Started).
- **Read the guide for the area you're changing.** For anything a business owns, read [Architecture](Architecture) and the [database guide](https://github.com/phravins/QuantumBilling/blob/main/docs/database.md).

## Making a change

1. **One branch per change.** Keep it focused: a fix and an unrelated refactor are two pull requests.
2. **Write a test** for the behaviour you changed.
3. **Update the docs** the change affects.
4. **Write commit messages** that start with the kind of change, in the imperative:

   ```
   Fix: Clients Export downloading a tax summary
   Add: client import from CSV/Excel
   Clean: remove unused functions and dead tests
   ```

   Use the message body for the *why*.

## Checks

There's no CI yet, so reviewers rely on you having run these. Say in your pull request that you did.

```bash
mix precommit
```

This runs these steps, and it must finish clean:

- compiles with warnings as errors;
- drops unused locked dependencies;
- formats the code;
- runs the whole test suite.

It can change files, so review and commit what it changes.

**When to run Sobelow too.** For changes to request handling, authentication, uploads, redirects or raw SQL, also run [Sobelow](https://github.com/nccgroup/sobelow):

```bash
mix archive.install hex sobelow   # once
mix sobelow --config
```

Some tests guard the whole project. If one fails, fix the cause, not the test:

| Test | Fails when |
| --- | --- |
| `TenantIsolationTest`, `API.TenancyTest` | One business can reach another's records |
| `ScopesTest` | An API route is added without a scope check |
| `OpenAPITest` | `docs/openapi.json` no longer matches the API |
| `WebhooksOutgoingTest` | A webhook event type has nothing publishing it |
| `DependencyFloorTest` | A dependency drops below its first release without a known vulnerability |
| `DocsVersionTest` | The README or the docs index stops naming the release version |

## The rules that protect the data

Short versions. The [full rules](https://github.com/phravins/QuantumBilling/blob/main/CONTRIBUTING.md#rules-that-protect-the-data) have the reasons and examples.

- **Every business's data stays in its own schema.** Select the business explicitly in every process.
- **Check roles on the server**, in every route, LiveView event and API action, not only by hiding buttons.
- **Never take server-decided fields from input.** Values like `user_id`, the business, status and numbers are set in code, never cast from params.
- **Money is integer minor units** in the record's currency, handled through the `Money` APIs. No floats.
- **The API** accepts only the fields it lists, and returns only the fields its JSON views name.
- **Outbound requests** use `Req` and the URL guard. Webhooks stay thin.
- **Secrets and personal data** stay encrypted and out of logs.
- **Ask before adding a dependency.**

## Your pull request

Cover these in the description:

- **What and why**, and link the issue.
- **How you tested it.** Confirm that `mix precommit`, and Sobelow if relevant, ran clean.
- **Screenshots** for visible changes, checked against the [accessibility checklist](https://github.com/phravins/QuantumBilling/blob/main/ACCESSIBILITY.md#contributor-checklist).
- **Migrations:** public or tenant, whether they change existing data, and how to roll back.
- **Configuration:** new or changed environment variables.
- **Security and data impact:** who can now do or see something they couldn't before. "None" is a fine answer when it's true.
- **How you used AI.**

Push review fixes to the same branch. Don't open a new pull request for them.

## Security problems

**Don't open a public issue** for a security problem. Use the repository's **Security** tab and choose **Report a vulnerability**. The steps are in [Reporting a vulnerability](https://github.com/phravins/QuantumBilling/blob/main/CONTRIBUTING.md#reporting-a-vulnerability).
