# Earnie v0.32.0

Released 2026-12-18.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.32.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.32.0`

<!-- earnie:stable-changes -->
## Changes since v0.31.0

For an admin moving from v0.31.0 to v0.32.0.

### Weekly releases included

- v0.32.0

### What's new

**API**

- Wire the fix pull request job, adapters and webhook

**Ai**

- Accept MCP servers found in code in AI usage scans

**Integrations**

- A GitHub connection can open a fix as a pull request

**Licenses**

- Licenses opens the package sheet, with license and copyright evidence
- Evidence returns the whole file its range points into
- Show upstream license and copyright evidence on demand

**Review**

- One pane at a time on small screens
- Files and Findings in two panes with a decision bar
- One component pane in Components mode
- Group the Components list by what the reviewer does

**Scans**

- A lockfile sandbox mode refreshes lockfiles for a fix

**Vulnerabilities**

- Open a fix as a GitLab merge request
- Open and follow a fix pull request over MCP and the CLI
- Open a fix pull request over REST, behind fixes:write
- Record, run and track a fix pull request
- The fix plan's upgrades as a patch over REST, MCP and the CLI
- Declared manifests, policy today and patch availability on fix plan items
- Fix plan over MCP and the CLI
- Fix plan over REST, from remediation answers and advisories

**Web interface**

- Say merge request on GitLab projects' fixes
- Open a fix as a GitHub pull request from the Fixes page
- The Fixes page, a project's fix plan with a pull request preview
- What to change in the package sheet, from the fix plan
- OSADL lists as tabs with counts, chips and a filter

### Fixes

**Licenses**

- The license links sit under the licenses, and an evidence row's chevron centres on its name
- The package sheet reads the scan's dependency graph when it holds the package
- A declared license a file also reads is one evidence row, with its sample

**Scans**

- Lint the evidence client and its test

**Web interface**

- License evidence names no detector

### Upgrade steps

**Review before upgrading:**

- 2 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.32.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

2 new, applied in order by the `migrate` service on start.

**`0172_fixes_write_permission`**

```sql
UPDATE roles
SET permissions = array_append(permissions, 'fixes:write')
WHERE name IN ('admin', 'operator')
  AND is_system = TRUE
  AND NOT ('fixes:write' = ANY(permissions));
```

**`0004_fix_pull_requests`**

```sql
CREATE TABLE vulnerabilities.fix_pull_requests (
    id                UUID        PRIMARY KEY,
    org_id            UUID        NOT NULL REFERENCES public.organizations(id),
    project_id        UUID        NOT NULL REFERENCES public.projects(id) ON DELETE CASCADE,
    scan_id           UUID        NOT NULL,
    request_id        UUID        NOT NULL,
    fingerprint       TEXT        NOT NULL,
    packages          JSONB       NOT NULL,
    requested_by_kind TEXT        NOT NULL CHECK (requested_by_kind IN ('user', 'api_key')),
    requested_by_id   UUID        NOT NULL,
    requested_by_name TEXT,
    state             TEXT        NOT NULL CHECK (state IN ('requested', 'open', 'draft', 'merged', 'closed', 'failed')),
    branch            TEXT        NOT NULL,
    repo_id           TEXT,
    number            INT,
    url               TEXT,
    head_sha          TEXT,
    draft             BOOLEAN     NOT NULL DEFAULT false,
    lockfiles         JSONB       NOT NULL DEFAULT '[]',
    failure           TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT fix_pull_requests_request UNIQUE (org_id, request_id)
);

CREATE INDEX fix_pull_requests_active ON vulnerabilities.fix_pull_requests (project_id)
    WHERE state IN ('requested', 'open', 'draft');

CREATE UNIQUE INDEX fix_pull_requests_repo_branch ON vulnerabilities.fix_pull_requests (repo_id, branch)
    WHERE repo_id IS NOT NULL;
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

No dependency or toolchain bump between v0.31.0 and v0.32.0.

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.31.0 and v0.32.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

