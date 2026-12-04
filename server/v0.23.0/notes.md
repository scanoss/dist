# Earnie v0.23.0

Released 2026-12-04.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.23.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.23.0`

<!-- earnie:stable-changes -->
## Changes since v0.22.0

For an admin moving from v0.22.0 to v0.23.0.

### Weekly releases included

- v0.23.0

### What's new

**Breaking changes**

- Command-line client: Earnie mcp setup is global by default; --repo commits a repository binding

**Command-line client**

- User-level hooks bind each checkout to its Earnie project at session start

**Findings**

- A CVE past every fixed version is unconfirmed on the finding

**MCP and agents**

- Instructions and the project argument name the checkout's bound project

**Purl**

- Tell whether a version is at or past every fixed version

**Scans**

- Leave CVEs past every fixed version out of the rollups

**Vulnerabilities**

- List a CVE past every fixed version as unconfirmed

**Web interface**

- Show a CVE past every fixed version as unconfirmed
- Review explains why SCANOSS listed a candidate

### Fixes

**Command-line client**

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

**Findings**

- Apply statements to past_fixed_version in the REST finding detail

**SBOM export**

- Name a Go module by its module path in CycloneDX too

**Scans**

- Let git's HTTP status decide a retry, not the RPC failed prefix
- Retry a git fetch that failed transiently
- The scan rollup applies the project's statements as the project rollup does
- Keep the Go standard library out of dependency findings

**Vulnerabilities**

- A 0.x fix keeps its minor as the release line
- A statement clears "likely past its fix" on the review card and in earnie_get_finding
- A statement overrides the past-fixed-version inference
- A fixing commit id beside the version does not hide the CVE's fix
- Fail closed when inferring a CVE is past its fix

### Upgrade steps

Nothing in this release needs a manual change.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.23.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

No new migrations.

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Bump scanoss.go to v0.21.1 for the 128-file upload cap

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.22.0 and v0.23.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

