# Bitácora Digital — Architecture ADRs

> Architecture evidence and technical decision-making sample for a professional portfolio.

## Description
This repository **does not include the full product source code**. It contains a curated selection of **Architecture Decision Records (ADRs)** from a real project, published as evidence of technical judgment, documentation practices, and architectural thinking.

For **confidentiality** reasons, only the decision documentation is shared here; implementation details, credentials, data, and sensitive system information are not included.

## What this repository demonstrates
- Design of a **multi-tenant** platform centered around organizations.
- Access control with **contextual roles** and project-level permissions.
- **Offline-first** strategies for field operations with limited connectivity.
- **Asynchronous** workflows for synchronization, PDF generation, and file handling.
- A focus on **idempotency, traceability, immutable versioning**, and operational consistency.

## General project context
These ADRs document decisions made for a **digital field log / field operations** solution, where users capture evidence, reports, photos, and activity records from environments with intermittent internet access.

This required prioritizing:
- robust synchronization,
- fault tolerance,
- organization-level isolation,
- reliable auditing,
- and a usable experience across both mobile and web.

## Included ADRs
| ADR | Decision |
|---|---|
| `0001` | Organization-based multitenancy |
| `0002` | Immutable versioning and marketplace |
| `0003` | Pivot-centric project access |
| `0004` | Offline-first sequencing and immutability |
| `0005` | Asynchronous PDF generation |
| `0006` | Contextual roles and project permissions |
| `0007` | Unified identity and social auth |
| `0008` | Storage visibility public |
| `0009` | Robust asynchronous synchronization protocol |
| `0010` | Late binding in asynchronous batches |

## Suggested reading order
If you want a quick overview of the project’s architectural direction, a good reading sequence is:
1. `adr/0001-organization-based-multitenancy.md`
2. `adr/0004-offline-first-sequencing-and-immutability.md`
3. `adr/0006-contextual-roles-and-project-permissions.md`
4. `adr/0009-robust-asynchronous-synchronization-protocol.md`
5. `adr/0010-late-binding-in-asynchronous-batches.md`

## Confidentiality note
- This repository was prepared **as portfolio evidence**.
- Its purpose is to show **how architectural decisions were documented and justified**.
- Some details may have been **generalized or anonymized** to protect the original project context.

