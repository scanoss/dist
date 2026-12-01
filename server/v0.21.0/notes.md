# Earnie v0.21.0

<!-- earnie:stable -->
**v0.21.0 is a stable release.** Promoted on 2026-12-01. Upgrade test: https://github.com/scanoss/earnie/actions/runs/46532776537. Supported until the second stable release after it is promoted.
<!-- /earnie:stable -->

Released 2026-11-30.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.21.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.21.0`

<!-- earnie:stable-changes -->
## Changes since v0.12.0

For an admin moving from v0.12.0 to v0.21.0.

### Weekly releases included

- v0.13.0
- v0.14.0
- v0.15.0
- v0.16.0
- v0.17.0
- v0.18.0
- v0.19.0
- v0.20.0
- v0.20.1
- v0.21.0

### What's new

**Breaking changes**

- Scans: Scan crypto with crypto-finder 1.0.2 and the crypto-cards ruleset

**API**

- GET /v1/server/version reports the running version and the release check
- License sources, declaring manifests and vulnerability matched code
- CI OIDC token exchange contract
- A concluded license carries its category and decides the component's
- Set and clear a component's concluded license
- License component detail read
- Identified models expose match provenance and verdict, model enrichment its bias source

**Agenttext**

- Add Clean for tenant code handed to an agent

**Audit**

- Stream the audit log to a SIEM over a signed webhook

**Authentication**

- The CLI signs in with a code on a machine with no browser, and MCP sign-in is an organization setting
- Developers sign in to MCP with the organization's SSO
- CI OIDC token exchange for GitHub Actions and GitLab
- Service accounts, organization-owned identities for pipelines
- Rotate an API key with a grace period

**Command-line client**

- Earnie auth login --sso, REST accepts the CLI's sign-in, mcp setup without a key
- Earnie auth login --oidc
- Earnie export -o, -o - to stdout, and SARIF examples in --help
- Earnie export --bom-format sarif
- Filter findings by severity, any facet, a pull request's new findings and source; list the facets
- Add earnie findings list, show and export
- Author policies from the terminal with earnie policy
- Project create --if-not-exists, slug suggestions, help examples
- Add earnie project list, show, create and update

**Crypto**

- The finding sheet shows the asset, the other algorithms at its line and the way in
- Derive and serve the PQC migration priority of each vulnerable finding

**Findings**

- Analysis notes on a finding, from the API, MCP and the CLI
- Earnie_get_finding names a model's licence lineage and ancestors
- Carry a model's ancestors on its enrichment

**Integrations**

- Register an existing GitHub App from an Admin session
- List the branches of a connected repository

**MCP and agents**

- Earnie_check_policy and every problem in a refused try
- Earnie_save_policy and earnie_delete_policy
- Read the policy vocabulary and the organization's policies
- Serve a policy-authoring prompt over prompts/list and prompts/get
- Tell agents how to work with Earnie in initialize instructions

**Notifications**

- Scan_completed kind for webhook-driven CI and SIEM
- Guided setup screens for every channel kind

**Onboarding**

- Coming back from GitHub shows what was added
- Import every ticked repository from the setup wizard

**Policies**

- Finding.path, so a policy can leave out test data
- Say when a keyed create replayed, so the CLI reports already_exists
- Check a draft over REST and describe each catalog field
- Check a draft for every problem, not the first
- Describe every catalog field and resolve its CEL path
- Notify org admins when a policy's agent rule changes
- Refuse a save that sets name, description or agent_rule over its length limit
- Frame the managed block's rule lines as descriptions, not commands
- A copyleft ancestor conflicts with any non-copyleft model licence
- Warn on a model licensed more permissively than its lineage
- Compare a model's licence with its lineage's in policy fields
- License policies read a component's concluded license
- Rank model licence categories and compare a model with its ancestors
- Show where a policy fact came from in the violation detail and the PR comment

**Projects**

- Bulk import takes a repository list and one scan choice
- Let an API key with projects:import import repositories
- Scan a chosen branch on import and connect

**Releasecheck**

- Read server/stable.json and report a missed security fix
- Record the last check result in memory and point the inbox notice at /settings/version

**Reports**

- A SARIF 2.1.0 export of a snapshot's findings

**Review**

- Resolving no longer asks for a concluded license

**SBOM export**

- The Files table is the last one in every report
- Files table in every snapshot report
- Freeze per-file match detail in the snapshot inventory
- The everything package makes every file of a scan as one ZIP
- Seed, e2e-real spec, verify features and changelog for the transitive dependencies option
- Freeze and accept include_transitive_dependencies across the API, estate export and MCP
- Omit declared transitive dependencies on request
- Add include_transitive_dependencies to the export contract
- Name each AIBOM ancestor with its own license
- Export reads the component's concluded license

**Scans**

- Read a scan's dependency licences by the code-match rule
- Fetch ancestor model records
- Walk a model's lineage breadth-first
- List one crypto asset row's findings and its findings per library
- Concluded license on the component, with backfill
- A library row carries its post-quantum support from the dataset
- Keep the provenance and verdict the AI scanners already send
- Keep the provenance, verdict and bias source the AI scanners already send
- Make snippet auto-resolve generally available
- Make snippet classification generally available
- Republish open requests' error checks when When a scan fails changes
- Limit dependency resolution depth or keep declared only

**Triage**

- Earnie_bulk_triage MCP tool
- Serve a model's ancestors and its licence lineage verdict

**Vulnerabilities**

- An unconfirmed status filter, so the five statuses leave unconfirmed rows out
- Mark CVEs of version-unresolved components unconfirmed

**Web interface**

- Show unconfirmed vulnerabilities apart from the five statuses
- Three CLI steps after creating a coding-agent key
- A dismissible security-release banner above every shell page for admins
- Flag a security fix on Settings > Version and in the sidebar
- Settings > Version shows the server version and the release check
- A finding's notes in its sheet, with a composer for writers
- Reports and Models stop repeating what another cell says
- Scan history says the shared gate and runner once
- DataTable folds a column every row agrees on into one line
- Secondary ink reads at APCA Lc 60 or more in both themes
- Download everything on a project's Reports opens the everything package
- Field hints read at 12px across the console
- A problem is one line on a card, and the header is the worst state
- Integrations as small provider cards, key rows and an imports table
- Add channel is a two-step dialog with a preview
- One type scale across the console; Settings fills the sheet
- Last sweep: Self-checks, SSO and Regulations say less
- The Not decided list drops the columns that say nothing
- Scan history and the audit log stop repeating themselves
- Report ledgers read quiet: who under when, formats as text
- A policy page says its rule once, as data
- A list parameter is one chip per value, the rest behind +N
- Policy lists read the rule as data
- Settings lists lead with the entity, chrome on hover
- The project dashboard opens on Needs attention
- Needs attention rows read as a dot and a sentence
- Projects opens on Needs attention and the projects
- The Projects status line reads counts, not shares
- Members carries the last sign-in under the email
- DataTable hideHeader for rows that explain themselves
- Members rows read as content first
- EntityCell and row controls that wait for the row
- Dashboards stop numbering their panels
- Widen the ink scale and add an icon tint
- Scan defaults nests its sections under its settings rail item at lg
- Settings navigation is a grouped rail beside a reading column
- Say where a license and a matched vulnerability come from
- CI token exchange setting and trust rules
- Run the audit log stream from notification settings
- Dashboards drop By policy, Evidence and per-panel CSV export
- Why it's here reads as labelled rows and opens the package in place
- The package panel names its facts and links its anchors
- Settings pages read at the tab strip's width
- Members drops the count line and the Roles section
- Offer projects:import as an Import grant on API keys
- Offer the scan_completed kind in notification rules, seed one
- Add the include transitive dependencies toggle to the export sheets
- Pick the branch to scan on the New scan page
- The model lineage rail shows each ancestor's licence and the conflict
- Conclude a component's license from the Licenses rail
- The Assets rail says what an asset is, where it is, and lists its findings
- Licenses component rail
- The Libraries rail says the next step, groups assets by status and lists findings by place
- One status legend and one Migration column for the crypto tables
- Less text, wave 4: onboarding, shared dialogs and leftovers
- Less text, wave 2: dashboards, scan run, inventories and exports
- Less text, wave 1b: scan configuration, integrations, notifications and SSO
- Rail lines show the effective migration priority
- Noto Sans titles and numerals, and the onboarding pane back on its sheet
- The crypto finding sheet shows its route's values, confidence and entry
- The crypto finding sheet and rails say each fact once
- Undo a Wrong detection from the Cryptography page
- Severity in the Assets rail and open findings in the Libraries rail
- List an asset's open findings in the Cryptography rail and open them in the finding sheet
- Open a Needs attention finding in a sheet on the Cryptography overview
- Show, sort and filter the migration priority on Cryptography
- Search, filter and sort Cryptography's Libraries tab
- Group Cryptography's Needs attention by policy and shorten its rows
- Dependency resolution in Scan configuration, and the limit on the Dependencies page
- Capability names instead of engine names, neutral export identity

**General**

- The package panel lists what a package brings in; the Tree tab goes
- Project Licenses inventory, slice 1 (read, page, grouped table)
- Show the post-quantum migration priorities on the Cryptography overview
- Optional Hugging Face token per organization to verify gated models

### Fixes

**API**

- A pull request scan that introduced a component dates its first sighting
- Require effective_snippet_auto_resolve on the project read

**Authentication**

- A replayed token's 409 no longer tells a signed-in job to fetch a new token
- Count an IPv6 /64 as one client of the token exchange
- A refetch of issuer keys no longer stalls other exchanges
- Refuse a control character in a trust rule's name
- Refuse a trust rule with an unknown condition key
- Refuse control characters in a CI token's iss, jti and claims

**Command-line client**

- Upload a file over one batch window with no other PUT in flight
- Auth login --oidc tells a signed-in job it needs no second sign-in
- Export -o - with --format json keeps stderr one JSON document
- Findings walks drop repeated findings and say when the set changed
- Findings show prints the evidence; --format csv names --file-format
- Project create conflict says whether the name or slug is taken; an archived slug is never reused
- Print the JSON envelope for a wrong argument count under --json

**Database**

- Build the exchanged-key sweep index CONCURRENTLY in 0162
- Drop the rotated_from index; api_keys is too small to need one

**Deployment**

- Send /v1 from Caddy straight to the api
- Ask for the GitHub App name, keep the admin password out of logs and set it once

**Integrations**

- Check the SCANOSS key against /v3/components/status

**MCP and agents**

- Triage without a project, try a saved policy, and clearer save, triage and export answers
- Offer the policy prompt only to keys that can dry-run, and say how to attach without policies:write

**Merge guard**

- Accept a writer's merge-risk assessment on a Dependabot or Renovate PR

**Netguard**

- Block GCP's IPv6 metadata address even with AllowPrivate

**Notifications**

- An email channel refuses a scan_completed rule and the dialog hides it
- Drop kev_sweep_baselines and stop a stuck scan silencing new-vulnerability notices

**Policies**

- A remediation policy does not gate when the SCANOSS API does not provide it
- Component.purl on every finding, a copyleft template that exempts, OSS seeds off crypto, field_unavailable
- Replay a keyed create that names its slug instead of answering slug_taken
- Describe the AI lineage fields main added, and stop pinning the field count
- Keep a policy's line breaks in the list text, in a fenced CEL block
- Return the refused field and limit, and say them in the editor's language
- Size the agent-text caps in bytes from the rune save limits
- Sanitise tenant policy prose on every path that hands it to an agent
- A model the knowledge base did not find reads unverified

**Projects**

- A purge cascades the project's concluded licenses

**Releasecheck**

- A failed stable.json read keeps the last security release
- Link a release that is not the stable to its notes file

**Reports**

- Validate the SARIF log against the 2.1.0 schema and rank alerts without a CVSS score

**Review**

- Keep the Open list visible under a long Resolved list

**SBOM export**

- Dependencies carry the licences their scan saw
- SARIF keeps crypto inventory in the CBOM and caps a run at 25,000 results

**Scans**

- Leave CVEs of versionless components out of vulnerability rollups
- Check the reachability grant before reading the request body
- A rescan runs the default enrichments, not the prior scan's
- Sanitise the policy name earnie_review_code hands to an agent
- A wrong-case parent spelling no longer hides a right one
- Queue a conclusion's policy evaluation on its own transaction
- Split a row's findings on the status facet's decided states
- A qualified or subpath purl keeps its concluded license in the backfill
- Run dependency-build JVMs without the Base64 intrinsic (Java4Shell)
- Hold the provenance and verdict writer for the next release
- Restore the SBOM import default enrichments text

**Triage**

- A resolve that changes a component's conclusion audits it under the store's lock

**Verify**

- Drive-api-key-mcp expects 'Never' and the seed's 7 policies

**Vulnerabilities**

- An unparseable versionless purl is unconfirmed on the policy path too

**Web interface**

- The Approvals tab shows no count until it is known
- Draw no empty Versions chip for a component whose version is unresolved
- Show lockfile-only dependencies in the Review Components view
- A banner dismissal in one tab hides it in every open tab
- The sidebar version line wraps its flag instead of truncating the version
- The collapsed version tooltip is one ICU message
- What it sends opens the public outbound network calls page
- Scan history folds the runner on identity, not display name
- Shared-scan line reads at one size, Models ignores the extension, org Reports e2e reads the folded creator
- The Excel report hint fits the copy budget
- A sheet opened on a package scrolls that package into view
- The empty repository note names Manage on GitHub, the card's button
- Drop the unmeasured time hints from the Add channel rows
- Enter in Add channel skips IME composition and a running save
- Fill pages cap at --content-max like every other page
- The Settings rail sits flush at every width; only the page column is capped
- Regenerate i18n scopes after rebasing on #2538's chip keys
- Parameters lists every value the rule card does not draw
- RuleParts is null for a rule of presence checks alone
- Read stack total labels by row index under Recharts 3.11
- EntityCell wraps free text at a measure
- Members drops a sort the Sort select does not offer
- Scan defaults no longer shifts its panels on load at lg
- The settings rail's groups, pages and sections read as three levels
- A trust rule's mark and actions sit on the name's first line
- A trust rule's mark, name and actions share one centre line
- A code block without line numbers drops its empty gutter
- Trust rules read as rows with the provider's mark, and the CI snippet is highlighted
- The CI token exchange setting sits on its section's panel, not in a second box
- Trust rules stack as cards in the account sheet
- The SPDX picker's mode toggle stays on its input
- Name the statement history list
- Licenses' concluded-license list and license filter options
- A divider separates each policy in a finding's Policy section
- The model strip fills its width and the model card reads quieter
- A low confidence band is the Confidence cell's word, not a sentence too
- A model leaves out an unknown size and source-managed weights
- A license source filter reads as a word, not the API's value
- A concluded license does not rank its group with a verdict it did not get
- The rail reads findings:write through PERMISSIONS
- Who concluded a license reads on its own line in the narrow cell
- The rail says which ids a concluded license takes
- The Where hint is one translated message, not two joined fragments
- The Libraries brief drops its Migrate by year; dates stay in the legend and the finding sheet
- A Where row shows its library's migration only beside a quantum-vulnerable asset
- The Assets rail's priority line drops the year; dates stay in the legend and the finding sheet
- Key the rail's finding reads under pages so a priority change refreshes them
- A rail fact names its source only when the cell label does not
- Rail text buttons line up with the text above them
- Even spacing around the dot between a library's version and how it comes in
- The crypto status legend works on a phone
- The Vulnerable line names the 2030 to 2035 window, not one year
- A Needs attention route tells a screen reader how many libraries it crosses
- The severity chart keeps its labels on hover and shows the breakdown of a part
- Make Cryptography match the approved mockups
- Dashboard blocked row says Request approval, not exception

**General**

- Drop the sidebar version, the untouched headline count and the no-manifest crypto warning

### Upgrade steps

**Review before upgrading:**

- `tenant.env` keys were removed: delete them from your file if you set them.
- 25 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.21.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

**Added**

- `EARNIE_CI_OIDC_ALLOW_PRIVATE_ISSUERS`, default `false`. CI token exchange (Settings > Service accounts) fetches the signing keys of the issuer a trust rule names: GitHub Actions, gitlab.com or your GitLab. Set to true only when that GitLab is on a private address (RFC 1918, loopback): the keys may then be fetched from one, and a rule may name a plain-http issuer on a loopback host, for testing. Off by default, so keys are fetched from public addresses over https only. Cloud metadata addresses stay blocked either way.
- `MCP_OAUTH_SESSION_TTL`, default empty. MCP and CLI sign-in through your SSO is turned on by an Admin in Settings > Single sign-on, not here (it needs EARNIE_PUBLIC_BASE_URL on https). See docs/deploy/mcp-sign-in.md. How long one sign-in of an MCP client lasts before the developer signs in again: a duration from 1h to 2160h. Empty keeps 168h, 7 days.

**Removed**

- `SCANS_CRYPTO_DEP_WORKERS` (was `0`)
- `SCANS_SANDBOX_FINDINGS_CACHE` (was `true`)
- `SCANS_SANDBOX_FINDINGS_CACHE_HARVEST` (was `true`)
- `SCANS_SANDBOX_FINDINGS_CACHE_MAX_MB` (was `64`)

### Database migrations

25 new, applied in order by the `migrate` service on start.

**`0152_scan_configuration_dependency_resolution`**

```sql
ALTER TABLE public.org_scan_configurations
  ADD COLUMN dependency_resolution JSONB NOT NULL DEFAULT '{}'::jsonb;

