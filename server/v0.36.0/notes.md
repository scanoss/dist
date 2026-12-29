# Earnie v0.36.0

Released 2026-12-29.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.36.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.36.0`

<!-- earnie:stable-changes -->
## Changes since v0.35.0

For an admin moving from v0.35.0 to v0.36.0.

### Weekly releases included

- v0.36.0

### What's new

**Authentication**

- Administer member project access over REST, CLI and MCP, dormant
- Attribute queued work and notifications to member access, dormant
- Enforce member project roles on readers and writers, staged
- Administer roles from identity provider groups
- Add member project access storage and live identity, dormant
- Derive roles from OIDC group claims and create members at sign-in
- Let members inspect and revoke connected applications

**Command-line client**

- Import connected repositories and manage scans through MCP

**Crypto**

- Rate a curve-only weak key by its curve size and show the derived size

**Exports**

- Assemble supplier assessments from scans and releases

**MCP and agents**

- Select bulk triage findings by filter, with a dry run that pins the set
- Say how a finding was resolved and add triage fields to search rows
- Support repository onboarding with delegated sign-in

**Releases**

- Let admins opt into verified GitHub attachments
- Download frozen documents and verify VEX history
- Capture and compare immutable project releases

**SBOM export**

- Include component notes only on explicit request

**Scans**

- Choose which scanners run on pull request scans

**Triage**

- Reopen individual and selected findings from CLI and MCP

**General**

- Bulk resolve by filter and inline decisions over REST, and findings resolve in the CLI

### Fixes

**Authentication**

- Revoke OAuth session families on CLI logout

**Command-line client**

- Schedule findings reopen for the next release

**Crypto**

- Size a key from its curve so weak-curve policies can fire

**Fixes**

- Translate pull request failure reasons

**Policies**

- Recognize four additional AI provider identifiers

**Review**

- A folder decision reaches the component list and the SBOM

**SBOM export**

- Honour folder decisions recorded before they carried a component scope

**Scans**

- Use only the v3 batch report for the knowledge base probe
- Explain invalid settings and unsupported SPDX versions

**Triage**

- Carry finding notes with migrated decisions

**Web interface**

- Offer reopen for decided inventory dependencies
- Show manifest declarations when a package has no graph path
- Distinguish sign-in snippets and cover environment-configured SSO

### Upgrade steps

**Review before upgrading:**

- 17 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.36.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

17 new, applied in order by the `migrate` service on start.

**`0183_project_releases`**

```sql
CREATE TABLE public.project_releases (
    id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id uuid NOT NULL REFERENCES public.projects(id) ON DELETE CASCADE,
    tag text NOT NULL CHECK (octet_length(tag) BETWEEN 1 AND 1024),
    pin jsonb NOT NULL,
    scan_id uuid,
    frozen_at timestamptz,
    snapshot jsonb,
    UNIQUE (project_id, tag),
    CHECK ((snapshot IS NULL) = (frozen_at IS NULL)),
    CHECK (snapshot IS NULL OR scan_id IS NOT NULL)
);

CREATE FUNCTION public.guard_release_pin() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    IF OLD.snapshot IS NOT NULL OR OLD.pin IS DISTINCT FROM NEW.pin
       OR (OLD.id, OLD.project_id, OLD.tag) IS DISTINCT FROM (NEW.id, NEW.project_id, NEW.tag)
       OR (OLD.scan_id IS NOT NULL AND OLD.scan_id IS DISTINCT FROM NEW.scan_id) THEN
        RAISE EXCEPTION 'immutable release';
    END IF;
    RETURN NEW;
END $$;
CREATE TRIGGER immutable_release BEFORE UPDATE ON public.project_releases
    FOR EACH ROW EXECUTE FUNCTION public.guard_release_pin();
```

**`0184_release_scan_failure`**

```sql
ALTER TABLE public.project_releases ADD COLUMN failed_at timestamptz,
    ADD CONSTRAINT release_failure_excludes_snapshot CHECK (failed_at IS NULL OR snapshot IS NULL);

CREATE FUNCTION public.guard_failed_release() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION 'failed release is final';
END $$;

CREATE TRIGGER failed_release BEFORE UPDATE ON public.project_releases
    FOR EACH ROW WHEN (OLD.failed_at IS NOT NULL)
    EXECUTE FUNCTION public.guard_failed_release();
```

**`0185_pr_scan_scanners`**

```sql
ALTER TABLE public.project_pr_feedback_settings
  ADD COLUMN scanners TEXT[] NOT NULL DEFAULT '{}'
    CHECK (scanners <@ ARRAY['oss', 'crypto', 'ai']::text[]);

ALTER TABLE public.org_pr_feedback_settings
  ADD COLUMN scanners TEXT[] NOT NULL DEFAULT '{}'
    CHECK (scanners <@ ARRAY['oss', 'crypto', 'ai']::text[]);
