# Earnie v0.33.0

<!-- earnie:stable -->
**v0.33.0 is a stable release.** Promoted on 2026-12-21. Upgrade test: https://github.com/scanoss/earnie/actions/runs/50807004973. Supported until the second stable release after it is promoted.
<!-- /earnie:stable -->

Released 2026-12-21.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.33.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.33.0`

<!-- earnie:stable-changes -->
## Changes since v0.21.0

For an admin moving from v0.21.0 to v0.33.0.

### Weekly releases included

- v0.21.1
- v0.22.0
- v0.23.0
- v0.23.1
- v0.24.0
- v0.25.0
- v0.26.0
- v0.27.0
- v0.28.0
- v0.29.0
- v0.30.0
- v0.31.0
- v0.32.0
- v0.33.0

### What's new

**Breaking changes**

- Command-line client: Earnie mcp setup is global by default; --repo commits a repository binding

**API**

- Wire the fix pull request job, adapters and webhook
- Document :purge as deleting a project and its history
- Expose crypto classifications, derived curve and DH group in the contract

**Ai**

- Accept MCP servers found in code in AI usage scans

**Ai usage**

- Report agent tools and AI API keys from the scanoss-cli SDK

**Audit**

- Record policy.baseline_applied

**Command-line client**

- Manage custom licences and conclude a licence from the CLI
- Earnie policy baseline proposes and applies the guided policy baseline
- User-level hooks bind each checkout to its Earnie project at session start

**Crypto**

- Store every classification profile's verdict on crypto findings

**Deployment**

- Add a per-tenant Maven Central cache for the dependency sandbox

**Findings**

- Group prompt_flow findings by their first CWE
- Report the highest AI risk of a review group
- Add the AI usage types scanoss-cli rules report
- Filter facets read the derived curve, its source and the DH group
- A CVE past every fixed version is unconfirmed on the finding

**Fixes**

- Validate the exact preview without opening a pull request
- Compare advisory matches before opening fix PRs and MRs
- Check resolved versions before pushing a fix branch
- Pin transitive dependencies in npm and Maven manifests

**Integrations**

- A GitHub connection can open a fix as a pull request

**Licenses**

- Count the components incompatible with the distribution license, and filter to them
- Licenses opens the package sheet, with license and copyright evidence
- Evidence returns the whole file its range points into
- Show upstream license and copyright evidence on demand

**MCP and agents**

- Manage custom licences and conclude a licence over MCP
- Instructions and the project argument name the checkout's bound project

**Policies**

- Gate AI findings on risk, reachability, OWASP category and MCP verdict
- Policies read a custom licence's name, link and category
- Earnie_policy_baseline and earnie_apply_policy_baseline MCP tools
- Policy-baseline preview and apply routes
- Preview and apply a policy baseline in the service
- Propose a policy baseline from how a project ships
- Offer GPL-2.0, GPL-3.0-or-later, AGPL-3.0-or-later and SSPL-1.0 in block-banned-licenses
- Evaluate licenses against the project's OSADL compatibility
- Classification-profile template and the NSA and CNSA 2.0 sets

**Purl**

- Pin the Go release the standard library is declared at
- Tell whether a version is at or past every fixed version

**Review**

- One pane at a time on small screens
- Files and Findings in two panes with a decision bar
- One component pane in Components mode
- Group the Components list by what the reviewer does

**SBOM export**

- Carry custom licence names and text in SPDX and CycloneDX exports

**Scans**

- A lockfile sandbox mode refreshes lockfiles for a fix
- Key prompt_flow findings by their source too
- Keep the route, source and sink of prompt_flow findings
- Refuse archived or unknown custom licences when concluding, and name them on reads
- Expose the custom licence catalogue over the API
- Audit and serve the custom licence catalogue
- Add custom licence catalogue table
- Opt-in retention for merge-request runs
- Resolve Maven Central through a sandbox mirror when configured
- Hand reach the scan's SCANOSS result behind a switch
- Run vulnerability reachability on its own queue and worker
- Return OSADL lists and the distribution verdict on the license rail
- Name the license a project is distributed under
- Store OSADL compatibility lists with license obligations
- Run scanoss-cli v0.23.2 with the advisory lookup grant
- Pass SCANOSS_RULESET_PUBKEYS to crypto-finder
- Run the AI usage SDK offline in tests and seed, and count its detection types
- Take AI usage in source code only from the scanoss-cli SDK
- Find AI usage in source code with the scanoss-cli SDK
- Leave CVEs past every fixed version out of the rollups

**Triage**

- Serve the route of prompt_flow findings

**Vulnerabilities**

- Open a fix as a GitLab merge request
- Open and follow a fix pull request over MCP and the CLI
- Open a fix pull request over REST, behind fixes:write
- Record, run and track a fix pull request
- The fix plan's upgrades as a patch over REST, MCP and the CLI
- Declared manifests, policy today and patch availability on fix plan items
- Fix plan over MCP and the CLI
- Fix plan over REST, from remediation answers and advisories
- Dependency relation, filter and provenance of a vulnerable package
- Reach code in a file frame, dependency messages and realistic seed chains
- Explain a parked reach card as not confirmed yet
- Explain the graph_stale reachability reason
- Say a component version past every fix is, and set only the version in mono
- Page the list by component version with group=component
- Carry reach's call-site evidence on reachability chain frames
- Reachability summary and pending status filter on the list
- Show each CVE's summary
- Sort the list by any column
- List a CVE past every fixed version as unconfirmed

**Vulnreach**

- Show a pending reachability state while the job is queued or running

**Web interface**

- The distribution license sits on the Licenses header's scan row
- Say merge request on GitLab projects' fixes
- Open a fix as a GitHub pull request from the Fixes page
- The Fixes page, a project's fix plan with a pull request preview
- What to change in the package sheet, from the fix plan
- OSADL lists as tabs with counts, chips and a filter
- Show GitHub owner avatars and offline ecosystem marks for components
- Found in opens each file's code in place
- One package sheet for Vulnerabilities and Dependencies
- Code in the crypto finding sheet scrolls by default, with a wrap toggle
- A classification list's dates show on hover of its verdict
- Classification profiles on the Asset facts grid, verdict next to the list name
- Compact classification profiles and wrapped code in the crypto finding sheet
- Show a truncated prompt_flow route as an unconfirmed source
- Show the route of prompt_flow findings and list decided places apart in the AI usage sheet
- Name prompt_flow groups by their CWE
- Offer custom licences when concluding a component's licence
- Settings page to manage custom licences
- The onboarding policy step is the guided baseline
- Guided policy baseline console page
- Name the distribution license and show OSADL compatibility on the Licenses page
- By component view on the vulnerabilities page
- Vulnerability call chains as routes with code and values
- Reachability funnel on the vulnerabilities page
- Delete a project from the list, its dashboard and the archived page
- The classification template's rule reads as a sentence, not CEL
- Show the risk, reachability and MCP verdict of AI usage
- Filter crypto findings by curve source and DH group
- Show each classification profile's verdict, the derived curve and the DH group on the crypto finding sheet
- Show a CVE past every fixed version as unconfirmed
- Review explains why SCANOSS listed a candidate
- List the other candidates a confirm_match resolves before it writes
- Upstream links and a component decision note in Review
- A personal API key can decide policy approvals from the console

### Fixes

**API**

- Require an explicit database before migrations or job startup

**Ai usage**

- Keep a module entry from stretching the code block
- Name the usage column for every kind of row

**Authentication**

- A disabled service account's trust rules no longer block CI exchange

**Command-line client**

- Earnie policy baseline says when a member was not evaluated
- Policy baseline heading reads 'for distribution on_prem'
- Project FieldEntry.keys into the CLI contract
- A home file uninstall cannot read no longer stops it
- Remove and report Earnie entries an earlier CLI left in the home files
- Follow CLAUDE_CONFIG_DIR and CODEX_HOME in mcp setup, uninstall and doctor
- Skip only a symlinked instructions file, not a broken block
- A symlinked instructions file no longer unbinds the checkout
- Report user-level hooks in plain earnie mcp doctor
- EARNIE_PROJECT only breaks a tie for the user-level hooks
- A Project the server refuses is not named to the agent
- EARNIE_PROJECT binds a user-level hook's checkout only with Earnie evidence
- Cache a remote that matches no Project for an hour
- Keep a --no-hooks opt-out across later global setups
- Leave a committed block for another Project untouched
- EARNIE_PROJECT beats a committed policy block
- Tell earnie mcp review why the checkout has no Project
- Keep an expired binding for the per-turn review
- Find a repository setup run from a subdirectory
- The home directory's hook file is the user's, not a repository's
- Accept a policy context requested by the Project's slug

**Deployment**

- Keep the Maven cache under EARNIE_DATA_DIR
- Make the Maven Central cache opt-in on MAVEN_MIRROR_PORT
- Recreate caddy when an upgrade changes the Caddyfile
- Pin the scanoss.go module hash for the scanoss-cli install
- Excuse the vuln reach sandbox grant env keys in the env inventory

**Findings**

- Apply statements to past_fixed_version on the finding list
- Apply statements to past_fixed_version in the REST finding detail

**Fixes**

- Say which package to change for a transitive fix

**Licenses**

- The license links sit under the licenses, and an evidence row's chevron centres on its name
- The package sheet reads the scan's dependency graph when it holds the package
- A declared license a file also reads is one evidence row, with its sample

**Policies**

- An attached seed policy already governs the baseline member it equals
- Earnie_policy_baseline says when a member was not evaluated
- MCP and CLI baselines name no module the caller cannot see
- The baseline never names a module the caller cannot see
- Baseline preview reads findings once and marks only enabled equivalents
- Compare a deprecated GNU license id under its current id
- Earnie_policy_catalog lists each set member's values
- Name the NSA set "NSA — PQC inventory" so it fits the framework facet
- The classification template's agent rule reads as an instruction
- The classification template flags deprecated by default, so CNSA 2.0 warns on classical crypto
- Keep the from-templates handler's doc comment on the method, not the request cap
- From-templates takes {slug, values} items, so one template can be added at two profiles
- Resolve the AI vendors the scanoss-cli SDK names
- Refuse a keyed field read without a key

**Projects**

- Record narrowed credentials on project.purged
- Refuse a purge that would end credentials the caller cannot manage

**Purl**

- Name no common fix for a non-numeric installed version

**Queue**

- Read EnqueueVulnReach's two results in the depgraph-wait test

**SBOM export**

- Drop the blocking index from the report cleanup migration
- Journal a deleted project report's files for cleanup
- Name a Go module by its module path in CycloneDX too

**Scans**

- Lint the evidence client and its test
- Preserve the declared license expression during enrichment
- Retain eligible vendored Go sources for folder reachability
- Show Remediation Intelligence source-repository answers, read through the scanoss.go SDK
- An RSA key generation takes the key size the call graph resolved
- Ask vulnerabilities for a GitHub tag as its release, keep OSV CVEs sent by id
- Re-concluding the archived licence a component already has changes nothing
- Match a custom licence id in any letter case
- Retry a sandbox output upload across an api restart
- Reach never loses every verdict to the scan results
- Ask reach about lockfile-only packages the dependency graph adds
- Ask SCANOSS for PyPI packages by their PEP 503 name
- Record phase_failed when the last reachability attempt is cancelled
- Entitle vulnerability reachability to oss or enrichment organizations
- Show a deprecated GNU id's OSADL lists from its current id
- Refuse a distribution license whose answer carries no OSADL row
- Read the reachability CVE list from the scan's snapshot with merged aliases
- Keep stored AI usage when the usage scan fails, still sweep model files
- Reconcile AI usage partially when the SDK scan fails
- Keep MCP client configs for the AI scanner
- Re-verify the resolved-source cache layout for crypto-finder v1.1.0
- Let git's HTTP status decide a retry, not the RPC failed prefix
- Retry a git fetch that failed transiently
- The scan rollup applies the project's statements as the project rollup does
- Keep the Go standard library out of dependency findings
- Multi-ecosystem projects get their crypto dependencies back

**Tools**

- The merge guard checks only this repository's PRs

**Vulnerabilities**

- Read a chain frame's arguments by the crypto chains' rule
- Preallocate a frame's conditions (prealloc)
- A 0.x fix keeps its minor as the release line
- A statement clears "likely past its fix" on the review card and in earnie_get_finding
- A statement overrides the past-fixed-version inference
- A fixing commit id beside the version does not hide the CVE's fix
- Fail closed when inferring a CVE is past its fix

**Vulnreach**

- Wait for the scan's dependency graph job before reachability

**Web interface**

- Keep primary actions legible and usable on touch screens
- Keep Review decisions on the current open file
- Keep Review evidence and scan states legible in both themes
- Keep inventory filters and key actions steady while data loads
- License evidence names no detector
- A pre-release sorts below its release in the fix version
- Code comments pass contrast in the light theme
- A concluded LicenseRef no longer offered reads as the organization's
- Write the OSADL verdict line as one message per language
- Close the distribution license form when a save succeeds
- Shorten commit-hash fixes in the vulnerabilities table
- Ship the reachability strings to the vulnerability page
- A rule sentence never capitalizes a parameter value
- A set's row previews and opens the template at the set's values
- A picker row is a template at its set's values, so the NSA and CNSA 2.0 rows tick on their own
- A long framework name truncates inside the facet column instead of spilling into the template list
- Translate risk, reachability and verdict of AI rule findings

### Upgrade steps

**Review before upgrading:**

- 14 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.33.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

**Added**

- `EARNIE_SCAN_SCOPED_RETENTION_DAYS`, default `0`. Days a finished merge-request (pull request) scan is kept. The same sweep then deletes older ones with their files, findings and stored objects, except the newest scan of a pull request that is still open and any scan another scan or an approval still points at. Project scans and Self-checks are never touched. 0 keeps them all.
- `MAVEN_MIRROR_PORT`, default empty. Set a free port to turn the Maven Central cache on: it listens on DOCKER_BRIDGE_IP, where the dependency sandbox reaches it. Empty leaves it off. Tenants that share a host each take their own.
- `SANDBOX_VULNREACH_CPUS`, default empty. Cores a vulnerability reachability analysis may use: the host's, at most 2.
- `SANDBOX_VULNREACH_EXEC_TIMEOUT`, default `20m`.
- `SANDBOX_VULNREACH_JOB_DEADLINE`, default `25m`.
- `SANDBOX_VULNREACH_MEMORY`, default `6Gi`. Configuring SCANOSS_API_KEY starts worker-vulnreach, which runs the reachability analysis (ADR 0122) in the same Docker sandbox and subnet, and turns on the api's queue switch. It needs SCANOSS_API_KEY. The analysis budget per scan: the sandbox's memory, how long reach may run, and the deadline for the whole job. reach answered by the SCANOSS API used about 430 MB on a mid-size project; when it analyzes dependencies locally (the API holds no graph for them) the same project peaked at 4.7-7 GB. The limit is a cap, not a reservation.
- `SANDBOX_VULNREACH_NATIVE_INVENTORY`, default `true`. Hand reach the scan's SCANOSS result, so it analyzes the C and C++ copies vendored in the tree. Needs a scanoss-cli with --scan-results in the image.
- `SANDBOX_VULNREACH_SCAN_RESULTS`, default empty. Accepted for older tenant renderers only. Compose ignores this legacy key.
- `SCANOSS_RULESET_PUBKEYS`, default empty. Extra keys a ruleset lease may be signed with, as id:base64-public-key, comma-separated. Only for a SCANOSS API that signs with a key the scanners do not embed, such as a staging API. Empty trusts the embedded keys only.
- `SCANS_AI_RULESET_CACHE_DIR`, default empty. Where the scanoss-cli SDK caches the AI rulesets it leases with the SCANOSS API key, so later scans reuse them. Empty uses the system temp directory.
- `SCANS_VULNREACH_DATA_REVISION`, default empty, commented out in the example (off unless you enable it). Optional non-secret generation for the rules, graphs and advisories served by SCANOSS. Change it and recreate the API after updating those inputs. The next matching submission runs a new scan. This does not schedule scans. Empty leaves external data changes undetected. The CLI pin and scan-results setting always participate when vulnerability reachability is enabled.
- `WORKER_VULNREACH_CPUS`, default `1`.
- `WORKER_VULNREACH_MEM_LIMIT`, default `1g`. The worker that launches the sandbox. It extracts the scan's archive into its /tmp tmpfs, which counts against its memory, and decodes reach's report itself, so it needs more memory than worker-deps.
- `WORKER_VULNREACH_TMP_SIZE`, default `4g`.

### Database migrations

14 new, applied in order by the `migrate` service on start.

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

**`0172_fixes_write_permission`**

```sql
UPDATE roles
SET permissions = array_append(permissions, 'fixes:write')
WHERE name IN ('admin', 'operator')
  AND is_system = TRUE
  AND NOT ('fixes:write' = ANY(permissions));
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

**`0088_vulnerability_reachability_attempt`**

```sql
ALTER TABLE scans.vulnerability_reachability
    ADD COLUMN attempt INTEGER NOT NULL DEFAULT 0;
ALTER TABLE scans.vulnerability_reachability
    ADD CONSTRAINT vulnerability_reachability_attempt_check CHECK (attempt >= 0) NOT VALID;
```

**`0089_drop_files_active_index`**

```sql
DROP INDEX CONCURRENTLY IF EXISTS scans.idx_scans_files_active;
```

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
- Bump scanoss.go to v0.29.0
- Bump crypto-pqc-dataset to v1.6.0
- Bump Go to 1.27.5 and x/net to v0.64.0 for new advisories
- Tidy the go modules after rebasing onto main
- Add the modules the AI usage scanner imports
- Bump scanoss.go to v0.21.1 for the 128-file upload cap

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.21.0 and v0.33.0 is marked as a security fix.
<!-- /earnie:stable-changes -->