ALTER TABLE public.project_scan_configurations
  ADD COLUMN dependency_resolution JSONB NOT NULL DEFAULT '{}'::jsonb;
```

**`0153_huggingface_tokens`**

```sql
CREATE TABLE public.huggingface_tokens (
  organization_id UUID        PRIMARY KEY REFERENCES public.organizations (id) ON DELETE CASCADE,
  token_enc       BYTEA       NOT NULL CHECK (octet_length(token_enc) > 0),
  token_key_ref   TEXT        NOT NULL CHECK (token_key_ref <> ''),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**`0154_crypto_migration_overrides`**

```sql
CREATE TABLE public.crypto_migration_overrides (
    id            BIGINT      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    org_id        UUID        NOT NULL REFERENCES public.organizations(id),
    project_id    UUID        NOT NULL REFERENCES public.projects(id) ON DELETE RESTRICT,
    identity_hash TEXT        NOT NULL CHECK (identity_hash <> ''),
    finding_id    UUID        NOT NULL,
    kind          TEXT        NOT NULL CHECK (kind IN ('priority', 'accepted_risk', 'postponed', 'cleared')),
    level         TEXT        CHECK (level IN ('P1', 'P2', 'P3')),
    until         DATE,
    comment       TEXT        NOT NULL DEFAULT '',
    actor_kind    TEXT        NOT NULL CHECK (actor_kind IN ('user', 'api_key')),
    actor_id      UUID        NOT NULL,
    actor_display TEXT        NOT NULL DEFAULT '',
    request_id    UUID        NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT crypto_migration_overrides_level CHECK ((kind = 'priority') = (level IS NOT NULL)),
    CONSTRAINT crypto_migration_overrides_until CHECK ((kind = 'postponed') = ("until" IS NOT NULL)),
    CONSTRAINT crypto_migration_overrides_comment CHECK (kind = 'cleared' OR btrim(comment) <> '')
);

CREATE INDEX crypto_migration_overrides_latest
    ON public.crypto_migration_overrides (project_id, identity_hash, id DESC);

CREATE TABLE public.crypto_migration_override_requests (
    org_id        UUID        NOT NULL REFERENCES public.organizations(id),
    request_id    UUID        NOT NULL,
    project_id    UUID        NOT NULL,
    identity_hash TEXT        NOT NULL,
    fingerprint   TEXT        NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (org_id, request_id)
);

CREATE FUNCTION public.crypto_migration_overrides_append_only() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION '% is append-only', TG_TABLE_NAME USING ERRCODE = 'integrity_constraint_violation';
END $$;

CREATE TRIGGER crypto_migration_overrides_append_only
    BEFORE UPDATE OR DELETE ON public.crypto_migration_overrides
    FOR EACH ROW EXECUTE FUNCTION public.crypto_migration_overrides_append_only();

CREATE TRIGGER crypto_migration_override_requests_append_only
    BEFORE UPDATE OR DELETE ON public.crypto_migration_override_requests
    FOR EACH ROW EXECUTE FUNCTION public.crypto_migration_overrides_append_only();
```

**`0155_projects_import_permission`**

```sql
UPDATE roles
SET permissions = array_append(permissions, 'projects:import')
WHERE name IN ('admin', 'operator')
  AND is_system = TRUE
  AND NOT ('projects:import' = ANY(permissions));
```

**`0156_import_batch_api_key`**

```sql
ALTER TABLE public.project_import_batches
  ADD COLUMN created_by_api_key_id UUID;
```

**`0157_api_key_rotated_from`**

```sql
ALTER TABLE public.api_keys
    ADD COLUMN rotated_from_id UUID REFERENCES public.api_keys (id) ON DELETE SET NULL;
```

**`0158_audit_stream`**

```sql
CREATE SEQUENCE public.audit_log_stream_seq AS BIGINT;

ALTER TABLE public.audit_log_entries
    ADD COLUMN stream_xid BIGINT,
    ADD COLUMN stream_seq BIGINT;

ALTER TABLE public.audit_log_entries
    ALTER COLUMN stream_xid SET DEFAULT (pg_current_xact_id()::text::bigint),
    ALTER COLUMN stream_seq SET DEFAULT nextval('public.audit_log_stream_seq');

CREATE TABLE public.audit_stream_settings (
    org_id               UUID        PRIMARY KEY REFERENCES public.organizations(id) ON DELETE RESTRICT,
    channel_id           UUID        NOT NULL,
    enabled              BOOLEAN     NOT NULL DEFAULT TRUE,
    cursor_xid           BIGINT      NOT NULL,
    cursor_seq           BIGINT      NOT NULL,
    last_event_id        UUID,
    last_delivered_at    TIMESTAMPTZ,
    delivered_total      BIGINT      NOT NULL DEFAULT 0,
    last_error           TEXT,
    last_error_at        TIMESTAMPTZ,
    consecutive_failures INT         NOT NULL DEFAULT 0,
    next_attempt_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    lease_id             UUID,
    lease_until          TIMESTAMPTZ,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**`0159_audit_stream_cursor_index`**

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_audit_log_stream_position
    ON public.audit_log_entries (org_id, stream_xid, stream_seq)
    WHERE stream_xid IS NOT NULL;
```

**`0160_service_accounts`**

```sql
CREATE TABLE public.service_accounts (
    id              UUID        PRIMARY KEY,
    organization_id UUID        NOT NULL REFERENCES public.organizations (id),
    name            TEXT        NOT NULL,
    description     TEXT        NOT NULL DEFAULT '',
    scopes          TEXT[]      NOT NULL,
    project_ids     UUID[]      NOT NULL DEFAULT '{}',
    created_by      UUID        NOT NULL REFERENCES public.users (id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    disabled_at     TIMESTAMPTZ NULL,
    disabled_by     UUID        NULL REFERENCES public.users (id)
);

CREATE UNIQUE INDEX service_accounts_org_active_name
    ON public.service_accounts (organization_id, lower(name))
    WHERE disabled_at IS NULL;

ALTER TABLE public.api_keys
    ADD COLUMN service_account_id UUID NULL REFERENCES public.service_accounts (id);

UPDATE roles
SET permissions = array_append(permissions, 'serviceaccounts:read')
WHERE name = 'admin'
  AND is_system = TRUE
  AND NOT ('serviceaccounts:read' = ANY(permissions));

UPDATE roles
SET permissions = array_append(permissions, 'serviceaccounts:write')
WHERE name = 'admin'
  AND is_system = TRUE
  AND NOT ('serviceaccounts:write' = ANY(permissions));
```

**`0161_ci_oidc_token_exchange`**

```sql
CREATE TABLE public.ci_trust_rules (
    id                 UUID        PRIMARY KEY,
    organization_id    UUID        NOT NULL REFERENCES public.organizations (id),
    service_account_id UUID        NOT NULL REFERENCES public.service_accounts (id),
    name               TEXT        NOT NULL,
    provider           TEXT        NOT NULL CHECK (provider IN ('github_actions', 'gitlab')),
    issuer             TEXT        NOT NULL,
    audience           TEXT        NOT NULL,
    conditions         JSONB       NOT NULL,
    token_ttl_minutes  INT         NOT NULL CHECK (token_ttl_minutes BETWEEN 1 AND 60),
    created_by         UUID        NOT NULL REFERENCES public.users (id),
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at         TIMESTAMPTZ NULL,
    deleted_by         UUID        NULL REFERENCES public.users (id),
    last_exchanged_at  TIMESTAMPTZ NULL
);

CREATE INDEX ci_trust_rules_org_issuer
    ON public.ci_trust_rules (organization_id, issuer)
    WHERE deleted_at IS NULL;

CREATE INDEX ci_trust_rules_service_account
    ON public.ci_trust_rules (service_account_id);

CREATE TABLE public.ci_token_exchanges (
    issuer     TEXT        NOT NULL,
    jti        TEXT        NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (issuer, jti)
);

CREATE INDEX ci_token_exchanges_expires_at
    ON public.ci_token_exchanges (expires_at);

ALTER TABLE public.api_keys
    ADD COLUMN trust_rule_id UUID NULL REFERENCES public.ci_trust_rules (id);


ALTER TABLE public.organizations
    ADD COLUMN ci_token_exchange_enabled    BOOLEAN     NOT NULL DEFAULT FALSE,
    ADD COLUMN ci_token_exchange_updated_at TIMESTAMPTZ NULL,
    ADD COLUMN ci_token_exchange_updated_by UUID        NULL REFERENCES public.users (id);
```

**`0162_api_keys_exchanged_expiry_index`**

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS api_keys_exchanged_expiry
    ON public.api_keys (expires_at, id)
    WHERE trust_rule_id IS NOT NULL;
```

**`0163_finding_notes`**

```sql
CREATE TABLE public.finding_notes (
    id            BIGINT      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    org_id        UUID        NOT NULL REFERENCES public.organizations(id),
    project_id    UUID        NOT NULL REFERENCES public.projects(id) ON DELETE RESTRICT,
    identity_hash TEXT        NOT NULL CHECK (identity_hash <> ''),
    finding_id    UUID        NOT NULL,
    body          TEXT        NOT NULL CHECK (body = btrim(body) AND char_length(body) BETWEEN 1 AND 4000),
    actor_kind    TEXT        NOT NULL CHECK (actor_kind IN ('user', 'api_key')),
    actor_id      UUID        NOT NULL,
    actor_display TEXT        NOT NULL DEFAULT '',
    request_id    UUID        NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT finding_notes_request UNIQUE (org_id, request_id)
);

CREATE INDEX finding_notes_latest
    ON public.finding_notes (project_id, identity_hash, id DESC);

CREATE FUNCTION public.finding_notes_append_only() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
    RAISE EXCEPTION '% is append-only', TG_TABLE_NAME USING ERRCODE = 'integrity_constraint_violation';
END $$;

CREATE TRIGGER finding_notes_append_only
    BEFORE UPDATE OR DELETE ON public.finding_notes
    FOR EACH ROW EXECUTE FUNCTION public.finding_notes_append_only();
```

**`0164_mcp_oauth`**

```sql
CREATE TABLE public.oauth_clients (
    client_id     TEXT        PRIMARY KEY,
    client_name   TEXT        NOT NULL CHECK (octet_length(client_name) <= 100),
    redirect_uris TEXT[]      NOT NULL CHECK (cardinality(redirect_uris) BETWEEN 1 AND 10),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_used_at  TIMESTAMPTZ NULL
);

CREATE INDEX oauth_clients_last_heard
    ON public.oauth_clients ((COALESCE(last_used_at, created_at)));

ALTER TABLE public.sessions ADD COLUMN client_id TEXT NULL;

ALTER TABLE public.sessions
    ADD CONSTRAINT sessions_client_id_fkey
    FOREIGN KEY (client_id) REFERENCES public.oauth_clients (client_id) ON DELETE CASCADE
    NOT VALID;

CREATE TABLE public.oauth_consents (
    user_id         UUID        NOT NULL REFERENCES public.users (id) ON DELETE CASCADE,
    client_id       TEXT        NOT NULL REFERENCES public.oauth_clients (client_id) ON DELETE CASCADE,
    redirect_target TEXT        NOT NULL CHECK (octet_length(redirect_target) BETWEEN 1 AND 2048),
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, client_id, redirect_target)
);

