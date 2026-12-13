# POS Product Intelligence — System Brief

## Author
Tarek Nady — module published on GitHub as recommendation products for Point of Sale / `pos_smart_suggest`.

## Problem
Cashiers and salespeople sell what is on the screen. Without guidance, cross-sell and substitute opportunities die at the counter.

## Solution
A Product Analysis Dashboard embedded in the POS UI with three panels for the currently selected product:

1. **Category peers** — top 5 products in the same category within ±20% price.
2. **Bought together** — top 5 products most frequently sold on the same POS order.
3. **Viewed & carted** — top 5 products viewed and added via the dashboard itself.

### Scoring
Each product gets a weighted score: **30% most viewed + 70% most sold**, so popular and proven movers rank higher than curiosity clicks.

### Backend
Tree and form views for each section so analysts and managers can inspect and manage the affinity data outside the POS UI.

## Technical notes
- Depends on `point_of_sale`.
- Tracks co-occurrence from POS order lines.
- Frontend dashboard integrated into POS flow without breaking offline checkout.

## Employer takeaway
Tarek ships analytical product features inside the most latency-sensitive Odoo surface — the POS — with measurable ranking logic, not vanity charts.
