# Earnie v0.30.0

Released 2026-12-11.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.30.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.30.0`

<!-- earnie:stable-changes -->
## Changes since v0.29.0

For an admin moving from v0.29.0 to v0.30.0.

### Weekly releases included

- v0.30.0

### What's new

**Command-line client**

- Manage custom licences and conclude a licence from the CLI

**MCP and agents**

- Manage custom licences and conclude a licence over MCP

**Policies**

- Policies read a custom licence's name, link and category

**SBOM export**

- Carry custom licence names and text in SPDX and CycloneDX exports

**Scans**

- Refuse archived or unknown custom licences when concluding, and name them on reads
- Expose the custom licence catalogue over the API
- Audit and serve the custom licence catalogue
- Add custom licence catalogue table

**Web interface**

- Offer custom licences when concluding a component's licence
- Settings page to manage custom licences

### Fixes

**Scans**

- Re-concluding the archived licence a component already has changes nothing
- Match a custom licence id in any letter case

**Web interface**

- A concluded LicenseRef no longer offered reads as the organization's

### Upgrade steps

**Review before upgrading:**

- 1 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.30.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

1 new, applied in order by the `migrate` service on start.

**`0090_custom_licenses`**

```sql
CREATE TABLE scans.custom_licenses (
    license_ref        TEXT        PRIMARY KEY
        CHECK (license_ref ~ '^LicenseRef-[A-Za-z0-9.-]+$' AND length(license_ref) <= 256),
    name               TEXT        NOT NULL CHECK (btrim(name) <> '' AND length(name) <= 200),
    text               TEXT        NOT NULL CHECK (btrim(text) <> '' AND octet_length(text) <= 262144),
    url                TEXT        CHECK (url IS NULL OR (url <> '' AND length(url) <= 2048)),
    category           TEXT        NOT NULL
        CHECK (category IN ('permissive', 'copyleft-weak', 'copyleft-strong', 'proprietary', 'public-domain', 'unknown')),
    created_by_kind    TEXT        NOT NULL
        CHECK (created_by_kind IN ('user', 'api_key', 'integration', 'worker')),
    created_by_id      UUID        NOT NULL,
    created_by_display TEXT        NOT NULL DEFAULT '',
    updated_by_kind    TEXT        NOT NULL
        CHECK (updated_by_kind IN ('user', 'api_key', 'integration', 'worker')),
    updated_by_id      UUID        NOT NULL,
    updated_by_display TEXT        NOT NULL DEFAULT '',
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    archived_at        TIMESTAMPTZ
);

CREATE UNIQUE INDEX custom_licenses_license_ref_lower_key ON scans.custom_licenses (lower(license_ref));
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Bump crypto-pqc-dataset to v1.6.0

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.29.0 and v0.30.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

