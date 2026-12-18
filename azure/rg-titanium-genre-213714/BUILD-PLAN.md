# Azure build plan — rg-titanium-genre-213714

**Status:** historical evidence recorded; live Azure state not yet connected or verified.
**Recorded:** 2026-12-18

## Historical identifiers

- Resource group: `rg-titanium-genre-213714`
- Historical region: `westeurope`
- Historical subscription ID: `0b8fc41c-e3a4-4e41-8349-e7b68f9571ad`
- Historical inventory: 10 resource-group records, reported as an exact match between the preserved export and normalized inventory on 2026-12-03.

These are historical identifiers, not confirmation that the subscription or resource group is currently accessible, active, or unchanged.

## Required live build inputs

Before a resource-specific build can be generated, obtain a current ARM export for this exact resource group, including:
- resource IDs, types, names, locations, SKU/tier and provisioning state;
- dependencies and deployment history;
- managed identities and role assignments (metadata only);
- networking, private endpoints and DNS references;
- storage/database backup and retention metadata;
- Key Vault and certificate metadata only (never secret values);
- policy, locks, tags, diagnostic settings and activity-log metadata.

Compare the live export with the preserved 10-record historical inventory and retain additions, removals, and changed properties as separate findings.

## Build policy

- Preserve existing resources; do not delete, move, rename, overwrite, or replace them.
- Do not alter IAM, tenant/subscription membership, billing, DNS, secrets, or production settings as part of discovery.
- Build only from verified resource definitions and approved dependencies.
- Prefer additive deployment plans and explicit resource-by-resource approval.
- Do not claim a successful Azure build until the actual deployment and health checks report success.

## Current blocker

No live Azure Resource Manager connection or current resource-group export is available in this workspace. The connected GitHub access can inspect and update this repository, but it cannot enumerate or deploy Azure resources. Therefore this commit records the historical baseline and safe build gate; it does not fabricate a current inventory or deploy Azure infrastructure.
