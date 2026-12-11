# Earnie v0.29.0

Released 2026-12-11.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.29.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.29.0`

<!-- earnie:stable-changes -->
## Changes since v0.28.0

For an admin moving from v0.28.0 to v0.29.0.

### Weekly releases included

- v0.29.0

### What's new

**Audit**

- Record policy.baseline_applied

**Command-line client**

- Earnie policy baseline proposes and applies the guided policy baseline

**Policies**

- Earnie_policy_baseline and earnie_apply_policy_baseline MCP tools
- Policy-baseline preview and apply routes
- Preview and apply a policy baseline in the service
- Propose a policy baseline from how a project ships
- Offer GPL-2.0, GPL-3.0-or-later, AGPL-3.0-or-later and SSPL-1.0 in block-banned-licenses

**Web interface**

- The onboarding policy step is the guided baseline
- Guided policy baseline console page

### Fixes

**Command-line client**

- Earnie policy baseline says when a member was not evaluated
- Policy baseline heading reads 'for distribution on_prem'

**Policies**

- An attached seed policy already governs the baseline member it equals
- Earnie_policy_baseline says when a member was not evaluated
- MCP and CLI baselines name no module the caller cannot see
- The baseline never names a module the caller cannot see
- Baseline preview reads findings once and marks only enabled equivalents

**Scans**

- Retry a sandbox output upload across an api restart
- Reach never loses every verdict to the scan results

### Upgrade steps

Nothing in this release needs a manual change.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.29.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

No keys added, changed or removed.

### Database migrations

No new migrations.

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

No dependency or toolchain bump between v0.28.0 and v0.29.0.

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.28.0 and v0.29.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

