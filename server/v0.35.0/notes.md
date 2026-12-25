# Earnie v0.35.0

Released 2026-12-25.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.35.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.35.0`

v0.35.0 brings a redesigned console, Bitbucket, and a way to tell whether the code copied into a project has a CVE's flaw or its fix.

## Highlights

### A redesigned console

Every page has a new layout: Dashboard, Review, Vulnerabilities, Licenses, Cryptography, Dependencies, Fixes, Policies, Scans, Self-checks, Reports, Settings, setup and sign-in. Each page starts with where things stand and what needs a decision. The sidebar shows a number beside the pages where something waits for someone. Pages work from a phone to a wide screen.

- **Projects for hundreds of projects.** A project table with bulk actions, and a new page that creates a project from its source, policies and first scan.
- **Setup in six steps.** After you import several repositories, one set of policies covers the whole import.

### Bitbucket

Connect Bitbucket Cloud and Bitbucket Data Center: import repositories, scan pull requests, block merges, and sign in from Bitbucket Pipelines without a stored secret. Fix pull requests work on Bitbucket Cloud.

### Vulnerabilities you can trust more

- **Copied code is compared with the CVE's fix.** When only some lines of a component are in your project, Earnie compares the functions with the ones the fix changed. It confirms the CVE when your copy is from before the fix, and shows your code beside the original and a link to the fix commit. It reads C, C++, Go, Python, Java, JavaScript, TypeScript, Rust, Ruby and C#, and needs vulnerability reachability on.
- **It says who calls that code.** The verdict is Reachable, with the route from an entry point of your project, or Unknown with the reason.
- **Fewer CVEs that don't apply.** The CVEs of a component that only snippets brought in are unconfirmed until the code or a person confirms them. They are not counted and policies do not read them. Dismissing a code match also takes its CVEs away.
- **Dev-only packages are marked**, and you can hide them in Vulnerabilities, Fixes, the CLI and MCP.

### Review the likely matches first

Open-source matches are ranked by how likely they are to be genuine, in the console, the CLI, MCP and the API.

### Scans

- A scan carries the version of your software, and you can compare its packages with the previous scan.
- Recent SCANOSS answers are reused instead of asked again on every scan, so scans use much less of your quota.
- Large projects: dependency and reachability analysis no longer fail because the request is too big.

### What changes after the upgrade

- **Your vulnerability counts can go down or up.** CVEs of similar code become unconfirmed and leave the counts. A CVE that copied code proves enters them, and your policies act on it.
- **Cryptography in C and C++** that may run through a function pointer is Unknown. It read as unreachable before.
- **New scans from the console run every intelligence layer.** Choose layers through the API.
- The first scan of each project after the upgrade can take longer than usual.

<!-- earnie:stable-changes -->
## Changes since v0.34.0

For an admin moving from v0.34.0 to v0.35.0.

### Weekly releases included

- v0.35.0

### What's new

**Authentication**

- Trust Bitbucket Pipelines OIDC tokens and detect Pipelines in the CLI

**Findings**

- Rank code matches by the scores they already have
- Rank OSS code matches by an explained likelihood

**Integrations**

- Connect Bitbucket Cloud and Data Center repositories
- Add the Bitbucket Cloud and Data Center clients
- Add the Bitbucket connection domain

**Projects**

- Create a project from its source, policies and first scan on one page

**Reports**

- Show the scans without an export and start one from the header

**Scans**

- Accept gzip reachability requests from the sandbox
- Reuse recent SCANOSS answers instead of asking on every scan
- Score every snippet match, after the scan when it has to be
- Scans carry a version
- How long findings wait and take to be decided
- Count the findings that appear and go away, per day or week
- Mark go.sum modules no go.mod lists as dev

**Shell**

- Show in the sidebar what waits for someone

**Vulnerabilities**

- Say who calls the vulnerable copied code
- Show why the copied code is known to be copied
- List the CVEs only the copied code proves
- Say when the copied code has no function of the fix
- Confirm a CVE when the copied code has its flaw
- List the CVEs of snippet matches as unconfirmed
- Say how long advisories have waited for a decision

**Web interface**

- The rest of Settings says what it does and what a change affects
- Permissions in words, and clearer Members, API keys and Service accounts
- One readable card per Git host in Integrations
- Clearer Reports, Scan history and New scan, and long titles fit a phone
- Show Bitbucket in projects, scans and imports
- Connect Bitbucket from Settings and onboarding
- Add Bitbucket Pipelines trust rules
- Show the quantum-vulnerable assets left in each version
- Show each scan's version on its source line in Scan history
- Redesign onboarding as six steps in the app frame with one pinned footer
- Redesign the Self-check detail
- Redesign Dependencies and compare a scan's packages with the previous one
- Redesign Scan detail
- Redesign Service accounts with every CI trust rule on the page
- Redesign Scan history
- Redesign Notifications with a channel table, rule rows and side cards
- Redesign Crypto assessment as one table with counted scopes
- Redesign the import page as a verdict, a progress card and a table
- Rank Review's matches by how likely they are to be genuine
- Redesign AI Model Provenance with a verdict line and counts by vendor, type and risk
- Redesign Build a baseline
- Redesign the project dashboard as a fixed page
- Redesign Integrations as provider cards
- Redesign Version with the update state under the title
- Redesign API keys with owner, access and expiry at a glance
- Redesign Custom licenses with counted states and a row menu
- Redesign Regulations as one card with a row per package
- Redesign Branding as one report logo card
- Redesign the organization Policies library
- Redesign Single sign-on as three numbered steps
- Redesign the organization Reports list
- Redesign Projects for hundreds of projects
- Redesign Members with counted role segments and a last sign-in column
- Redesign Fixes with row actions and a selection bar that is always there
- Redesign Vulnerabilities as a decision list
- Redesign the New policy page
- Redesign device sign-in and the consent page
- Redesign the Review workspace with a one-line header, file tabs and an icon rail
- Redesign Self-checks
- Redesign Scan defaults with rail values and a lock
- Redesign the audit log with inline filters and a Target column
- Redesign Licenses as a checklist and a list by license
- Redesign the policy detail page
- Redesign sign-in and set password
- Redesign Cryptography around what needs attention
- Redesign the project Reports page
- Redesign the policy editor
- Redesign the project Policies list
- Redesign the GitHub and GitLab hand-off pages
- Redesign scan configuration as a rail with values and one open section
- Redesign New scan and run every intelligence layer
- Redesign empty, loading, error states and shell banners
- Mark dev-only packages on Fixes and let the list hide them
- Redesign shared panels and dialogs
- New design foundation: tokens, type, shell and shared components

**General**

- Mark and hide dev-only packages in Vulnerabilities, the CLI and MCP

### Fixes

**Deployment**

- Serve the Maven cache's expired copy when Maven Central throttles

**Findings**

- Apply a project's CVE statements to the component list

**Policies**

- Keep no result for a policy turned off during an evaluation

**Scans**

- Stop the remediation stage at once when the SCANOSS quota is spent
- Do not retry a posture write for a Self-check
- Ask the knowledge base version where the project is scanned
- Publish the dependency graph when the toolchain adds a declared package
- Scan the dependencies of large projects by letting crypto-finder 1.9.1 send its batches
- Record a Self-check when the CLI is signed in with SSO
- Mark Go modules only the toolchain names as dev

**Vulnerabilities**

- Compare copied code in projects without C, and analyze projects of six ecosystems
- Stop reporting the CVEs of dismissed code matches

**Web interface**

- The policy editor refuses accidental rules, and self-checks lead with their result
- Ask once for the policy baseline of a whole import, and align the wizard
- Name Bitbucket on fix pull requests and refused webhook URLs
- Keep a space between the rows of menus and pickers, and update Lucide to 1.95.0
- List every project in the project switcher and scroll the list

### Upgrade steps

**Review before upgrading:**

- 16 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.35.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

16 new, applied in order by the `migrate` service on start.

**`0007_report_step_exception`**

```sql
ALTER TABLE cra.report_steps
    ADD COLUMN exception_reason TEXT
        CONSTRAINT report_steps_exception_submission CHECK (exception_reason IS NULL OR (kind = 'submission' AND exception_reason <> ''));
