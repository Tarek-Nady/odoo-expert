# SmartSales Field POS — System Brief for Video Overview

## Who built it
Tarek Nady Mansour, Odoo developer. Built while at Apps-Masters (2022), later extended in senior roles.

## Problem
Standard Odoo Point of Sale is a checkout terminal. Field sales teams need something else: visit shops, work offline, prove they were physically present, track van inventory, and hit product targets — without losing orders when the network drops.

## Solution
A customized Odoo POS turned into a salesman visit application.

### Core behaviors
- Every POS session belongs to exactly one salesman with his own inventory context.
- Each salesman has a dashboard for daily, weekly, and monthly targets versus achieved (paid invoices and related KPIs).
- A target definition model lets admins configure products, periods, and goals.
- GPS geofencing: the visit UI only opens when the salesman is within a configured radius of the customer.
- Visit recording: completed orders or cancel reasons; locations for salesman and customer captured together.
- Van stock visible inside the POS UI whether online or offline.
- Permissioned updates: salesman can refresh customer locations when allowed; targets refresh as orders post.

## Technical shape
- Inheritance on `point_of_sale` models and OWL frontend.
- Offline-capable session and order sync patterns.
- HR linkage for salesman identity.
- Sale / product dependencies for targets and reporting.
- Related modules in Tarek’s workspace: `sfa_target_management`, `sfa_target_analysis`, `sfa_visits_report_pos`, `sfa_stock_location`, `sfa_stock_balance`, `employee_pos`.

## Why it matters to employers
This is not a theme tweak. It is a vertical product on top of Odoo POS — security, logistics, CRM visit discipline, and offline retail in one system. Candidates who only customize forms cannot ship this.