CREATE INDEX oauth_consents_client ON public.oauth_consents (client_id);
CREATE INDEX oauth_consents_granted_at ON public.oauth_consents (granted_at);

CREATE TABLE public.oauth_authorization_requests (
    id             UUID        PRIMARY KEY,
    user_id        UUID        NOT NULL REFERENCES public.users (id) ON DELETE CASCADE,
    client_id      TEXT        NOT NULL REFERENCES public.oauth_clients (client_id) ON DELETE CASCADE,
    redirect_uri   TEXT        NOT NULL,
    code_challenge TEXT        NOT NULL CHECK (length(code_challenge) = 43),
    state          TEXT        NOT NULL,
    resource       TEXT        NOT NULL,
    scope          TEXT        NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at     TIMESTAMPTZ NOT NULL,
    decided_at     TIMESTAMPTZ NULL
);

CREATE INDEX oauth_authorization_requests_expires_at
    ON public.oauth_authorization_requests (expires_at);
CREATE INDEX oauth_authorization_requests_client
    ON public.oauth_authorization_requests (client_id);

CREATE TABLE public.oauth_authorization_codes (
    code_hash         TEXT        PRIMARY KEY,
    user_id           UUID        NOT NULL REFERENCES public.users (id) ON DELETE CASCADE,
    organization_id   UUID        NOT NULL REFERENCES public.organizations (id) ON DELETE CASCADE,
    client_id         TEXT        NOT NULL REFERENCES public.oauth_clients (client_id) ON DELETE CASCADE,
    redirect_uri      TEXT        NOT NULL,
    code_challenge    TEXT        NOT NULL CHECK (length(code_challenge) = 43),
    resource          TEXT        NOT NULL,
    expires_at        TIMESTAMPTZ NOT NULL,
    consumed_at       TIMESTAMPTZ NULL,
    session_family_id UUID        NULL
);

