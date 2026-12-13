# Que · Alkhayal · LoyaPro · Geel · Markt Prime

## Que → Alkhayal (Odoo 19)
Mobile sales app (Que) creates orders into the Alkhayal Odoo database through `mobile_api_sync`.
Business goal: every app order must finish the pipeline — partner, confirm, delivery, invoice, payment — not stop as a quotation.
Tarek’s work: harden production sync against stuck drafts, stock edge cases, bank-trust invoice posting, and concurrent stock updates under peak load.

## LoyaPro → Geel Optical (Odoo 19)
`pos_customer_loyalty` / LoyaPro on the Geel Optical database.
Cashier redeems order, product, and global discounts in POS; receipt shows savings; bidirectional API (products, customers, order push with retry queue and audit).
Business goal: loyalty that marketing trusts and cashiers can use without slowing the till.

## Markt Prime (Odoo 19 supermarket)
Custom inherit addons — never core hacks:
- Call-center POS refunds from original receipt (barcode / scale weight, dedicated refund cashbox)
- Live offers calculated in the cashier browser
- Soft live sync of price/offer deltas to open tills

## LinkedIn
https://www.linkedin.com/in/tarek-nady-94091b421/