```

**`0188_release_sharing`**

```sql
ALTER TABLE public.project_sources ADD COLUMN release_sharing jsonb NOT NULL DEFAULT '{}';
```

**`0189_idp_group_roles`**

```sql
ALTER TABLE organizations
    ADD COLUMN idp_group_roles_enabled     BOOLEAN     NOT NULL DEFAULT FALSE,
    ADD COLUMN idp_group_roles_updated_at  TIMESTAMPTZ NULL,
    ADD COLUMN idp_group_roles_updated_by  UUID        NULL REFERENCES users (id) ON DELETE SET NULL;

ALTER TABLE users
    ADD COLUMN managed_by TEXT NOT NULL DEFAULT 'manual'
        CONSTRAINT users_managed_by_check CHECK (managed_by IN ('manual', 'idp_groups', 'scim'));

CREATE TABLE idp_groups (
    id              UUID        PRIMARY KEY,
    organization_id UUID        NOT NULL REFERENCES organizations (id) ON DELETE CASCADE,
    source          TEXT        NOT NULL CHECK (source IN ('oidc_claim', 'scim')),
    external_id     TEXT        NOT NULL CHECK (length(external_id) BETWEEN 1 AND 256),
    display_name    TEXT        NULL CHECK (display_name IS NULL OR length(display_name) <= 256),
    role_id         UUID        NULL REFERENCES roles (id) ON DELETE SET NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by      UUID        NULL REFERENCES users (id) ON DELETE SET NULL,
    CONSTRAINT idp_groups_org_source_external UNIQUE (organization_id, source, external_id)
);
```

**`0190_member_project_access`**

```sql
ALTER TABLE users ADD CONSTRAINT users_org_member_key UNIQUE (organization_id, id);
ALTER TABLE projects ADD CONSTRAINT projects_org_project_key UNIQUE (org_id, id);

CREATE TABLE member_project_selections (
    organization_id uuid NOT NULL,
    member_id uuid NOT NULL,
    mode text NOT NULL DEFAULT 'selected' CHECK (mode IN ('all', 'selected')),
    PRIMARY KEY (organization_id, member_id),
    FOREIGN KEY (organization_id, member_id)
        REFERENCES users (organization_id, id) ON DELETE CASCADE
);

INSERT INTO member_project_selections (organization_id, member_id, mode)
SELECT organization_id, id, 'all' FROM users WHERE removed_at IS NULL;

CREATE TABLE member_project_grants (
    organization_id uuid NOT NULL,
    member_id uuid NOT NULL,
    project_id uuid NOT NULL,
    role_name text NOT NULL CHECK (role_name IN ('viewer', 'operator')),
    PRIMARY KEY (organization_id, member_id, project_id),
    FOREIGN KEY (organization_id, member_id)
        REFERENCES member_project_selections (organization_id, member_id) ON DELETE CASCADE,
    FOREIGN KEY (organization_id, project_id)
        REFERENCES projects (org_id, id) ON DELETE CASCADE
);
CREATE INDEX member_project_grants_project ON member_project_grants (organization_id, project_id);

CREATE TABLE member_access_groups (
    organization_id uuid NOT NULL REFERENCES organizations (id) ON DELETE CASCADE,
    id uuid NOT NULL,
    name text NOT NULL CHECK (length(trim(name)) > 0),
    PRIMARY KEY (organization_id, id)
);

CREATE TABLE member_access_group_members (
    organization_id uuid NOT NULL,
    group_id uuid NOT NULL,
    member_id uuid NOT NULL,
    PRIMARY KEY (organization_id, group_id, member_id),
    FOREIGN KEY (organization_id, group_id)
        REFERENCES member_access_groups (organization_id, id) ON DELETE CASCADE,
    FOREIGN KEY (organization_id, member_id)
        REFERENCES users (organization_id, id) ON DELETE CASCADE
);
CREATE INDEX member_access_group_members_user ON member_access_group_members (organization_id, member_id);

CREATE TABLE group_project_grants (
    organization_id uuid NOT NULL,
    group_id uuid NOT NULL,
    project_id uuid NOT NULL,
    role_name text NOT NULL CHECK (role_name IN ('viewer', 'operator')),
    PRIMARY KEY (organization_id, group_id, project_id),
    FOREIGN KEY (organization_id, group_id)
        REFERENCES member_access_groups (organization_id, id) ON DELETE CASCADE,
    FOREIGN KEY (organization_id, project_id)
        REFERENCES projects (org_id, id) ON DELETE CASCADE
);
CREATE INDEX group_project_grants_project ON group_project_grants (organization_id, project_id);

