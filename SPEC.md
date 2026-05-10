# Collectibles Ops Admin — Specification v0.1.0 (POC/MVP)


## Overview

This document specifies an **internal administration and operations system** for registering collectible products (franchise, pre-order, rarity, supplier attributes), **orders** with lines mixing in-stock and pre-order fulfilment, **physical stock** (movements and reservations, condition where applicable), **purchasing and supply** (POs through warehouse receipt), **international shipments**, **support incidents**, and **auditable business rules**, with **day-to-day operational visibility** (shipment blocking, arrivals, delays).

**Target stack stated in this spec:** modular **Laravel 11**, **PHP 8.2**, **MySQL**, optional **Redis** for queues, **Livewire 3**, **Alpine.js 3**, **Bootstrap 5.3**, **Vite**.

All flow rules herein are **deterministically implementable** given the same persisted database state and the same effective configuration (policies, active rules). Behaviours not described in this spec **must not** be inferred by the implementer.

---

## Design Principles

1. **Modular monolith with clear boundaries.** HTTP (controllers) stays thin; composite workflows live in an **application/service layer** (e.g. PlaceOrder, ReceiveInbound, AllocateOrder, ShipOrder). Domain invariant validation **must be centralised** — do not scatter critical rules only across Blade/Livewire.

2. **Single source of truth for inventory.** For the MVP this spec assumes **materialised balance** on `products.stock_on_hand` (or equivalent) **maintained transactionally** together with **`inventory_movements` as an auditable ledger**. Every balance change goes through a recorded movement (with type and polymorphic reference where applicable).

3. **Explicit states and documented transitions.** Orders, shipments, and POs follow **enumerable** state machines in this spec; forbidden transitions **must fail** with a clear business error (never silently).

4. **RBAC remains simple and fixed in the MVP.** Fixed roles (Admin, Purchasing, Warehouse, CX/Support, Ops lead) with **Laravel Gates/Policies** per resource. No full “dynamic RBAC” in v0.1.

5. **Auditing for sensitive decisions.** Material order-status changes, stock movements, **rule overrides**, and activation/deactivation of business rules **must be recorded** (spatie/laravel-activitylog or an equivalent `audit_events` mechanism).

6. **Pre-order and shipment consolidation are product rules.** Per-line shipment eligibility and the global policy to ship only when all lines are ready are **mandatory** parts of behaviour (see Sections 6.2 and 6.3).

7. **Payments are simulated in the POC.** The MVP uses an explicit paid flag (“yes/no”) and an **optional external reference**. No mandatory payment-gateway integration; do not infer reconciliation flows that are not specified.

8. **UI copy v0.1.** Operator-visible labels and messages in **English** for v0.1 (single locale), unless enums or code identifiers are agreed otherwise by the engineering team. Do not ship full i18n until a future version defines keys and format.

9. **Deterministic within scope.** Given the same data snapshot plus effective configuration, allocation results, shipment eligibility checks, and validations **must reproduce**. Async jobs **must not break correctness** of the final state beyond ordering already tolerated by this spec.

10. **Contained scope.** Items labelled “out of POC scope” are **not** requirements. Extensions (public storefront, real gateway, per-country taxation, production carrier integrations, heavy BI, advanced multi-warehouse) are **not** implemented in v0.1 unless this specification is amended.

---

## Goals & Scope

### In scope (mandatory POC/MVP)

- Product registration with collectible attributes and operational flags (pre-order, limited edition, rarity).
- Orders combining in-stock and pre-order lines; **blocking** view (“waiting lines”).
- Physical stock with `INBOUND`, `OUTBOUND`, `ADJUSTMENT`, `RESERVE`, `RELEASE`.
- Supply: suppliers, POs with lines, goods receipt issuing inbound stock and optionally unblocking pre-order‑dependent orders.
- International shipment: manual method/table, estimated cost, tracking, consistent stock deduction.
- Support tickets linked to orders, with severity, type, and internal comment history.
- **Registerable, auditable** business rules; at least **one** rule applied on a concrete flow (e.g. per-customer cap on rare SKUs).
- Daily operational dashboard: allocation queues, overdue pre-orders, today’s receipts, open incidents.
- POC observability: structured logs (JSON) + request id; Sentry optional.

### Out of scope (v0.1; optionally later)

- Full public storefront.
- Real payment gateway and automatic reconciliation.
- Per-country tax calculation.
- Production carrier integrations (manual table/registry only in the POC).
- Heavy BI.
- Advanced multi-warehouse (single logical warehouse in the POC unless a future revision states otherwise).

---

## Personas & Permissions (RBAC)

Fixed MVP roles:

| Role            | Allowed at a high level |
|-----------------|-------------------------|
| **Admin**       | Settings, users, auxiliary catalogues (franchises, carriers). |
| **Purchasing**  | Suppliers, POs, receipts. |
| **Warehouse**   | Stock movements, condition inspection when in MVP+, reservations. |
| **CX/Support**  | Tickets/incidents linked to orders. |
| **Ops lead**    | Consolidated dashboards, **explained overrides** (exceptions), operational rule management. |

