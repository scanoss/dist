# Earnie v0.34.0

Released 2026-12-22.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.34.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.34.0`

<!-- earnie:stable-changes -->
## Changes since v0.33.0

For an admin moving from v0.33.0 to v0.34.0.

### Weekly releases included

- v0.34.0

### What's new

**Scans**

- Give reachability verdicts to projects scanned before the worker was available

**Web interface**

- Keep fix actions in sight on Fixes and in the package sheet

### Fixes

**Database**

- Swap resolution intents with the twin findings they belong to
- Carry C++ triage to the cpp. twin when the bare finding is the live one

**Scans**

- Stop reporting go.sum versions a Go project cannot build with
- Ask Remediation Intelligence about unanswered components between refreshes

### Upgrade steps

**Review before upgrading:**

- 2 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.34.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

2 new, applied in order by the `migrate` service on start.

**`0173_crypto_cpp_rule_ids`**

```sql
CREATE TEMP TABLE crypto_cpp_moves ON COMMIT DROP AS
SELECT project_id,
       from_hash,
       encode(sha256(convert_to(project_id::text || ':crypto:' || locator || ':' || to_rule_key, 'UTF8')), 'hex') AS to_hash,
       to_rule_key
FROM (
    SELECT f.project_id,
           f.identity_hash::text AS from_hash,
           f.locator,
           'cpp.' || f.rule_key AS to_rule_key
    FROM public.findings f
    WHERE f.domain_slug = 'crypto'
      AND f.rule_key !~ '^cpp\.'
      AND f.rule_key ~ '^([^.]+)\..*\.cpp\.\1\.'
) candidate;

ALTER TABLE crypto_cpp_moves ADD COLUMN swap BOOLEAN NOT NULL DEFAULT false;

UPDATE crypto_cpp_moves m
SET swap = true
FROM public.findings bare, public.findings twin
WHERE bare.project_id = m.project_id AND bare.identity_hash = m.from_hash AND bare.absent_at IS NULL
  AND twin.project_id = m.project_id AND twin.identity_hash = m.to_hash AND twin.absent_at IS NOT NULL;

DELETE FROM crypto_cpp_moves m
USING public.findings f
WHERE NOT m.swap AND f.project_id = m.project_id AND f.identity_hash = m.to_hash;

UPDATE public.findings f
SET identity_hash = encode(sha256(convert_to('swap:' || m.to_hash, 'UTF8')), 'hex')
FROM crypto_cpp_moves m
WHERE m.swap AND f.project_id = m.project_id AND f.identity_hash = m.to_hash;

UPDATE public.findings f
SET identity_hash = m.to_hash, rule_key = m.to_rule_key
FROM crypto_cpp_moves m
WHERE f.project_id = m.project_id AND f.identity_hash = m.from_hash;

UPDATE public.findings f
SET identity_hash = m.from_hash, rule_key = substr(m.to_rule_key, 5)
FROM crypto_cpp_moves m
WHERE m.swap AND f.project_id = m.project_id
  AND f.identity_hash = encode(sha256(convert_to('swap:' || m.to_hash, 'UTF8')), 'hex');

UPDATE public.crypto_finding_observations o
SET identity_hash = m.to_hash, rule_key = m.to_rule_key
FROM crypto_cpp_moves m
WHERE o.project_id = m.project_id AND o.identity_hash = m.from_hash
  AND NOT EXISTS (
      SELECT 1 FROM public.crypto_finding_observations t
      WHERE t.scan_run_id = o.scan_run_id AND t.project_id = o.project_id AND t.identity_hash = m.to_hash
  );

INSERT INTO public.finding_notes
    (org_id, project_id, identity_hash, finding_id, body, actor_kind, actor_id, actor_display, request_id, created_at)
SELECT n.org_id, n.project_id, m.to_hash, n.finding_id, n.body, n.actor_kind, n.actor_id, n.actor_display, gen_random_uuid(), n.created_at
FROM public.finding_notes n
JOIN crypto_cpp_moves m ON n.project_id = m.project_id AND n.identity_hash = m.from_hash
ORDER BY n.id;

INSERT INTO public.crypto_migration_overrides
    (org_id, project_id, identity_hash, finding_id, kind, level, until, comment, actor_kind, actor_id, actor_display, request_id, created_at)
SELECT o.org_id, o.project_id, m.to_hash, o.finding_id, o.kind, o.level, o.until, o.comment, o.actor_kind, o.actor_id, o.actor_display, o.request_id, o.created_at
FROM public.crypto_migration_overrides o
JOIN crypto_cpp_moves m ON o.project_id = m.project_id AND o.identity_hash = m.from_hash
ORDER BY o.id;