CREATE TABLE removed_member_groups (
    organization_id uuid NOT NULL,
    member_id uuid NOT NULL,
    removed_at timestamptz NOT NULL,
    group_id uuid NOT NULL,
    PRIMARY KEY (organization_id, member_id, removed_at, group_id),
    FOREIGN KEY (organization_id, member_id)
        REFERENCES users (organization_id, id) ON DELETE CASCADE,
    FOREIGN KEY (organization_id, group_id)
        REFERENCES member_access_groups (organization_id, id) ON DELETE CASCADE
);
```

**`0191_service_account_project_access`**

```sql
ALTER TABLE service_accounts ADD COLUMN all_projects boolean NOT NULL DEFAULT false;
UPDATE service_accounts SET all_projects = true WHERE cardinality(project_ids) = 0;
ALTER TABLE service_accounts ADD CONSTRAINT service_accounts_project_selection
    CHECK (NOT all_projects OR cardinality(project_ids) = 0);
```

**`0192_estate_actor_session`**

```sql
ALTER TABLE estate_action_runs ADD COLUMN actor_session_id uuid;
```

**`0193_import_sessions`**

```sql
ALTER TABLE project_import_batches ADD COLUMN created_by_session_id uuid, ADD COLUMN baseline_session_id uuid;
```

**`0194_project_import_keys`**

```sql
CREATE TABLE project_import_keys (
  project_id  UUID PRIMARY KEY REFERENCES projects(id) ON DELETE CASCADE,
  api_key_id  UUID NOT NULL REFERENCES api_keys(id) ON DELETE CASCADE,
  imported_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**`0195_members_access_write_permission`**

```sql
UPDATE roles
SET permissions = array_append(permissions, 'members:access:write')
WHERE name = 'admin'
  AND is_system = TRUE
  AND NOT ('members:access:write' = ANY(permissions));
```

**`0196_oauth_access_admin`**

```sql
SET LOCAL lock_timeout = '5s';

ALTER TABLE public.oauth_authorization_requests DROP CONSTRAINT IF EXISTS oauth_authorization_requests_access_check;
ALTER TABLE public.oauth_authorization_requests
    ADD CONSTRAINT oauth_authorization_requests_access_check CHECK (access IN ('mcp', 'api', 'api_admin'));
ALTER TABLE public.oauth_authorization_codes DROP CONSTRAINT IF EXISTS oauth_authorization_codes_access_check;
ALTER TABLE public.oauth_authorization_codes
    ADD CONSTRAINT oauth_authorization_codes_access_check CHECK (access IN ('mcp', 'api', 'api_admin'));
ALTER TABLE public.oauth_device_authorizations DROP CONSTRAINT IF EXISTS oauth_device_authorizations_access_check;
ALTER TABLE public.oauth_device_authorizations
    ADD CONSTRAINT oauth_device_authorizations_access_check CHECK (access IN ('mcp', 'api', 'api_admin'));

ALTER TABLE public.sessions DROP CONSTRAINT IF EXISTS sessions_client_access_check;
ALTER TABLE public.sessions
    ADD CONSTRAINT sessions_client_access_check
    CHECK (client_access IS NULL OR (client_id IS NOT NULL AND client_access IN ('mcp', 'api', 'api_admin')))
    NOT VALID;

ALTER TABLE public.oauth_consents ADD COLUMN api_admin_granted_at TIMESTAMPTZ NULL;
```

**`0012_shared_destination_projects`**

```sql
ALTER TABLE notifications.notification_channels
    ADD COLUMN authorized_project_ids uuid[] NOT NULL DEFAULT '{}';
```

**`0017_include_finding_notes`**

```sql
ALTER TABLE sbom.snapshots ADD COLUMN include_finding_notes BOOLEAN NOT NULL DEFAULT FALSE;
```

**`0097_scan_session`**

```sql
ALTER TABLE scans.scans ADD COLUMN created_by_session_id uuid, ADD COLUMN origin_key_id uuid;
```

**`0007_fix_pull_request_failure`**

```sql
ALTER TABLE vulnerabilities.fix_pull_requests
    ADD COLUMN failure_code TEXT CHECK (failure_code IN (
        'infra', 'nothing_to_upgrade', 'manifest_path_rejected', 'tree_write_failed',
        'lockfile_refused', 'lockfile_path_rejected', 'branch_taken', 'provider_forbidden',
        'provider_rejected', 'old_version_present', 'target_version_missing'
    )),
    ADD COLUMN failure_path TEXT,
    ADD COLUMN failure_package TEXT,
    ADD COLUMN failure_detail TEXT;
```

**`0008_fix_actor_sessions`**

```sql
ALTER TABLE vulnerabilities.fix_pull_requests ADD COLUMN requested_by_session_id uuid;
ALTER TABLE vulnerabilities.fix_validations ADD COLUMN requested_by_session_id uuid;
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Update Earnie to 0.27.0
- Update Earnie to 0.26.1
- Bump crypto-pqc-dataset to v1.7.0
- Update Earnie to 0.26.0
- Update Earnie to 0.25.0
- Update Earnie to 0.24.0
- Update Earnie to 0.23.0
- Update Earnie to 0.22.0
- Update Earnie to 0.21.0
- Update Earnie to 0.20.1
- Update Earnie to 0.20.0
- Update Earnie to 0.19.10

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.35.0 and v0.36.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

