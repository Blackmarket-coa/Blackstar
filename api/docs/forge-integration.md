# Blackstar and Forge integration map

**Updated:** November 27, 2026
**Status:** Proposed technical interface and ownership alignment. This is documentation only; no bridge, deployment or permissions changed.

Blackstar retains logistics execution and its existing domain contracts. Forge becomes the technical workspace for supported integration configuration, deployment profiles, host diagnostics, backups/recovery and connector authoring. FBM continues normal order/fulfillment operations and commerce settlement. Blackout remains the shared community/Coalition surface; Blackmask retains privacy/security operations.

| Blackstar / FBM operator surface | Keep native | Forge technical handoff |
| --- | --- | --- |
| Operator setup / connected node | Eligibility, explicit opt-in and normal operator identity/session handling | Configure an authorized connector/deployment after existing delegation and access checks |
| Job board / claim / bid / handoff | Actual domain actions, parcel/leg state and tracking | Diagnose authorized integration delivery/status; do not move dispatch into Forge |
| Node/service settings | Show authorized connection and health state | Domains/TLS, selected owned-service configuration, logs, upgrades and resource limits |
| Recovery / migration | User-authorized decisions and verified operational status | Supported backups, isolated restore tests, clone/migration plans and implementation evidence |
| Templates / tools | Use compatible configured results | Create/share appropriately licensed templates via canonical FBM distribution |

Expose a persistent Forge entry near Settings/Privacy and contextual links only for supported capabilities. The exact resource/tool and source return path must survive sign-in, denied roles, missing installations, unsupported devices and unavailable services. Links never carry raw HMAC keys, tokens, precise parcel/customer data or private content; destination services reauthorize.

This does not establish a working remote deployment agent or new logistics optimization engine. Preserve the current dark-by-default FBM bridge, non-custodial payment references, per-partner scope/replay/sequence contracts and operator delegation gaps. See [FBM integration](fbm-unified-portal-integration.md) and the repository's existing evidence.

Relevant cross-ecosystem patterns are versioned deployment/service recipes, synthetic test environments, reusable connector steps, role-scoped operation history, and tested recovery. A blueprint or queued job is not proof a node is live. Normal transport operations remain usable without opening Forge.

Sources: [Forge software map](https://github.com/Blackmarket-coa/Forge/blob/master/SOFTWARE_MAP.md), [Forge detailed product map](https://github.com/Blackmarket-coa/Forge/blob/master/PRODUCT_MAP.md), [BMC software ownership](https://github.com/Blackmarket-coa/free-black-market/blob/main/docs/BMC_SOFTWARE_MAPS.md). These companion documents are delivered as coordinated documentation changes; their new targets become available on the default branches after merge.

