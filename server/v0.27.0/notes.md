# Earnie v0.27.0

Released 2026-12-09.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.27.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.27.0`

<!-- earnie:stable-changes -->
## Changes since v0.26.0

For an admin moving from v0.26.0 to v0.27.0.

### Weekly releases included

- v0.27.0

### What's new

**Policies**

- Evaluate licenses against the project's OSADL compatibility

**Scans**

- Return OSADL lists and the distribution verdict on the license rail
- Name the license a project is distributed under
- Store OSADL compatibility lists with license obligations

**Vulnerabilities**

- Carry reach's call-site evidence on reachability chain frames
- Reachability summary and pending status filter on the list

**Web interface**

- Name the distribution license and show OSADL compatibility on the Licenses page
- Vulnerability call chains as routes with code and values
- Reachability funnel on the vulnerabilities page

### Fixes

**Policies**

- Compare a deprecated GNU license id under its current id

**Scans**

- Show a deprecated GNU id's OSADL lists from its current id
- Refuse a distribution license whose answer carries no OSADL row

**Vulnerabilities**

- Read a chain frame's arguments by the crypto chains' rule
- Preallocate a frame's conditions (prealloc)

**Web interface**

- Write the OSADL verdict line as one message per language
- Close the distribution license form when a save succeeds
- Shorten commit-hash fixes in the vulnerabilities table
- Ship the reachability strings to the vulnerability page

### Upgrade steps

**Review before upgrading:**

- 2 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.27.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

2 new, applied in order by the `migrate` service on start.

**`0086_license_osadl_compatibility`**

```sql
ALTER TABLE scans.licenses
    ADD COLUMN osadl_compatible   TEXT[],
    ADD COLUMN osadl_incompatible TEXT[],
    ADD COLUMN osadl_depending    TEXT[];

UPDATE scans.licenses SET obligations_resolved_at = NULL;
```

**`0087_project_distribution_licenses`**

```sql
CREATE TABLE scans.project_distribution_licenses (
    project_id            UUID        PRIMARY KEY REFERENCES public.projects(id) ON DELETE CASCADE,
    spdx_id               TEXT        NOT NULL,
    updated_by_actor_kind TEXT        NOT NULL
        CHECK (updated_by_actor_kind IN ('user', 'api_key', 'integration', 'worker')),
    updated_by_actor_id   UUID        NOT NULL,
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

No dependency or toolchain bump between v0.26.0 and v0.27.0.

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.26.0 and v0.27.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

