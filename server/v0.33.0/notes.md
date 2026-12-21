# Earnie v0.33.0

Released 2026-12-21.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.33.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.33.0`

<!-- earnie:stable-changes -->
## Changes since v0.32.0

For an admin moving from v0.32.0 to v0.33.0.

### Weekly releases included

- v0.33.0

### What's new

**Fixes**

- Validate the exact preview without opening a pull request
- Compare advisory matches before opening fix PRs and MRs
- Check resolved versions before pushing a fix branch
- Pin transitive dependencies in npm and Maven manifests

**Licenses**

- Count the components incompatible with the distribution license, and filter to them

**Web interface**

- The distribution license sits on the Licenses header's scan row

### Fixes

**API**

- Require an explicit database before migrations or job startup

**Fixes**

- Say which package to change for a transitive fix

**Tools**

- The merge guard checks only this repository's PRs

**Web interface**

- Keep primary actions legible and usable on touch screens
- Keep Review decisions on the current open file
- Keep Review evidence and scan states legible in both themes
- Keep inventory filters and key actions steady while data loads

### Upgrade steps

**Review before upgrading:**

- A default changed: if you never set the key, you now get the new default (below).
- 2 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.33.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

**Added**

- `SANDBOX_VULNREACH_NATIVE_INVENTORY`, default `true`. Hand reach the scan's SCANOSS result, so it analyzes the C and C++ copies vendored in the tree. Needs a scanoss-cli with --scan-results in the image.

**Changed**

- `SANDBOX_VULNREACH_SCAN_RESULTS`: `false` to empty.

### Database migrations

2 new, applied in order by the `migrate` service on start.

**`0005_fix_validations`**

```sql
CREATE TABLE vulnerabilities.fix_validations (
    id UUID PRIMARY KEY,
    org_id UUID NOT NULL REFERENCES public.organizations(id),
    project_id UUID NOT NULL REFERENCES public.projects(id) ON DELETE CASCADE,
    request_id UUID NOT NULL,
    scan_id UUID NOT NULL,
    patch_sha256 TEXT NOT NULL CHECK (patch_sha256 ~ '^[0-9a-f]{64}$'),
    packages TEXT[] NOT NULL CHECK (cardinality(packages) BETWEEN 1 AND 100),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    state TEXT NOT NULL DEFAULT 'queued',
    failure TEXT,
    evidence JSONB,
    UNIQUE (org_id, project_id, request_id),
    CHECK (
        (state IN ('queued', 'running') AND failure IS NULL AND evidence IS NULL)
        OR (state = 'failed' AND failure IS NOT NULL AND failure IN ('preview_changed', 'checkout_failed', 'validation_failed') AND evidence IS NULL)
        OR (state IN ('verified', 'blocked', 'needs_review') AND failure IS NULL AND evidence IS NOT NULL)
    )
);
CREATE INDEX fix_validations_project ON vulnerabilities.fix_validations (project_id);
```

**`0006_fix_validation_requester`**

```sql
ALTER TABLE vulnerabilities.fix_validations
    ADD COLUMN requested_by_kind TEXT CHECK (requested_by_kind IN ('user', 'api_key')),
    ADD COLUMN requested_by_id UUID,
    ADD COLUMN requested_by_name TEXT,
    ADD COLUMN finished_at TIMESTAMPTZ,
    ADD CONSTRAINT fix_validations_requester CHECK ((requested_by_kind IS NULL) = (requested_by_id IS NULL));
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Share the server module and check Go imports directly
- Update Earnie to 0.16.0

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.32.0 and v0.33.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