UPDATE public.resolution_intents i
SET identity_hash = encode(sha256(convert_to('swap:' || m.to_hash, 'UTF8')), 'hex')
FROM crypto_cpp_moves m
WHERE m.swap AND i.project_id = m.project_id AND i.identity_hash = m.to_hash;

UPDATE public.resolution_intents i
SET identity_hash = m.to_hash
FROM crypto_cpp_moves m
WHERE i.project_id = m.project_id AND i.identity_hash = m.from_hash
  AND NOT (i.withdrawn_at IS NULL AND i.applied_at IS NULL AND EXISTS (
      SELECT 1 FROM public.resolution_intents t
      WHERE t.project_id = i.project_id AND t.identity_hash = m.to_hash
        AND t.withdrawn_at IS NULL AND t.applied_at IS NULL
  ));

UPDATE public.resolution_intents i
SET identity_hash = m.from_hash
FROM crypto_cpp_moves m
WHERE m.swap AND i.project_id = m.project_id
  AND i.identity_hash = encode(sha256(convert_to('swap:' || m.to_hash, 'UTF8')), 'hex');

DROP TABLE crypto_cpp_moves;
```

**`0091_crypto_cpp_rule_ids`**

```sql
CREATE TEMP TABLE crypto_cpp_scan_moves ON COMMIT DROP AS
SELECT DISTINCT s.project_id,
       s.identity_hash AS from_hash,
       'cpp.' || s.rule_key AS to_rule_key,
       encode(sha256(convert_to(s.project_id::text || ':crypto:' || s.locator || ':cpp.' || s.rule_key, 'UTF8')), 'hex') AS to_hash
FROM scans.scan_findings s
WHERE s.domain_slug = 'crypto'
  AND s.rule_key !~ '^cpp\.'
  AND s.rule_key ~ '^([^.]+)\..*\.cpp\.\1\.'
  AND NOT EXISTS (
      SELECT 1 FROM public.findings f
      WHERE f.project_id = s.project_id AND f.identity_hash = s.identity_hash AND f.absent_at IS NULL
  );

CREATE TEMP TABLE crypto_cpp_pr_moves ON COMMIT DROP AS
SELECT m.* FROM crypto_cpp_scan_moves m
WHERE NOT EXISTS (
    SELECT 1 FROM public.findings f
    WHERE f.project_id = m.project_id AND f.identity_hash IN (m.from_hash, m.to_hash)
);

UPDATE scans.scan_findings s
SET identity_hash = m.to_hash, rule_key = m.to_rule_key
FROM crypto_cpp_scan_moves m
WHERE s.project_id = m.project_id AND s.identity_hash = m.from_hash
  AND NOT EXISTS (
      SELECT 1 FROM scans.scan_findings t
      WHERE t.scan_id = s.scan_id AND t.identity_hash = m.to_hash
  );

INSERT INTO public.finding_notes
    (org_id, project_id, identity_hash, finding_id, body, actor_kind, actor_id, actor_display, request_id, created_at)
SELECT n.org_id, n.project_id, m.to_hash, n.finding_id, n.body, n.actor_kind, n.actor_id, n.actor_display, gen_random_uuid(), n.created_at
FROM public.finding_notes n
JOIN crypto_cpp_pr_moves m ON n.project_id = m.project_id AND n.identity_hash = m.from_hash
ORDER BY n.id;

INSERT INTO public.crypto_migration_overrides
    (org_id, project_id, identity_hash, finding_id, kind, level, until, comment, actor_kind, actor_id, actor_display, request_id, created_at)
SELECT o.org_id, o.project_id, m.to_hash, o.finding_id, o.kind, o.level, o.until, o.comment, o.actor_kind, o.actor_id, o.actor_display, o.request_id, o.created_at
FROM public.crypto_migration_overrides o
JOIN crypto_cpp_pr_moves m ON o.project_id = m.project_id AND o.identity_hash = m.from_hash
ORDER BY o.id;

UPDATE public.resolution_intents i
SET identity_hash = m.to_hash
FROM crypto_cpp_pr_moves m
WHERE i.project_id = m.project_id AND i.identity_hash = m.from_hash
  AND NOT (i.withdrawn_at IS NULL AND i.applied_at IS NULL AND EXISTS (
      SELECT 1 FROM public.resolution_intents t
      WHERE t.project_id = i.project_id AND t.identity_hash = m.to_hash
        AND t.withdrawn_at IS NULL AND t.applied_at IS NULL
  ));

DROP TABLE crypto_cpp_pr_moves;
DROP TABLE crypto_cpp_scan_moves;
```

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Update Earnie to 0.16.3
- Update Earnie to 0.16.2
- Update Earnie to 0.16.1

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.33.0 and v0.34.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