Implementation: **Laravel Gates + Policies per resource**; any high-risk `ability × policy` matrix **should** be covered by tests.

---

## Target Process — Domain Behaviour

### 6.1 Product lifecycle

Required states (names may be enums/strings as long as they map 1:1):

`DRAFT` → **`PROCUREMENT_VALIDATED`** (Purchasing validates supplier/SKU/cost) → **`ACTIVE`** (sellable if policies allow) → **`DISCONTINUED` / `ARCHIVED`** (history retained).

**MVP product fields:**

- Name, **internal SKU** (unique), supplier SKU (optional)
- Franchise and/or tags
- Primary supplier
- Average cost (optional)
- Selling price
- Flags: `is_preorder`, `is_limited`, `rarity` (enum or controlled string)
- Dates: `release_date`, `expected_inbound_date` where applicable
- Dimensions and weight (shipping)
- Notes (plain text)

### 6.2 Pre-order and shipment consolidation (core rule)

For each **order line**, shipment is eligible only when:

- the line is **allocated/reserved** with **sufficient** stock for the ordered quantity, **or**
- an explicit **partial shipment** policy is active (phase 2; **not** the v0.1 default).

**Configurable global policy (MVP):**

- `SHIP_WHEN_ALL_LINES_READY` — **v0.1 default.** The order transitions to ready-to-ship only when **all** lines satisfy shipment eligibility.
- `ALLOW_PARTIAL_SHIPMENTS` — **phase 2 / not mandatory in the POC**; if introduced before spec v0.2, keep behaviour compatible with added tests and audit requirements.

### 6.3 Order (simplified B2C)

**Suggested states (semantic requirements; exact literals may match code enums):**

`DRAFT` (optional) → `PENDING_PAYMENT` → `PAID` → `PROCESSING` (allocation/reservation) → `READY_TO_SHIP` → `SHIPPED` → `DELIVERED` (manual in MVP; future tracking integration)

Cancellation / refunds: `CANCELLED`; `REFUND_PENDING` / `REFUNDED` **may be simplified** in the MVP to `CANCELLED` plus notes on `payments`/audit — as long as transitions and audit exist.

**POC payments:** Boolean or `paid` enum + optional `external_reference`; no mandated gateway integration.

### 6.4 Supply (purchase orders)

- PO per supplier with lines: product, quantity, unit cost, ETA.
- **Goods receipt** on arrival: quantity check and **condition** (MVP: per receipt line + note; unit/lot granularity is MVP+).
- Valid receipt issues **INBOUND**, updates balances, and **may unblock** orders waiting on pre-order stock tied to this inbound quantity.

### 6.5 Physical inventory

**MVP movement types:** `INBOUND`, `OUTBOUND`, `ADJUSTMENT`, `RESERVE`, `RELEASE`.

**Reservations:** Tied to order/lines; `RELEASE` on cancellation or according to reallocations.

**Condition:** Optional in POC+; where used it **must** appear on receipt or note linked to the movement.

### 6.6 International shipment

When shipping out:

- Carrier/method from a manual table (`shipping_rates` or equivalent)
- Package weight/dimensions (manual in POC)
- `tracking_code`
- `shipping_cost` (money field)
- `SHIPPED` status + audit/history

**Stock deduction:** Consistent with reservations and OUTBOUND movements (single transaction or an implementation-defined sequence, but **no negative balance** unless an explicit documented adjustment permits it).

### 6.7 Incidents / “problem queue”

Ticket linked to an order:

- Type (delay, damage, customs, cancellation, … — controlled extensible enum)
- Severity
- Proposed resolution (voucher, reshipment, credit note)
- Timeline of **internal** comments

### 6.8 Operational rules (“playbook” in the system)

`business_rules` entity (or equivalent) with:

- Human-readable rule text
- Scope: `global` | `country` | `customer` | `sku` (or minimal combination supported by MVP)
- `priority` (integer; clarify whether higher or lower wins in schema comments + tests)
- `active` boolean
- Audit for create/edit/deactivate and **override** justification when Ops lead applies an exception

**Mandatory POC example:** Cap per customer on a rare SKU — validate on **order creation** or **allocation** (pick one flow and cover with tests).

---

## Architecture (pragmatic POC)

### 7.1 Style

- Thin controllers; Livewire components call application services.
- **Domain-ish validation** for invariants (e.g. cannot ship unless `READY_TO_SHIP`; cannot reserve beyond available quantity).
- **Repositories only** where they simplify double testing; **Eloquent suffices** for the POC.

### 7.2 Conceptual modules

- **Catalog** — products, franchises, tags  
- **Purchasing** — suppliers, POs, receipts  
- **Inventory** — movements, balances, reservations  
- **Orders** — orders, lines, simplified payments  
- **Shipping** — consignments/parcels, manual tables  
- **Support** — tickets  
- **Rules/Audit** — rules + audit trail  

### 7.3 Asynchronous workflows

The MVP **may remain synchronous**. If queues are introduced:

