# Earnie v0.25.0

Released 2026-12-06.

Images:

- `ghcr.io/scanoss/earnie/earnie-api:v0.25.0`
- `ghcr.io/scanoss/earnie/earnie-web:v0.25.0`

<!-- earnie:stable-changes -->
## Changes since v0.24.0

For an admin moving from v0.24.0 to v0.25.0.

### Weekly releases included

- v0.25.0

### What's new

**Ai usage**

- Report agent tools and AI API keys from the scanoss-cli SDK

**Findings**

- Report the highest AI risk of a review group
- Add the AI usage types scanoss-cli rules report

**Policies**

- Classification-profile template and the NSA and CNSA 2.0 sets

**Purl**

- Pin the Go release the standard library is declared at

**Scans**

- Run the AI usage SDK offline in tests and seed, and count its detection types
- Take AI usage in source code only from the scanoss-cli SDK
- Find AI usage in source code with the scanoss-cli SDK

**Web interface**

- The classification template's rule reads as a sentence, not CEL
- Show the risk, reachability and MCP verdict of AI usage

### Fixes

**Ai usage**

- Keep a module entry from stretching the code block
- Name the usage column for every kind of row

**Policies**

- Earnie_policy_catalog lists each set member's values
- Name the NSA set "NSA — PQC inventory" so it fits the framework facet
- The classification template's agent rule reads as an instruction
- The classification template flags deprecated by default, so CNSA 2.0 warns on classical crypto
- Keep the from-templates handler's doc comment on the method, not the request cap
- From-templates takes {slug, values} items, so one template can be added at two profiles
- Resolve the AI vendors the scanoss-cli SDK names

**Scans**

- Keep stored AI usage when the usage scan fails, still sweep model files
- Reconcile AI usage partially when the SDK scan fails
- Keep MCP client configs for the AI scanner

**Web interface**

- A rule sentence never capitalizes a parameter value
- A set's row previews and opens the template at the set's values
- A picker row is a template at its set's values, so the NSA and CNSA 2.0 rows tick on their own
- A long framework name truncates inside the facet column instead of spilling into the template list
- Translate risk, reachability and verdict of AI rule findings

### Upgrade steps

Nothing in this release needs a manual change.

Follow [Upgrading and Backing Up](https://docs.scanoss.com/en/latest/earnie/self-hosting/upgrading-and-backups): back up the data directory and `tenant.env`, run the bootstrapper with `EARNIE_VERSION=v0.25.0`, then the new bundle's `install.sh`, which keeps your `tenant.env` and migrates the database on start.

### tenant.env changes

**Added**

- `SCANS_AI_RULESET_CACHE_DIR`, default empty. Where the scanoss-cli SDK caches the AI rulesets it leases with the SCANOSS API key, so later scans reuse them. Empty uses the system temp directory.

### Database migrations

No new migrations.

### Outbound network destinations

No new destinations are named in `tenant.env` or the sandbox allowlist. Earnie keeps no other catalogue of destinations, so a new one that code adds is not listed here.

### Dependency and toolchain updates

Dependency and Go toolchain bumps. Not marked as security fixes, though a bump can carry one.

- Tidy the go modules after rebasing onto main
- Add the modules the AI usage scanner imports

### Security fixes

Changes marked as security fixes. A fix nobody marked is not listed, so an empty list is not a guarantee.

No change between v0.24.0 and v0.25.0 is marked as a security fix.
<!-- /earnie:stable-changes -->