```

**`0174_project_groups`**

```sql
CREATE TABLE public.project_groups (
  id         UUID        PRIMARY KEY,
  org_id     UUID        NOT NULL REFERENCES public.organizations(id) ON DELETE CASCADE,
  name       TEXT        NOT NULL CHECK (char_length(btrim(name)) BETWEEN 1 AND 64),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_by UUID        REFERENCES public.users(id) ON DELETE SET NULL
);

CREATE UNIQUE INDEX uniq_project_groups_org_name
  ON public.project_groups (org_id, lower(name));

ALTER TABLE public.projects
  ADD COLUMN group_id UUID REFERENCES public.project_groups(id) ON DELETE SET NULL;

ALTER TABLE public.project_import_batches
  ADD COLUMN group_id UUID REFERENCES public.project_groups(id) ON DELETE SET NULL;
```

**`0175_projects_group_index`**

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_projects_group
  ON public.projects (group_id) WHERE group_id IS NOT NULL;
```

**`0176_oss_match_likelihood`**

```sql
CREATE FUNCTION public.oss_match_likelihood_v1(evidence jsonb) RETURNS integer
LANGUAGE plpgsql IMMUTABLE PARALLEL SAFE STRICT AS $$
DECLARE
    pct    double precision := CASE WHEN jsonb_typeof(evidence->'match_percent') = 'number'
                                    THEN (evidence->>'match_percent')::double precision ELSE 0 END;
    first  double precision := CASE WHEN jsonb_typeof(evidence->'local_line_start') = 'number'
                                    THEN (evidence->>'local_line_start')::double precision ELSE 0 END;
    last   double precision := CASE WHEN jsonb_typeof(evidence->'local_line_end') = 'number'
                                    THEN (evidence->>'local_line_end')::double precision ELSE 0 END;
    place  double precision := CASE WHEN jsonb_typeof(evidence->'match_index') = 'number'
                                    THEN (evidence->>'match_index')::double precision ELSE 0 END;
    block  double precision;
    score  integer;
BEGIN
    IF pct = 100 OR (first = 0 AND last = 0) THEN
        score := 10000;
    ELSIF jsonb_typeof(evidence->'classification'->'probability') = 'number' THEN
        score := round(10000 * (1 - (evidence->'classification'->>'probability')::double precision))::integer;
    ELSE
        block := last - first + 1;
        IF jsonb_typeof(evidence->'spans') = 'array' THEN
            SELECT greatest(block, max((s->>'local_line_end')::double precision
                                     - (s->>'local_line_start')::double precision + 1))
              INTO block
              FROM jsonb_array_elements(evidence->'spans') AS s
             WHERE jsonb_typeof(s->'local_line_start') = 'number'
               AND jsonb_typeof(s->'local_line_end') = 'number';
        END IF;
        score := round(1000 + 7000 * least(greatest(block, 0), 60) / 60)::integer
               + round(1000 * pct / 100)::integer;
    END IF;
    IF place > 0 THEN
        score := score - least(500 * least(place, 3), score)::integer;
    END IF;
    RETURN score;
END
$$;
```