- Redis + jobs for e-mail/notifications and heavy tasks
- Scheduler for reminders (“late pre-order”, “ready X days without shipment”)

Asynchronism **must not violate** inventory invariants; optimistic/pessimistic locks or transactions **must** prevent race conditions the tests rely on.

### 7.4 Auditing

Record at minimum:

- Material order-status changes  
- Stock movements  
- Rule overrides (who, when, why)  
- Rule activation/deactivation  

### 7.5 POC observability

- Structured JSON logs + `request_id`  
- Sentry optional for unhandled failures  

---

## Data Model (MySQL) — main entities

Illustrative table names; the implementation **must preserve** relationships and uniqueness described.

- `users`, `roles`, `role_user` **or** Spatie Permission equivalent
- `franchises`, `tags`, `product_tag`
- `suppliers`
- `products` (includes materialised `stock_on_hand` for this MVP spec)
- `purchase_orders`, `purchase_order_lines`
- `goods_receipts`, `goods_receipt_lines`
- `inventory_movements` (type, qty, polymorphic reference, metadata)
- `stock_reservations` (order/line ↔ reservation/movement link)
- `customers`
- `orders`, `order_lines`
- `payments` (simple fields)
- `shipments`, `shipment_packages` (optional), `shipping_rates`
- `support_tickets`, `ticket_comments`
- `business_rules`
- `attachments` (optional) or URL strings only

**Explicit v0.1 decision:** materialised balance + ledger; **do not** use “calculated balance only” without a balance column during MVP unless this spec is revised.

---

## Screens / UX MVP (admin)

- **Dashboard:** Paid orders awaiting allocation; overdue pre-orders; today’s receipts; open incidents  
- **Products:** CRUD + flags  
- **Suppliers + PO + receipt**  
- **Orders:** Create/edit operational status; blocking panel  
- **Stock:** Movements and adjustments  
- **Dispatch:** Create shipment with tracking  
- **Tickets**  
- **Business rules + audit log**  

UI: **Livewire + Alpine.js**; Breeze/Jetstream **not** mandatory to comply with this spec.

---

## Recommended stack (reference)

- PHP 8.2, Laravel 11, MySQL, Redis  
- Livewire 3, Alpine.js 3, Bootstrap 5.3, Vite  
- Search: Meilisearch + Laravel Scout (optional if simple listings suffice for the POC)  
- DevOps: Docker, Nginx, GitHub Actions  
- Quality: PHPUnit  
- Others mentioned by stakeholders (APIs, Git, n8n): **optional** unless added to this spec  

---

## Acceptance Criteria (“the POC proves the shape”)

1. Create both a **pre-order** product and an **in-stock** product.
2. Create a **mixed** order and observe shipment **blocked** until inbound/receipt clears the blocker.
3. On PO receipt stock **increases** and the order can reach **`READY_TO_SHIP`** under `SHIP_WHEN_ALL_LINES_READY`.
4. Ship with **tracking** and correct **stock deduction** (reservation + OUTBOUND consistent).
5. Record an **incident** against the order with a queryable history.
6. Register a **rule** and enforce validation on **at least one** flow (e.g. per SKU/customer cap), with auditable trails.

---

## Explicit risks & decisions (scope control)

- **Simple FIFO allocation** during MVP; no per-unit serialization unless separately specified.
- **Freight:** manual table only; carrier integrations are phase 2.
- **Payments:** simulation only; production integration implies a new specification for states and reconciliation.

---

## Testing (normative for the MVP)

- **PHPUnit** for application services and authorisation policies.
- Minimum integration tests for: receipt → balance; reserve → dispatch; mixed order blocking; capped rule scenarios.
- Test data **must cover**: pre-order line without stock; in-stock line; `SHIP_WHEN_ALL_LINES_READY` policy.

This repository ships **`tests.yaml`** with language-agnostic scenarios; generated PHPUnit suites **must** exercise every enumerated case unless this spec explicitly defers one.

---

## Output Structure

Generate only what is strictly needed to **run and test** the internal POC. **Do not** produce open-source publishing scaffolding.

**Do generate:**

- Laravel application source (migrations, models, policies, services, Livewire, routes, configuration)
- Automated tests per the Testing section
- `usage.md` covering environment boot (Docker), fictitious development credentials, and a documented happy-path (pre-order product + in-stock product + mixed order + receipt + shipment)

**Do not generate:**

- Package publication metadata (`setup.py`/publish `pyproject.toml`, npm `publishConfig`, gemspec, etc.)
- “Marketing” `Cargo.toml` fields beyond minimal name/version/edition even if referencing Rust tooling for multi-agent symmetry
- Full CI/CD pipelines unless the team explicitly asks; GitHub Actions “release” workflows stay out of this POC scope
- Public storefront, real payment gateways, or production carrier integrations

---

## Versioning

**v0.1.0** — first POC/MVP described here. Breaking changes (new mandatory states, mandated partial shipments, swapping stock source-of-truth) **must bump** semver per team governance **and update** this specification.