CREATE INDEX oauth_authorization_codes_expires_at
    ON public.oauth_authorization_codes (expires_at);
CREATE INDEX oauth_authorization_codes_client
    ON public.oauth_authorization_codes (client_id);
```

**`0165_sessions_client_index`**

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS sessions_client
    ON public.sessions (client_id)
    WHERE client_id IS NOT NULL;
```

**`0166_oauth_access_kind`**

```sql
SET LOCAL lock_timeout = '5s';

ALTER TABLE public.oauth_authorization_requests
    ADD COLUMN access TEXT NOT NULL DEFAULT 'mcp' CHECK (access IN ('mcp', 'api'));
ALTER TABLE public.oauth_authorization_codes
    ADD COLUMN access TEXT NOT NULL DEFAULT 'mcp' CHECK (access IN ('mcp', 'api'));

ALTER TABLE public.sessions ADD COLUMN client_access TEXT NULL;
ALTER TABLE public.sessions
    ADD CONSTRAINT sessions_client_access_check
    CHECK (client_access IS NULL OR (client_id IS NOT NULL AND client_access IN ('mcp', 'api')))
    NOT VALID;

ALTER TABLE public.oauth_consents ADD COLUMN api_granted_at TIMESTAMPTZ NULL;
```

**`0167_oauth_device_authorization`**

