# Earnie v0.24.0

Released 2026-12-04.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.24.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.24.0`

<!-- earnie:stable-changes -->
## Changes since v0.23.1

For an admin moving from v0.23.1 to v0.24.0.

### Weekly releases included

- v0.24.0

### What's new

**API**

- Expose crypto classifications, derived curve and DH group in the contract

**Crypto**

- Store every classification profile's verdict on crypto findings

**Findings**

- Filter facets read the derived curve, its source and the DH group

**Web interface**

- Filter crypto findings by curve source and DH group
- Show each classification profile's verdict, the derived curve and the DH group on the crypto finding sheet

### Fixes

**Command-line client**

- Project FieldEntry.keys into the CLI contract

**Policies**

- Refuse a keyed field read without a key

**Scans**

- Re-verify the resolved-source cache layout for crypto-finder v1.1.0

### Upgrade steps

Nothing in this release needs a manual change.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.24.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

No new migrations.

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

No dependency or toolchain bump between v0.23.1 and v0.24.0.

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.23.1 and v0.24.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

