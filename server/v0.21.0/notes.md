# Earnie v0.21.0

Released 2026-11-30.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.21.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.21.0`

<!-- earnie:stable-changes -->
## Changes since v0.20.1

For an admin moving from v0.20.1 to v0.21.0.

### Weekly releases included

- v0.21.0

### What's new

**Onboarding**

- Coming back from GitHub shows what was added
- Import every ticked repository from the setup wizard

**Policies**

- Finding.path, so a policy can leave out test data

**Projects**

- Bulk import takes a repository list and one scan choice

**Vulnerabilities**

- An unconfirmed status filter, so the five statuses leave unconfirmed rows out
- Mark CVEs of version-unresolved components unconfirmed

**Web interface**

- Show unconfirmed vulnerabilities apart from the five statuses

### Fixes

**Policies**

- A remediation policy does not gate when the SCANOSS API does not provide it
- Component.purl on every finding, a copyleft template that exempts, OSS seeds off crypto, field_unavailable

**Scans**

- Leave CVEs of versionless components out of vulnerability rollups

**Vulnerabilities**

- An unparseable versionless purl is unconfirmed on the policy path too

**Web interface**

- The Approvals tab shows no count until it is known
- Draw no empty Versions chip for a component whose version is unresolved
- Show lockfile-only dependencies in the Review Components view

### Upgrade steps

**Review before upgrading:**

- 2 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.21.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

2 new, applied in order by the `migrate` service on start.

**`0169_copyleft_exceptions_strong_only`**

```sql
UPDATE public.policies
SET "values" = jsonb_set(
  "values",
  '{allowed_copyleft}',
  COALESCE(
    (
      SELECT jsonb_agg(id)
      FROM jsonb_array_elements_text("values" -> 'allowed_copyleft') AS ids(id)
      WHERE id IN (
        'GPL-2.0-only', 'GPL-2.0-or-later', 'GPL-3.0-only',
        'GPL-3.0-or-later', 'AGPL-3.0-only', 'AGPL-3.0-or-later'
      )
    ),
    '[]'::jsonb
  )
)
WHERE slug = 'require-approval-non-allowed-copyleft'
  AND source = 'seed'
  AND jsonb_typeof("values" -> 'allowed_copyleft') = 'array';
```

**`0170_import_batch_scan_options`**

```sql
ALTER TABLE public.project_import_batches
  ADD COLUMN scanners         TEXT[],
  ADD COLUMN enrichments      TEXT[],
  ADD COLUMN fetch_lfs_models BOOLEAN;
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

No dependency or toolchain bump between v0.20.1 and v0.21.0.

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.20.1 and v0.21.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