```sql
SET LOCAL lock_timeout = '5s';

ALTER TABLE public.oauth_clients
    ADD COLUMN grant_types TEXT[] NOT NULL DEFAULT '{authorization_code,refresh_token}';
ALTER TABLE public.oauth_clients
    ADD CONSTRAINT oauth_clients_grant_types_check
    CHECK (cardinality(grant_types) >= 1
       AND grant_types <@ ARRAY['authorization_code', 'refresh_token', 'urn:ietf:params:oauth:grant-type:device_code']);

ALTER TABLE public.oauth_clients DROP CONSTRAINT oauth_clients_redirect_uris_check;
ALTER TABLE public.oauth_clients
    ADD CONSTRAINT oauth_clients_redirect_uris_check
    CHECK (cardinality(redirect_uris) <= 10
       AND (cardinality(redirect_uris) >= 1 OR NOT ('authorization_code' = ANY (grant_types))));

CREATE TABLE public.oauth_device_authorizations (
    device_code_hash  TEXT        PRIMARY KEY,
    user_code         TEXT        NOT NULL CHECK (user_code ~ '^[BCDFGHJKLMNPQRSTVWXZ]{8}$'),
    client_id         TEXT        NOT NULL REFERENCES public.oauth_clients (client_id) ON DELETE CASCADE,
    access            TEXT        NOT NULL CHECK (access IN ('mcp', 'api')),
    resource          TEXT        NOT NULL,
    scope             TEXT        NOT NULL,
    status            TEXT        NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'approved', 'denied')),
    user_id           UUID        NULL REFERENCES public.users (id) ON DELETE CASCADE,
    organization_id   UUID        NULL REFERENCES public.organizations (id) ON DELETE CASCADE,
    interval_seconds  INTEGER     NOT NULL CHECK (interval_seconds BETWEEN 1 AND 600),
    requested_from    TEXT        NOT NULL DEFAULT '' CHECK (octet_length(requested_from) <= 64),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at        TIMESTAMPTZ NOT NULL,
    last_polled_at    TIMESTAMPTZ NULL,
    decided_at        TIMESTAMPTZ NULL,
    consumed_at       TIMESTAMPTZ NULL,
    session_family_id UUID        NULL,
    CHECK ((status = 'pending') = (decided_at IS NULL)),
    CHECK (status = 'pending' OR user_id IS NOT NULL),
    CHECK (status <> 'approved' OR organization_id IS NOT NULL),
    CHECK (consumed_at IS NULL OR status = 'approved')
);

CREATE UNIQUE INDEX oauth_device_authorizations_pending_user_code
    ON public.oauth_device_authorizations (user_code)
    WHERE status = 'pending';
CREATE INDEX oauth_device_authorizations_expires_at
    ON public.oauth_device_authorizations (expires_at);
CREATE INDEX oauth_device_authorizations_client
    ON public.oauth_device_authorizations (client_id);
CREATE INDEX oauth_device_authorizations_user
    ON public.oauth_device_authorizations (user_id)
    WHERE user_id IS NOT NULL;
```

