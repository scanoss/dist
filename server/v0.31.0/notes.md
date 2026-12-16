# Earnie v0.31.0

Released 2026-12-16.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.31.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.31.0`

<!-- earnie:stable-changes -->
## Changes since v0.30.0

For an admin moving from v0.30.0 to v0.31.0.

### Weekly releases included

- v0.31.0

### What's new

**Findings**

- Group prompt_flow findings by their first CWE

**Policies**

- Gate AI findings on risk, reachability, OWASP category and MCP verdict

**Scans**

- Key prompt_flow findings by their source too
- Keep the route, source and sink of prompt_flow findings

**Triage**

- Serve the route of prompt_flow findings

**Vulnerabilities**

- Dependency relation, filter and provenance of a vulnerable package
- Reach code in a file frame, dependency messages and realistic seed chains
- Explain a parked reach card as not confirmed yet
- Explain the graph_stale reachability reason

**Web interface**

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

### Fixes

**Scans**

- Preserve the declared license expression during enrichment
- Retain eligible vendored Go sources for folder reachability
- An RSA key generation takes the key size the call graph resolved
- Ask vulnerabilities for a GitHub tag as its release, keep OSV CVEs sent by id

**Web interface**

- A pre-release sorts below its release in the fix version
- Code comments pass contrast in the light theme

### Upgrade steps

Nothing in this release needs a manual change.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.31.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

**Added**

- `SCANS_VULNREACH_DATA_REVISION`, default empty, commented out in the example (off unless you enable it). Optional non-secret generation for the rules, graphs and advisories served by SCANOSS. Change it and recreate the API after updating those inputs. The next matching submission runs a new scan. This does not schedule scans. Empty leaves external data changes undetected. The CLI pin and scan-results setting always participate when vulnerability reachability is enabled.

### Database migrations

No new migrations.

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Bump scanoss.go to v0.29.0
- Bump Go to 1.27.5 and x/net to v0.64.0 for new advisories

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.30.0 and v0.31.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

