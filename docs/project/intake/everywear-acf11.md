<!-- Intake snapshot only; not adopted or canonical in receiving repo. Source KingSingOS/everywear-os@40b0ea35ce95a4a9bb6afa48c378d8c8ecff8ec9/docs/canon/09_Accounting/ACF11_ERPNext_and_Financial_Data.md; blob 2677e2d414e89e8eb742e3c422ab0805fabd4059. Preserve original attribution and domain scope. Generalisation, rights review and acceptance pending. -->

# ACF11 — ERPNext and financial data architecture

**EveryWear Integrated Fashion Enterprise Canon | v1.2 | 24 November 2026 | Owner directions established; detailed implementation proposals pending validation**

## Current accepted authority (repository ADRs 0004, 0006–0012)

ERPNext owns SKU/BOM, cost and price records, stock, offline sales, fulfilment, ledger and invoices for its companies. WooCommerce owns carts/web orders and web product copy/images; payment gateway owns receipt evidence. PostgreSQL owns integration state and analytical data; operational applications retain own databases. ERPNext customer ID is current canonical customer ID until approved party registry transition. No third-party WooCommerce connector; own API-based integration. Preserve Studio and decisioning, founder approvals and synthetic-only release controls. Reconcile implementation during P04/P05.

## Target entity-aware contracts

| Component   | Requirement                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ERPNext     | Actual legal companies, scoped accounts/warehouses/permissions, group account map, cost centres/dimensions; validate installed version |
| WooCommerce | Store-to-seller mapping effective at order time; line attribution, legal invoice and settlement correct                                |
| Studio      | Entity, venture and brand on style, cost, BOM, plan and approvals; cost ownership and production company separate                      |
| Payments    | Merchant/beneficiary, gateway receipt and order/invoice mapping, idempotent posting                                                    |
| CRM/HRMS    | Canonical party and company relationships, employer distinct from assignment; stage activation remains existing decision               |
| Integration | Qualified source IDs, entity and store mapping, versioned event schema, quarantine unresolved records, API-only writes                 |
| PostgreSQL  | Read-only financial facts, group mapping, approved adjustments/snapshots, lineage and security; no second operating ledger             |
| Decisioning | Entity/brand/venture/group dimensions, one metric definition, source-bound reports; recommendation not auto-posting                    |

Event keys: source_instance_id + source_object_type + external_id; include source event ID/revision, owning_entity, seller/beneficiary as appropriate, venture/brand attribution, occurred/received time, schema version, currency, amount, correlation and evidence. Idempotency scoped to source instance and transaction semantics; retries/replay must not duplicate financial effects. Never use unqualified order number, SKU or email as global identifier. Source-to-entity mappings effective-dated and approved; preserve original references. Fail closed on missing/ambiguous legal entity for financial writes. Cross-company inventory transfer is distinct from same-company warehouse move. API access and company scopes enforce boundaries at server.

## Installed-version qualification (proposed)

Use isolated synthetic A/B companies and two ventures. Prove native company/dimension behavior on sales, POS, purchase, manufacture, stock move, payment, refund and intercompany documents; verify ledger, valuation, report filters and access denial. Confirm actual Frappe/ERPNext version and configuration, test with no live secrets or customer records. Validate group report separately from ACF7 consolidation. Compare source TB and adjustments; native summed report alone fails complete consolidation acceptance. Do not deploy/modify existing company until approved implementation plan.