**`0168_mcp_sign_in_setting`**

```sql
SET LOCAL lock_timeout = '5s';

ALTER TABLE public.organizations
    ADD COLUMN mcp_sign_in_enabled    BOOLEAN     NOT NULL DEFAULT FALSE,
    ADD COLUMN mcp_sign_in_enabled_at TIMESTAMPTZ NULL,
    ADD COLUMN mcp_sign_in_updated_at TIMESTAMPTZ NULL,
    ADD COLUMN mcp_sign_in_updated_by UUID        NULL REFERENCES public.users (id);
```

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

**`0003_root_depth_limit`**

```sql
ALTER TABLE depgraph.roots ADD COLUMN depth_limit INTEGER NULL;
ALTER TABLE depgraph.roots ADD CONSTRAINT roots_depth_limit_positive CHECK (depth_limit >= 1) NOT VALID;
```

**`0009_drop_kev_sweep_baselines`**

```sql
DROP TABLE IF EXISTS notifications.kev_sweep_baselines;
```

**`0010_agent_rule_changed_kind`**

```sql
ALTER TABLE notifications.notifications DROP CONSTRAINT notifications_kind_class;
ALTER TABLE notifications.notifications ADD CONSTRAINT notifications_kind_class CHECK (
    (kind IN ('kev_exposure', 'cra_deadline', 'new_vulnerability') AND class = 'security') OR
    (kind IN ('gate_failed', 'approval_requested', 'approval_decided', 'agent_rule_changed') AND class = 'policy') OR
    (kind IN ('member_added', 'release_available') AND class = 'account')
);

ALTER TABLE notifications.notification_rules DROP CONSTRAINT notification_rules_kinds;
ALTER TABLE notifications.notification_rules ADD CONSTRAINT notification_rules_kinds CHECK (
    (class = 'security' AND kinds <@ ARRAY['kev_exposure', 'cra_deadline', 'new_vulnerability']) OR
    (class = 'policy'   AND kinds <@ ARRAY['gate_failed', 'approval_requested', 'approval_decided', 'agent_rule_changed']) OR
    (class = 'account'  AND kinds <@ ARRAY['member_added', 'release_available'])
);
```