**`0177_findings_match_likelihood_index`**

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_findings_match_likelihood
    ON public.findings (
        project_id,
        (-public.oss_match_likelihood_v1(evidence)),
        (COALESCE(location_path, '')) COLLATE "C",
        id
    )
    WHERE domain = 'oss' AND absent_at IS NULL AND evidence->>'kind' = 'oss-diff';
```

**`0178_drop_match_likelihood_v1_index`**

```sql
DROP INDEX CONCURRENTLY IF EXISTS public.idx_findings_match_likelihood;
```

**`0179_oss_match_likelihood_v2`**

```sql
CREATE FUNCTION public.oss_match_likelihood_v2(evidence jsonb) RETURNS integer
LANGUAGE plpgsql IMMUTABLE PARALLEL SAFE STRICT AS $$
DECLARE
    pct    double precision := CASE WHEN jsonb_typeof(evidence->'match_percent') = 'number'
                                    THEN (evidence->>'match_percent')::double precision ELSE 0 END;
    first  double precision := CASE WHEN jsonb_typeof(evidence->'local_line_start') = 'number'
                                    THEN (evidence->>'local_line_start')::double precision ELSE 0 END;
    last   double precision := CASE WHEN jsonb_typeof(evidence->'local_line_end') = 'number'
                                    THEN (evidence->>'local_line_end')::double precision ELSE 0 END;
BEGIN
    IF pct = 100 OR (first = 0 AND last = 0) THEN
        RETURN 10000;
    END IF;
    IF jsonb_typeof(evidence->'classification'->'probability') = 'number' THEN
        RETURN round(10000 * (1 - least(greatest(
            (evidence->'classification'->>'probability')::double precision, 0), 1)))::integer;
    END IF;
    RETURN round(100 * least(greatest(pct, 0), 100))::integer - 10001;
