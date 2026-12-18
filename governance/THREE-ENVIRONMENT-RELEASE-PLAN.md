# Three-environment ADRIANALIVE release plan

**Recorded:** 2026-12-18  
**Status:** target architecture documented; no deployment performed.

## Decision

Maintain three independent environments and promote only the public-safe application build between them. Do not combine their credentials, ownership, billing, IAM, or production data.

| Lane | Historical target identifier | Role | Current release status |
|---|---|---|---|
| Auth0-associated Firebase | `auth0-238915` | First independent public Hosting candidate | Project ID known historically; live access, Hosting configuration, and deploy authorization not verified |
| Titanium / My First AI Firebase | `titanium-genre-213714` | Separate existing Firebase app and later integration target | Preserve as-is during the owner's investigation; no SDK, IAM, or Hosting changes |
| Azure DevOps | Organization/project `adriana-media-center` / `azurelivestudio` | Coordinated source, governance, build artifacts and release orchestration | Historical project context only; live connection and pipeline permissions not verified |

The Azure DevOps project name `azurelivestudio` is not itself a Firebase project ID. A historical Firebase project reference `azurelivestudio-3e801` has appeared in prior project records; do not assume it is the current or authorized Azure release target without checking the active account and project.

## Domain

`adrianalive.app` is the intended public custom domain. Historical Firebase Hosting records showed it as needing setup. Do not change DNS or attach the domain until the first independent Hosting target is verified, the site is reviewed, and the domain's current ownership and DNS state are confirmed.

## Promotion model

1. Build and validate one public-safe static site artifact from the designated source branch.
2. Keep the build artifact immutable and record its commit SHA and SHA-256 manifest.
3. Deploy to the Auth0-associated Firebase Hosting target only after the actual Firebase project, Hosting site, authenticated principal, and deployment permission are confirmed.
4. Verify the deployed URL and public content.
5. Copy the exact same artifact to the separate Titanium Firebase target only after the owner completes the Titanium ownership investigation and explicitly approves that target.
6. Publish the matching source and build evidence in Azure DevOps `azurelivestudio`; Azure coordination does not imply that Azure replaces Firebase Hosting.
7. Attach `adrianalive.app` only after the first Hosting deployment is verified.

## Public/private separation

Public site content may include approved product descriptions, public project history, public press material, and rights notices that have been reviewed for publication.

Do not publish:
- Firebase app configuration files containing API keys or identifiers unless specifically approved for public distribution;
- signing certificate fingerprints or Android signing details;
- credentials, tokens, secrets, recovery information, or private keys;
- private investigation records, suspected account-compromise details, IAM exports, audit logs, or security evidence;
- unpublished patent applications, invention disclosures, confidential legal advice, or private commercial/financial information;
- private identities, account emails, or internal resource inventories.

## Release gates

Before any deployment, confirm for the chosen target:
- correct project ID and Hosting site;
- correct authenticated account and tenant;
- explicit Hosting deployment permission;
- reviewed public output directory and exclusion rules;
- no private evidence or secrets in the artifact;
- successful build and automated validation;
- SHA-256 manifest of the exact artifact;
- rollback artifact and release record.

No project ownership changes, IAM changes, DNS changes, billing changes, Firebase SDK reconfiguration, app-store submission, or production deployment are authorized by this plan.

## Current tooling limitation

The connected GitHub tools can create and inspect repository branches and pull requests. They do not provide Firebase Hosting deployment or Azure Resource Manager deployment in this workspace. This plan therefore records the agreed architecture without claiming that any cloud environment has been deployed or connected.
