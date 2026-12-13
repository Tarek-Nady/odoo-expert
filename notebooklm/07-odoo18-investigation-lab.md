# Odoo 18 Investigation Lab — Production Forensics

## Author
Tarek Nady Mansour — Abdulaal IT Solutions / personal odoo18 workspace with enterprise addons tree.

## Method
Every diagnosis is a shell script: browse the broken record, print structured findings, never commit — `rollback()` at the end.

## Cases

### POS session close — missing account
Session CAFE - BUDAIYA failing on close with “Missing required account on accountable line.”  
Root: `account.move.line` rows built without `account_id` violate `check_accountable_required_fields`.  
Script walks payment methods, receivable accounts, and journal config until the False account is named.

### POS order stuck New after eWallet
Order 71671 on Hou project: cashier applied eWallet, UI still on Product screen, backend state still New.  
Script reconstructs payments, state machine, and frontend/backend desync.

### POS categories not loading
Categories such as “Coffee Beans / 125” missing from POS UI — config domains, product links, availability — scripted, not guessed.

### Custom module: sale_stock_sequential_sourcing (18.0)
On SO confirm, allocate stock across a company-ordered warehouse sequence; separate pickings per source; remainder creates linked MO. Multi-company.

### Construction System 18.0.1.0.0 (author: Tarek Nady)
Greenfield construction: materials, equipment, workers, payment requests, profitability, risk, overhead.

### Related purchase forensics
PO193/PO220 receive splits, zero-qty receives, dual receipts; invoices where COGS &gt; revenue.

## Employer takeaway
Odoo 18 production pain is where seniors prove themselves. Tarek leaves reproducible diagnose scripts — not tribal knowledge.