**`0011_scan_completed_kind`**

```sql
ALTER TABLE notifications.notifications DROP CONSTRAINT notifications_kind_class;
ALTER TABLE notifications.notifications ADD CONSTRAINT notifications_kind_class CHECK (
    (kind IN ('kev_exposure', 'cra_deadline', 'new_vulnerability') AND class = 'security') OR
    (kind IN ('gate_failed', 'approval_requested', 'approval_decided', 'agent_rule_changed', 'scan_completed') AND class = 'policy') OR
    (kind IN ('member_added', 'release_available') AND class = 'account')
);

ALTER TABLE notifications.notification_rules DROP CONSTRAINT notification_rules_kinds;
ALTER TABLE notifications.notification_rules ADD CONSTRAINT notification_rules_kinds CHECK (
    (class = 'security' AND kinds <@ ARRAY['kev_exposure', 'cra_deadline', 'new_vulnerability']) OR
    (class = 'policy'   AND kinds <@ ARRAY['gate_failed', 'approval_requested', 'approval_decided', 'agent_rule_changed', 'scan_completed']) OR
    (class = 'account'  AND kinds <@ ARRAY['member_added', 'release_available'])
);
```

**`0015_include_transitive_dependencies`**

```sql
ALTER TABLE sbom.snapshots
    ADD COLUMN include_transitive_dependencies BOOLEAN NOT NULL DEFAULT TRUE;
```

