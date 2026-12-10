# Earnie v0.28.0

Released 2026-12-10.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.28.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.28.0`

<!-- earnie:stable-changes -->
## Changes since v0.27.0

For an admin moving from v0.27.0 to v0.28.0.

### Weekly releases included

- v0.28.0

### What's new

**Deployment**

- Add a per-tenant Maven Central cache for the dependency sandbox

**Scans**

- Opt-in retention for merge-request runs
- Resolve Maven Central through a sandbox mirror when configured
- Hand reach the scan's SCANOSS result behind a switch

**Vulnerabilities**

- Say a component version past every fix is, and set only the version in mono
- Page the list by component version with group=component

**Vulnreach**

- Show a pending reachability state while the job is queued or running

**Web interface**

- By component view on the vulnerabilities page

### Fixes

**Deployment**

- Keep the Maven cache under EARNIE_DATA_DIR
- Make the Maven Central cache opt-in on MAVEN_MIRROR_PORT
- Recreate caddy when an upgrade changes the Caddyfile

**Purl**

- Name no common fix for a non-numeric installed version

**Queue**

- Read EnqueueVulnReach's two results in the depgraph-wait test

**Scans**

- Ask reach about lockfile-only packages the dependency graph adds
- Ask SCANOSS for PyPI packages by their PEP 503 name
- Record phase_failed when the last reachability attempt is cancelled

**Vulnreach**

- Wait for the scan's dependency graph job before reachability

### Upgrade steps

**Review before upgrading:**

- 2 database migration(s) run on start and `install.sh` does not reverse them: take the backup first, and roll back by restoring it.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.28.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

**Added**

- `EARNIE_SCAN_SCOPED_RETENTION_DAYS`, default `0`. Days a finished merge-request (pull request) scan is kept. The same sweep then deletes older ones with their files, findings and stored objects, except the newest scan of a pull request that is still open and any scan another scan or an approval still points at. Project scans and Self-checks are never touched. 0 keeps them all.
- `MAVEN_MIRROR_PORT`, default empty. Set a free port to turn the Maven Central cache on: it listens on DOCKER_BRIDGE_IP, where the dependency sandbox reaches it. Empty leaves it off. Tenants that share a host each take their own.
- `SANDBOX_VULNREACH_CPUS`, default empty. Cores a vulnerability reachability analysis may use: the host's, at most 2.
- `SANDBOX_VULNREACH_EXEC_TIMEOUT`, default `20m`.
- `SANDBOX_VULNREACH_JOB_DEADLINE`, default `25m`.
- `SANDBOX_VULNREACH_MEMORY`, default `6Gi`. Listing vuln-reachability in EARNIE_PREVIEW_FEATURES starts worker-vulnreach, which runs the reachability analysis (ADR 0122) in the same Docker sandbox and subnet, and turns on the api's queue switch. It needs SCANOSS_API_KEY. The analysis budget per scan: the sandbox's memory, how long reach may run, and the deadline for the whole job. reach answered by the SCANOSS API used about 430 MB on a mid-size project; when it analyzes dependencies locally (the API holds no graph for them) the same project peaked at 4.7-7 GB. The limit is a cap, not a reservation.
- `SANDBOX_VULNREACH_SCAN_RESULTS`, default `false`. Hand reach the scan's SCANOSS result, so it analyzes the C and C++ copies vendored in the tree. Needs a scanoss-cli with --scan-results in the image.
- `WORKER_VULNREACH_CPUS`, default `1`.
- `WORKER_VULNREACH_MEM_LIMIT`, default `1g`. The worker that launches the sandbox. It extracts the scan's archive into its /tmp tmpfs, which counts against its memory, and decodes reach's report itself, so it needs more memory than worker-deps.
- `WORKER_VULNREACH_TMP_SIZE`, default `4g`.

### Database migrations

2 new, applied in order by the `migrate` service on start.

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

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

No dependency or toolchain bump between v0.27.0 and v0.28.0.

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.27.0 and v0.28.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

