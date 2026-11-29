# Blackstar roadmap

## Current integration priority — 2026-11-12

Reuse the existing Blackstar transport implementation inside FBM's character-built unified member portal. The [local integration contract](api/docs/fbm-unified-portal-integration.md) mirrors the canonical FBM plan and records source findings, gaps and acceptance.

This supersedes the October 4 assumption that all Blackstar work waits until vending stage three. Vending/micro-depot expansion remains a separate later track; existing delivery/operator integration is planned now. No deployment date or readiness is asserted by this documentation change.

| Package | Work | Release evidence |
| --- | --- | --- |
| 1. Source/runtime reconciliation | Identify deployed revisions, enabled bridge flags, event configuration and membership data | Built/deployed/enabled/blocked/unknown recorded separately |
| 2. Character-build operator path | Reuse FBM explicit opt-in/provisioning and existing inactive-node/attestation/capability rules | Survey produces honest setup state; a vehicle answer or paid equipment does not activate a carrier |
| 3. Member/operator session | Implement verified linking/sign-in and recovery; keep machine bridge keys server-side | Authenticated member actions reach only their permitted node/work |
| 4. Existing board into the portal | Reuse eligible listings, voluntary claims and status APIs, then complete action UI | Ordinary delivery works end to end through the existing FBM fulfillment bridge |
| 5. Bid/award and relay views | Reuse transport bids/awards and ordered leg progression | Resolve poster-only/service-account delegation gap; validate concurrent actions and leg-versus-shipment status |
| 6. Coalition drives and grouped runs | Reuse Coalition map/coordination, known Coalition/drive refs and existing FBM batch/order-cycle primitives | Active membership, parcel/order mapping, permissions and recovery verified before pooling claims |
| Later. Vending/depot expansion | Assess restock points and independent hardware economics | Separate scope, infrastructure and verified demand; no implied route optimizer |

GlobalDispatchService currently returns null; the roadmap does not introduce forced assignment. Blackstar payment custody remains prohibited. Goods auctions are FBM commerce work and must not be described as implemented because transport bidding exists.

## Historical October 4 observations — revalidate before release

The earlier [FBM Black Mask launch plan](https://github.com/Blackmarket-coa/free-black-market/blob/main/docs/BLACK_MASK_LAUNCH_PLAN.md) placed Blackstar after a three-stage vending rollout. That launch ordering is superseded for current portal/transport integration, while the following historical observations remain useful evidence to recheck:

- On 2026-10-04 the Actions API reportedly had zero runs; workflow files alone did not prove functioning CI.
- Blackstar was reported not deployed at that time. Current deployment state has not been audited by this doc update.
- Vendor-stocked vending units/micro-depots require their own hardware/revenue/infrastructure plan; a 3% commerce commission is not a hardware funding claim.

## Boundaries

FBM owns commerce/billing/equipment and its existing inventory/agreements. Blackout Coalition owns the shared map/community coordination. Blackstar owns operator eligibility and physical transport state. Reuse authoritative records and versioned events rather than duplicating the backends.

No runtime, flag, role, fee, dependency or deployment changes are made by this roadmap update.

## Ecosystem business and organization gaps — November 28, 2026

The [shared ten-gap register](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md) records source-backed foundations, proposed scope and completion criteria. This section maps Blackstar's responsibilities; it does not claim the gaps are implemented or verified in production.

**Primary ownership:** None of G01–G10; supporting logistics scope only.

| Gap | Capability | Blackstar responsibility |
| --- | --- | --- |
| [G05](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g05) | Complete retail point of sale | Support: accept authorized delivery requests after FBM POS sales; reuse existing shipment/job/handoff contracts. |
| [G07](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g07) | Country-specific business administration | Support: transport-specific localization, eligibility and operational constraints; business-country packs cannot independently activate a carrier. |
| [G09](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g09) | Offline forms and field data collection | Support: receive authorized delivery/handoff evidence from fieldwork; no automatic live-location sharing. |
| [G10](BMC_ECOSYSTEM_GAPS_AND_APP_OWNERSHIP.md#g10) | Existing-software migration and external connectors | Support: own transport records and validate connector handoffs; Forge owns migration configuration and diagnostics. |

Blackstar remains the logistics authority and does not take custody of funds. It has no primary ownership of these ten gaps. Preserve eligibility, voluntary claims/bids, and transport privacy boundaries.

Retain one-time enhancement ownership, the established applicable 3% coalition sale-fee direction after processing fees, and the intended self-hosted architecture. Keep existing hosted-storage exceptions and transaction-kind policies explicit; this planning update introduces no new fee or subscription. Close a gap only with an end-to-end workflow and recorded country/device/provider/configuration evidence, not a module name or successful connector request.

## Community problem pilots — November 29, 2026

[Coliseum/FBM problem-pilot integration](api/docs/coliseum-problem-pilot-integration.md) connects eligible logistics, food access, shared equipment, local supply and resilience work to stable topics in the [192-topic FBM registry](https://github.com/Blackmarket-coa/free-black-market/blob/main/docs/FBM_PROBLEM_REGISTRY_AND_LONG_TERM_GOALS.md). Blackout retains debates/evidence; Blackstar retains eligible transport authority. No new modality, route availability or rollout is established.
