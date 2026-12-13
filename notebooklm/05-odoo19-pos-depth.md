# Odoo 19 POS Enterprise Fluency — Study Proof

## Context
Tarek maintains a deep personal study corpus for Odoo 19 Enterprise Point of Sale, generated from AST extraction over his `odoo19` workspace — community + enterprise addons.

## Scale of the reference
- POS-related modules scanned (including localization packs): **102**
- Model classes parsed: **142**
- Core `pos.config` fields (merged): **165**
- Core `pos.order` fields (merged): **190**
- Core `pos.session` fields (merged): **42**
- Relation edges extracted for `pos.*`: **368**

## Topics covered in his expert reference
1. What POS is in Odoo 19 (hybrid SPA + backend)
2. Technology stack that works together
3. Module ecosystem community + enterprise
4. Domain world map — models and relations
5. Core models deep dive with complete fields
6. End-to-end business flows
7. Accounting, stock, tax, and invoice linkage
8. Restaurant, self-order, loyalty, IoT, payments
9. Frontend data layer — OWL, IndexedDB, Bus, Sync
10. Glossary, server methods, `pos.load.mixin` contract
11. Full merged field inventories and module catalog

## Companion documents
- Odoo19 POS Business Analysis (operations, roles, KPIs, business→tech bridge)
- Odoo17 Addon Unit Testing Guide
- Junior architecture guide for custom addon thinking loops (restate behavior → find core → smallest hook → shell test → version bump)

## Employer takeaway
Most candidates “know POS.” Tarek has mapped the enterprise surface area like an implementer and a teacher. That is how you avoid offline sync disasters and accounting mismatches before they hit production.
