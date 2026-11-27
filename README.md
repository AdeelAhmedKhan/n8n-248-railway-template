# n8n 2.48.8 on Railway

Railway template for n8n 2.48.8 (pinned release in `N8N_VERSION`), the
workflow automation platform from n8n GmbH. The version is pinned to an
exact digest and stated up front, here and on the template page. A
redeploy never pulls a surprise upgrade.

The deployer guide is [TEMPLATE_OVERVIEW.md](TEMPLATE_OVERVIEW.md). The
template definition is [template.json](template.json).

## What you get

Two services:

- **n8n**: the official image, `n8nio/n8n` at the pinned 2.48.8 image,
  serving the editor and the API on port 5678. It carries no volume, on
  purpose: the live test on the sibling 3.x template showed Railway
  mounts volumes root owned while n8n runs as an unprivileged user, so
  a volume on its data directory crash loops the app. Everything worth
  keeping lives in Postgres instead. Local files written inside the n8n
  container do not survive a redeploy.
- **Postgres**: Railway's Postgres 18 image. Workflows, credentials and
  execution history live here, on their own volume.

n8n can run on its built in SQLite database. This template uses Postgres
instead, because Postgres is what n8n itself recommends once an instance
holds real workflows, and because execution history grows fast.

## The defaults, and why

- **Encryption key generated at deploy.** n8n stores the credentials you
  give it (API keys, OAuth tokens) encrypted with `N8N_ENCRYPTION_KEY`.
  The template generates a random key at deploy time. Read the warning
  below before you do anything else.
- **Public address wired for you.** `N8N_HOST`, `N8N_PROTOCOL` and
  `WEBHOOK_URL` point at your Railway domain, so webhooks and OAuth
  callbacks work from the first boot with nothing to edit. If you attach
  a custom domain later, update all three.
- **Proxy, cookie and bind settings set for Railway.** `N8N_PROXY_HOPS=1`
  and `N8N_SECURE_COOKIE=true` match the single HTTPS proxy Railway puts
  in front of the app, and `N8N_LISTEN_ADDRESS=0.0.0.0` makes the app
  reachable through the gateway. The live test on the sibling template
  proved the last one the hard way: on the default bind the app reported
  ready and the gateway still returned 502.
- **Task runners on.** `N8N_RUNNERS_ENABLED=true` runs Code node work in
  separate runner processes instead of inside the main process. That is
  the setup n8n recommends on version 2, and it keeps a bad script from
  taking the editor down with it.
- **Execution data pruning on.** Every run writes execution data to
  Postgres. Left alone, that table grows until the database is the
  biggest cost of the install. Pruning keeps 14 days and at most 10,000
  executions (`EXECUTIONS_DATA_PRUNE`, `EXECUTIONS_DATA_MAX_AGE=336`,
  `EXECUTIONS_DATA_PRUNE_MAX_COUNT=10000`). Raise the numbers if you
  need longer history, and know that you are trading disk for history.
- **Timezone set to UTC.** `GENERIC_TIMEZONE` controls schedules and
  timestamps. UTC is a neutral default, not a recommendation. Set it to
  your own timezone before you build schedules that fire at local times.

## Back up the encryption key

This is the one warning that matters.

Everything n8n stores for you is encrypted with `N8N_ENCRYPTION_KEY`,
which lives on the n8n service under Variables. Copy it somewhere safe
outside Railway on the day you deploy.

If the key is lost or changed, every stored credential becomes
unreadable. There is no recovery path. A database backup does not help,
because the backup holds the same encrypted data and the key is not in
it. Workflows survive; the credentials inside them do not, and each one
has to be entered again by hand.

## Why 2.48.8

Version 2.48.8 is a stable release (2026-11-23). The 3.x line exists
only as pre-releases as of 2026-11-27, so a stable template today is a
2.x template. Version 3 is a future upgrade for this template, not this
template: when a 3.x release goes stable, the pin moves deliberately,
with its own live test, and the upgrade notes for the breaking changes
are written then. Nothing here depends on 3.x.

## What is not included

**Queue mode and workers are not in this template.** n8n runs in regular
mode: one process serves the editor and runs every execution.

That is a deliberate choice, not a missing feature. Regular mode is one
service to watch, one place logs go, and no Redis to run or pay for. It
is the right default for most self hosted instances, and it is the mode
where every n8n feature behaves the way the docs describe. If you
outgrow it, you will know from execution times, and moving to workers
later is a change to a working install, not a rescue of a broken one.

## Status

Current pin: **2.48.8**, stable, at the exact image digest in
`template.json`. This spec replaces the published Nod template in
place: the template stays published through the swap and is never
unpublished. The Nod repo itself is not deleted.

## Live verification

<!-- PLACEHOLDER: fill in after the Railway deploy test on the updated
     template. Do not write results here before the test has run. -->

Not yet run. This section will record the live deploy test from the
updated template page: deploy, owner account creation, a webhook
workflow run, and a restart, with dates and the exact version tested.
The design carries over the fixes proven by the 2026-11-23 test on the
sibling 3.3.0 template (no n8n volume, listen address set, correct
webhook variable for the version).

## Update policy

The version is pinned to an exact digest, in `N8N_VERSION` and in
`template.json`. It never floats. A bump is a deliberate change: update
both places, check the release notes for anything that touches the
database, the encryption key or execution behavior, run a live test
deploy, and republish only after the test passes.

## License

The template files in this repo are Apache-2.0. See
[LICENSE](LICENSE) and [NOTICE](NOTICE). n8n itself is a product of
n8n GmbH under the Sustainable Use License; this repo contains no n8n
code and only references the official public Docker image. This is a
community template; it is not made, endorsed or supported by n8n GmbH.