END
$$;

DROP FUNCTION IF EXISTS public.oss_match_likelihood_v1(jsonb);
```

**`0180_findings_match_likelihood_v2_index`**

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_findings_match_likelihood_v2
    ON public.findings (
        project_id,
        (-public.oss_match_likelihood_v2(evidence)),
        (COALESCE(location_path, '')) COLLATE "C",
        id
    )
    WHERE domain = 'oss' AND absent_at IS NULL AND evidence->>'kind' = 'oss-diff';
```

**`0181_ci_trust_bitbucket_pipelines`**

```sql
SET LOCAL lock_timeout = '5s';

ALTER TABLE public.ci_trust_rules DROP CONSTRAINT ci_trust_rules_provider_check;
ALTER TABLE public.ci_trust_rules
    ADD CONSTRAINT ci_trust_rules_provider_check
    CHECK (provider IN ('github_actions', 'gitlab', 'bitbucket_pipelines'));
```

**`0182_import_batch_policy_baseline`**

```sql
ALTER TABLE project_import_batches ADD COLUMN policy_baseline jsonb;
ALTER TABLE project_import_items ADD COLUMN policy_baseline_status text
    CHECK (policy_baseline_status IN ('applied', 'failed'));
```

**`0004_node_dev_inferred`**

```sql
ALTER TABLE depgraph.nodes ADD COLUMN dev_inferred BOOLEAN NOT NULL DEFAULT false;
```

**`0092_scan_version`**

```sql
ALTER TABLE scans.scans ADD COLUMN version text;
ALTER TABLE scans.scans
    ADD CONSTRAINT chk_scans_scans_version
    CHECK (version IS NULL OR char_length(version) BETWEEN 1 AND 64) NOT VALID;
```

**`0093_component_answers`**

```sql
CREATE TABLE scans.component_answers (
    component_id UUID        NOT NULL REFERENCES scans.components(id) ON DELETE CASCADE,
    service      TEXT        NOT NULL CHECK (service IN ('vulnerabilities', 'licenses', 'component_status', 'component_versions')),
    answered_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (component_id, service)
);
```

**`0094_copied_code`**

```sql
CREATE TABLE scans.copied_code (
    project_id  UUID        NOT NULL REFERENCES public.projects(id) ON DELETE CASCADE,
    purl        TEXT        NOT NULL,
    version     TEXT        NOT NULL,
    cve_id      TEXT        NOT NULL,
    state       TEXT        NOT NULL CHECK (state IN ('vulnerable', 'fixed', 'partly_fixed', 'undecided')),
    functions   JSONB       NOT NULL,
    fix_commits TEXT[]      NOT NULL,
    scan_id     UUID        NOT NULL REFERENCES scans.scans(id) ON DELETE CASCADE,
    PRIMARY KEY (project_id, purl, version, cve_id)
);
CREATE INDEX copied_code_scan_idx ON scans.copied_code (scan_id);
```

**`0095_copied_code_not_found`**

```sql
ALTER TABLE scans.copied_code DROP CONSTRAINT copied_code_state_check;
ALTER TABLE scans.copied_code ADD CONSTRAINT copied_code_state_check
    CHECK (state IN ('vulnerable', 'fixed', 'partly_fixed', 'undecided', 'not_found'));
```

**`0096_copied_code_unlisted`**

```sql
ALTER TABLE scans.copied_code
    ADD COLUMN component_id    UUID REFERENCES scans.components(id) ON DELETE CASCADE,
    ADD COLUMN aliases         TEXT[] NOT NULL DEFAULT '{}',
    ADD COLUMN severity        TEXT,
    ADD COLUMN summary         TEXT,
    ADD COLUMN epss_score      DOUBLE PRECISION,
    ADD COLUMN epss_percentile DOUBLE PRECISION,
    ADD COLUMN published_at    TIMESTAMPTZ,
    ADD COLUMN first_seen_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    ADD COLUMN origin_purl     TEXT NOT NULL DEFAULT '',
    ADD CONSTRAINT copied_code_unlisted_check CHECK (component_id IS NULL OR state = 'vulnerable');
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Update Go modules, golang images and filelock
- Update the web packages and Playwright

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.34.0 and v0.35.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

