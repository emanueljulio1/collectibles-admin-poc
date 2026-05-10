# collectibles-admin-poc

Ghost repository: no runnable Laravel application is checked in. You get a written spec, YAML acceptance scenarios, and install notes so an agent or developer can generate the app next to these files.

Target idea: internal admin and ops for a collectibles shop. Catalogue (franchise, pre-order, rarity), mixed order lines, stock ledgers, purchase orders through goods receipt, international dispatch fields, support tickets, business rules with audit.

Default shipment rule in spec: `SHIP_WHEN_ALL_LINES_READY`. Movement types include `INBOUND`, `OUTBOUND`, `ADJUSTMENT`, `RESERVE`, `RELEASE`. MVP payment is simulated.

Stack reference lives in `SPEC.md` (Laravel 11, PHP 8.2, MySQL, Livewire 3, etc.).

Repository contents:

- `SPEC.md` behaviour, constraints, data sketch, acceptance list, scaffold exclusions.
- `tests.yaml` declarative cases (`given`, `when`, `expect`; 24 total).
- `INSTALL.md` copy-paste agent prompt plus verification breakdown.

Paste this into Cursor, Claude Code, Codex, or similar:

```text
Implement the Collectibles Ops Admin POC per SPEC.md in this repository (Laravel).

1. Read SPEC.md fully (behaviour, state machines, exclusions, Output Structure).
2. Parse tests.yaml and generate the PHPUnit suite (feature tests mapping given, when, expect).
3. Generate migrations, models, policies/Gates, application services (PlaceOrder, AllocateOrderLine,
   ReceiveInbound/ConfirmGoodsReceipt, ShipOrder, business-rule evaluation, ticketing) plus minimal Livewire screens.
4. Run tests until everything passes; use the generated usage.md for a manual smoke path.
5. Keep code under ./ (or a path your team dictates) without OSS publishing scaffolding.

Every scenario listed in tests.yaml must be exercised by generated tests.

See INSTALL.md for the complete expected `when.operation` catalogue and divergence rules between SPEC.md and YAML.
```

Licence: Apache Licence, Version 2.0. Files: [`LICENSE`](LICENSE), [`NOTICE`](NOTICE). Apache's own boilerplate spells "License".

Related project using the same distribution shape at smaller scope: [`whenwords`](https://github.com/dbreunig/whenwords).
