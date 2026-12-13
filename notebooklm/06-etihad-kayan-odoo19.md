# Etihad Kayan — Odoo 19 Enterprise Custom Stack

## Project
مؤسسة اتحاد كيان التجارية — Odoo 19 Enterprise on Odoo.sh  
Repository: Solution566/Etihadkayan · branch Test30-11  
Test DB: etihadkayan-test30-11 · Documented December 2026  
Engineer: Tarek Nady Mansour

## Architecture idea
Twelve custom addons in layers. Lower layers stay stable. Higher layers may break if you rename something below. Never invent a 13th addon for a one-line change.

### Foundation
**etihadkayan_operations** — Branches (sales team = branch), auto delivery / invoice / receipt / bill, returns, foreign vs local tax, pricelist-only prices, branch stock quantities.

### On operations
- **etihadkayan_accounting_ux** — Arabic JE / سند صرف / سند قبض, credit limit by amount and days, payment البيان, رقم الطلب, مندوب البيع, statements, PO discount
- **etihadkayan_invoicing_access** — Limited Invoicing app, journals, sales-team scope
- **etihadkayan_landed_costs** — Templates, landed cost from PO before confirm, draft SAR bill per cost vendor

### On accounting UX
- **etihadkayan_journal_entry_ux** — Edit debit/credit on drafts, مجمع print, analytic %
- **etihadkayan_employee_advance** — Advances & custody lifecycle with Arabic print

### Independent
payment_settlement, prepaid_expense, transit_transfer, journal_sale_access, stock_analytic_journals, kg_hide_menu

## Thinking loop (enforced)
1. Restate as behavior  
2. Find where Odoo does it (`rg`)  
3. Read core + `super()`  
4. Smallest hook (one method / one xpath)  
5. Shell test + `rollback()`  
6. Bump version + upgrade + push on Odoo.sh  

Golden rule: hook into Odoo — do not rebuild a parallel system.

## Sales flow highlights
Pricelist-only price → tax by partner (foreign 0% / local 15%) → credit check (amount + حد أيام الائتمان) → confirm with رقم الطلب + مندوب البيع → auto delivery (negative stock allowed) → auto invoice → auto payment status on SO list.
