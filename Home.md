# Fieldline wiki

Fieldline is the system of record for field jobs: installs, construction, splicing, locates and repairs, followed from dispatch to the crew in the field to billing.

Fieldline is one Go binary that serves the web pages, the API and the background workers, on PostgreSQL with PostGIS. Its Vue 3 pages are built into that binary. Job types, workflows and forms are set up in the browser, not in code, and other systems connect through the API, signed webhooks and inbound integrations.

## Who it is for

| Audience | What they do in Fieldline |
|---|---|
| **Dispatchers** | Create jobs, book crews on the board, move bookings, plan routes, review time and materials. |
| **Field technicians** | Work their crew's bookings on a phone, including offline: steps, checklists, forms, photos, notes, time. |
| **Office staff** | Find and update jobs, handle holds and tasks, import jobs from a spreadsheet, print work orders. |
| **Admins** | Set up the company, people, crews, workflows, forms, file storage and outbound destinations. Run backups and upgrades. |
| **Integrators** | Connect other systems: send signed messages in, receive signed webhooks out, read the change feed, call the REST API. |

## Start here

Pick the path for your role. Every page is also listed in the sidebar.

- **Dispatcher:** [Getting started](getting-started), then [Dispatch](dispatch) and [Work orders](work-orders).
- **Field technician:** [Field app](field-app). Your admin sets up your sign-in.
- **Office staff:** [Work orders](work-orders), then [Dispatch](dispatch).
- **Admin, first install:** [Getting started](getting-started), [Installation](installation), [Configuration](configuration), then [People and crews](people-and-crews).
- **Admin, running it:** [Admin tasks](admin-tasks), [Operations](operations), [Security](security), [Troubleshooting](troubleshooting).
- **Integrator:** [API](api), [Integrations](integrations), [Operations](operations#send-events-to-another-system) for outbound webhooks, [Security](security).
- **Developer:** [Architecture](architecture), [Development](development), [Releases and versioning](releases-and-versioning).

## All pages

**Getting started**

- [Getting started](getting-started): from a fresh clone to a first job.
- [Installation](installation): building the binary, configuration, migrations, seeding, running behind a reverse proxy.

**User guides**

- [Dispatch](dispatch): the board, creating jobs, booking crews, routes, time and material review.
- [Work orders](work-orders): finding jobs, importing and exporting CSV, the job page.
- [Field app](field-app): the phone app for crews, offline use, installing it.
- [People and crews](people-and-crews): companies, departments, people, passwords, sign-in codes, crews, calendar links.
- [Workflows and forms](workflows-and-forms): workflows, job types, forms, T&M codes.
- [Admin tasks](admin-tasks): backups, upgrades, roles and permissions.

**Integrations**

- [Integrations](integrations): inbound integrations, mappings, signed messages, pull mode, replay.
- [Integrations roadmap](integrations-roadmap): proposed integrations, not built yet.

**Operations**

- [Operations](operations): SLA reports, file storage, outbound webhooks, action targets, email, address lookup, backups.
- [Configuration](configuration): every environment variable, with its default.
- [Security](security): sign-in, roles, encrypted secrets, outbound network rules, signed webhooks, rate limits, the event log.

**Developers**

- [API](api): service clients, tokens, retries, webhooks, the change feed.
- [Architecture](architecture): how the parts fit together.
- [Development](development): repository map, local checks, test suites, CI, changing the API.
- [Releases and versioning](releases-and-versioning): SemVer, the changelog, cutting a release.

**Reference**

- [Decisions and known gaps](decisions-and-known-gaps): decisions made, what is not finished, ideas for later.
- [Troubleshooting](troubleshooting): common problems and what to do.
- [Glossary](glossary): the terms Fieldline uses.

## Related pages

- [Getting started](getting-started)
- [Installation](installation)
- [Configuration](configuration)
- [Security](security)
- [Architecture](architecture)
- [Glossary](glossary)
- [Design](https://github.com/willgoodson/fieldline/blob/main/docs/DESIGN.md) for the full design, and [Upgrading from Field JMS](https://github.com/willgoodson/fieldline/blob/main/docs/upgrading.md) for renamed settings
