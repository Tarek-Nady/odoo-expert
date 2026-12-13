# Fiscal & Commerce Integrations — ETA Egypt + Salla

## Author
Tarek Nady Mansour — Protech (senior) and Abdulaal IT Solutions (senior, Bahrain remote).

## Egypt Tax Authority (ETA) e-receipt stack
Egyptian retail cannot treat receipts as optional branding. They must talk to the tax authority.

### What Tarek built
- `e_receipt_integration` and `eta_receipt_integration` modules bridging POS/accounting into ETA-aligned payloads.
- POS gift receipt customizations across Odoo 15 and 16.
- Postman collections for Egyptian eInvoicing SDK validation.
- Employee stamping on POS order lines for accountability.

### Why it is hard
Fiscal integrations fail on edge cases: partial refunds, offline catch-up, tax mapping, and payload schema drift. Production experience here is rare and valuable.

## Salla ↔ Odoo commerce bridge
At Abdulaal, Tarek worked Salla connector territory on modern Odoo (18/19), including WhatsApp marketing hooks.

### Production craft beyond the happy path
- Diff checks between Salla and Odoo stock.
- Bundle order repair scripts.
- Cross-warehouse stock consistency tooling.
- Surgical database repair when marketplace truth diverges from ERP truth.

## Employer takeaway
Integrations are where Odoo projects die. Tarek has owned both government fiscal pipes and marketplace commerce sync — including the unglamorous repair work that keeps finance and warehouse calm.
