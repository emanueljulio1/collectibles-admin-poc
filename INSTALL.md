# Building collectibles-admin-poc

`SPEC.md` and `tests.yaml` are the authority. Pre-built Laravel code is intentionally absent. Point a coding agent at the checkout and implement locally.

### Quick start

```
Implement the Collectibles Ops Admin POC per SPEC.md in this directory (Laravel).

1. Read SPEC.md completely (behaviour, state graphs, exclusions, Output Structure).
2. Parse tests.yaml and generate PHPUnit feature tests translating given/when/expect blocks.
3. Generate migrations, models, policies/Gates, application-layer services (PlaceOrder, AllocateOrderLine,
   ReceiveInbound/ConfirmGoodsReceipt, ShipOrder, business rules, ticketing) plus minimal Livewire UI.
4. Run tests until all green; keep the workflow documented in usage.md produced during implementation.
5. Keep application code inside ./ (or your team-declared folder) without OSS publishing scaffolding.

Implementations MUST exercise each scenario declared inside tests.yaml.

Expected when.operation verbs (non-exhaustive examples):
  PlaceOrderDraft, MarkOrderPaidSimulation, StartOrderProcessing, AllocateOrderLine,
  AttemptTransitionToReadyToShip, ConfirmGoodsReceipt, ShipOrder, CancelOrder,
  PlaceOrderDraftWithRuleOverride, CreatePurchaseOrder, InventoryAdjustment,
  CreateSupportTicketForOrder, AddTicketInternalComment, QueryDashboardMetricsSnapshot,
  ValidateProcurementAndSku

Whenever SPEC.md and tests.yaml diverge, prioritise SPEC.md until both artefacts are consciously aligned.
```

### Steps for implementers

1. Read orders, products, preorder rules, auditing, RBAC, `SHIP_WHEN_ALL_LINES_READY`, MVP acceptance bullets in `SPEC.md`.
2. Load each `given`/`when`/`expect` or `expect_error` block from `tests.yaml`.
3. Map each `when.operation` to service or command calls; assert against `expect`, including nested `sequence` blocks.
4. Target Laravel 11, PHP 8.2, MySQL; omit package-publish metadata (`SPEC.md`, Output Structure).
5. Iterate until PHPUnit passes all mapped cases.

### Files

| file | purpose |
|------|---------|
| SPEC.md | behaviour, constraints, data references |
| tests.yaml | declarative fixtures and assertions |
| INSTALL.md | this document |
| LICENSE | Apache License, Version 2.0 statutory text |
| NOTICE | copyright and attribution |
| usage.md | produced alongside implementation |

### Verification

After implementation run tests. Coverage should include every YAML group below (24 cases):

| YAML group | cases |
|------------|------:|
| product_lifecycle | 3 |
| orders_place_pay_processing | 2 |
| inventory_allocate_reserve | 2 |
| preorder_blocking_mixed_orders | 2 |
| purchase_orders_goods_receipt | 2 |
| shipping_and_stock_deduction | 2 |
| cancel_and_release | 1 |
| business_rules_rare_sku_cap | 3 |
| rbac_authorization | 3 |
| support_tickets | 1 |
| dashboard_signals | 2 |
| inventory_adjustment | 1 |
| Total | 24 |

Checklist (from SPEC acceptance):

- [ ] pre-order SKU and in-stock SKU coexist under lifecycle rules
- [ ] mixed order stays blocked for dispatch until consolidation policy allows it
- [ ] warehouse receipt raises balances and frees blocked preorder-dependent lines
- [ ] shipments only leave valid statuses with coherent OUTBOUND and `stock_on_hand`
- [ ] incidents hold ordered internal notes
- [ ] at least one cap rule enforced with audits where YAML requires

### Compared to packaged libraries

Packaged OSS ships binaries or registry artefacts. Here the contract stays in text plus YAML so you regenerate code in your fork, own tests, own CI.