**`0083_component_concluded_licenses`**

```sql
CREATE TABLE scans.component_concluded_licenses (
    project_id     UUID        NOT NULL REFERENCES public.projects(id) ON DELETE CASCADE,
    component_id   UUID        NOT NULL REFERENCES scans.components(id) ON DELETE CASCADE,
    spdx_id        TEXT        NOT NULL CHECK (spdx_id <> '' AND length(spdx_id) <= 256),
    set_by_kind    TEXT        NOT NULL,
    set_by_id      UUID        NOT NULL,
    set_by_display TEXT        NOT NULL DEFAULT '',
    set_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (project_id, component_id)
);

INSERT INTO scans.component_concluded_licenses
    (project_id, component_id, spdx_id, set_by_kind, set_by_id, set_by_display, set_at)
SELECT DISTINCT ON (f.project_id, c.id)
       f.project_id,
       c.id,
       btrim(r.concluded_license),
       r.resolved_by_actor_kind,
       r.resolved_by_actor_id,
       COALESCE(
           (SELECT u.email FROM public.users u WHERE u.id = r.resolved_by_actor_id),
           (SELECT k.name FROM public.api_keys k WHERE k.id = r.resolved_by_actor_id),
           ''),
       r.created_at
FROM public.resolutions r
JOIN public.findings f ON f.id = r.finding_id AND f.resolution_id = r.id
CROSS JOIN LATERAL (SELECT substring(r.scope_value FROM '^[^?#]*') AS base,
                           COALESCE(substring(r.scope_value FROM '[?#].*$'), '') AS tail) p
JOIN scans.components c
  ON c.purl = regexp_replace(p.base, '@[^@/]*$', '') || p.tail
 AND COALESCE(c.version, '') = COALESCE((regexp_match(p.base, '@([^@/]*)$'))[1], '')
WHERE r.scope_kind = 'purl'
  AND r.status <> 'reverted'
  AND btrim(COALESCE(r.concluded_license, '')) <> ''
ORDER BY f.project_id, c.id, r.created_at DESC, r.id DESC
ON CONFLICT (project_id, component_id) DO NOTHING;
```

### Outbound network destinations

New or changed `tenant.env` keys that name a destination:

- `EARNIE_CI_OIDC_ALLOW_PRIVATE_ISSUERS`: `gitlab.com`. CI token exchange (Settings > Service accounts) fetches the signing keys of the issuer a trust rule names: GitHub Actions, gitlab.com or your GitLab. Set to true only when that GitLab is on a private address (RFC 1918, loopback): the keys may then be fetched from one, and a rule may name a plain-http issuer on a loopback host, for testing. Off by default, so keys are fetched from public addresses over https only. Cloud metadata addresses stay blocked either way.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Tidy earnie-api and earnie for the otel and CLI dependency updates
- Bump @xyflow/react from 12.12.1 to 13.0.2 in /web
- Bump the web-minor-patch group in /web with 10 updates
- Bump the go-minor-patch group
- Bump @playwright/test in /web/e2e-real
- Bump golang.org/x/tools
- Bump golang
- Bump go.opentelemetry.io/otel/trace in /platform
- Bump go.opentelemetry.io/otel/trace in /cmd/earnie-admin
- Bump the web-minor-patch group across 1 directory with 13 updates
- Bump github.com/jackc/pgx/v5 from 5.12.0 to 5.13.0 in /pkg/triagesdk in the go-minor-patch group
- Bump github.com/oapi-codegen/runtime from 1.8.0 to 1.9.0 in /pkg/earnieclient in the go-minor-patch group
- Bump alpine from `2e0b81d` to `49340b3` in the docker-bases group across 1 directory
- Bump the go-minor-patch group across 1 directory with 5 updates
- Bump @vitejs/plugin-react from 5.2.0 to 6.2.1 in /web
- Split the cmd/earnie-api tests across two legs by test name

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.12.0 and v0.21.0 is marked as a security fix.
<!-- /earnie:stable-changes -->
