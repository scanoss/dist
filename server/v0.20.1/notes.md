# Earnie v0.20.1

Released 2026-11-30.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.20.1`
- `ghcr.io/scanoss/earnie/earnie-web:v0.20.1`

<!-- earnie:stable-changes -->
## Changes since v0.20.0

For an admin moving from v0.20.0 to v0.20.1.

### Weekly releases included

- v0.20.1

### What's new

No user-facing changes.

### Fixes

**Command-line client**

- Upload a file over one batch window with no other PUT in flight

**Deployment**

- Send /v1 from Caddy straight to the api
- Ask for the GitHub App name, keep the admin password out of logs and set it once

**MCP and agents**

- Triage without a project, try a saved policy, and clearer save, triage and export answers

**General**

- Drop the sidebar version, the untouched headline count and the no-manifest crypto warning

### Upgrade steps

Nothing in this release needs a manual change.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.20.1`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

No new migrations.

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

No dependency or toolchain bump between v0.20.0 and v0.20.1.

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.20.0 and v0.20.1 is marked as a security fix.
<!-- /earnie:stable-changes -->

