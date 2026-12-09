# Earnie v0.26.0

Released 2026-12-09.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.26.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.26.0`

<!-- earnie:stable-changes -->
## Changes since v0.25.0

For an admin moving from v0.25.0 to v0.26.0.

### Weekly releases included

- v0.26.0

### What's new

**API**

- Document :purge as deleting a project and its history

**Scans**

- Run scanoss-cli v0.23.2 with the advisory lookup grant
- Pass SCANOSS_RULESET_PUBKEYS to crypto-finder

**Vulnerabilities**

- Show each CVE's summary
- Sort the list by any column

**Web interface**

- Delete a project from the list, its dashboard and the archived page

### Fixes

**Deployment**

- Pin the scanoss.go module hash for the scanoss-cli install
- Excuse the vuln reach sandbox grant env keys in the env inventory

**Projects**

- Record narrowed credentials on project.purged
- Refuse a purge that would end credentials the caller cannot manage

**SBOM export**

- Drop the blocking index from the report cleanup migration
- Journal a deleted project report's files for cleanup

**Scans**

- Read the reachability CVE list from the scan's snapshot with merged aliases

### Upgrade steps

**Review before upgrading:**

- 5 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.26.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

**Added**

- `SCANOSS_RULESET_PUBKEYS`, default empty. Extra keys a ruleset lease may be signed with, as id:base64-public-key, comma-separated. Only for a SCANOSS API that signs with a key the scanners do not embed, such as a staging API. Empty trusts the embedded keys only.

### Database migrations

5 new, applied in order by the `migrate` service on start.

**`0171_project_purge_append_only`**

```sql
CREATE OR REPLACE FUNCTION public.crypto_migration_overrides_append_only() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF TG_OP = 'DELETE' AND OLD.project_id::text = current_setting('earnie.purging_project', true) THEN
        RETURN OLD;
    END IF;
    RAISE EXCEPTION '% is append-only', TG_TABLE_NAME USING ERRCODE = 'integrity_constraint_violation';
END $$;

CREATE OR REPLACE FUNCTION public.finding_notes_append_only() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF TG_OP = 'DELETE' AND OLD.project_id::text = current_setting('earnie.purging_project', true) THEN
        RETURN OLD;
    END IF;
    RAISE EXCEPTION '% is append-only', TG_TABLE_NAME USING ERRCODE = 'integrity_constraint_violation';
END $$;
```

**`0016_project_report_artifact_cleanup`**

```sql
CREATE FUNCTION sbom.journal_deleted_project_report_artifacts()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO sbom.artifact_cleanup (artifact_key)
    SELECT artifact_ref FROM deleted_report_artifacts WHERE artifact_ref <> ''
    ON CONFLICT (artifact_key) DO NOTHING;
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_project_report_artifacts_journal_deleted
AFTER DELETE ON sbom.project_report_artifacts
REFERENCING OLD TABLE AS deleted_report_artifacts
FOR EACH STATEMENT EXECUTE FUNCTION sbom.journal_deleted_project_report_artifacts();
```

**`0084_vulnerability_reachability`**

```sql
CREATE TABLE scans.vulnerability_reachability (
    scan_id       UUID        NOT NULL REFERENCES scans.scans(id) ON DELETE CASCADE,
    purl          TEXT        NOT NULL,
    version       TEXT        NOT NULL,
    advisory      TEXT        NOT NULL,
    state         TEXT        NOT NULL CHECK (state IN ('reachable', 'conditional', 'not_reachable', 'unknown', 'not_analyzed')),
    reason        TEXT        NOT NULL DEFAULT '',
    call_chains   JSONB       CHECK (call_chains IS NULL OR (jsonb_typeof(call_chains) = 'array' AND jsonb_array_length(call_chains) <= 5)),
    cards_release TEXT        NOT NULL DEFAULT '',
    reach_version TEXT        NOT NULL DEFAULT '',
    analyzed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (scan_id, purl, version, advisory)
);
```

**`0085_component_vulnerability_summary`**

```sql
ALTER TABLE scans.component_vulnerabilities
  ADD COLUMN summary TEXT;
```

**`0003_project_purge_statement_revisions`**

```sql
CREATE FUNCTION vulnerabilities.statement_revisions_append_only() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF TG_OP = 'DELETE' AND EXISTS (
        SELECT 1 FROM vulnerabilities.statements s
        WHERE s.id = OLD.statement_id
          AND s.project_id::text = current_setting('earnie.purging_project', true)
    ) THEN
        RETURN OLD;
    END IF;
    RAISE EXCEPTION '% is append-only', TG_TABLE_NAME USING ERRCODE = 'integrity_constraint_violation';
END $$;

DROP TRIGGER statement_revisions_append_only ON vulnerabilities.statement_revisions;
CREATE TRIGGER statement_revisions_append_only BEFORE UPDATE OR DELETE ON vulnerabilities.statement_revisions
    FOR EACH ROW EXECUTE FUNCTION vulnerabilities.statement_revisions_append_only();
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

No dependency or toolchain bump between v0.25.0 and v0.26.0.

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.25.0 and v0.26.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

