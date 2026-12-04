# Bin Irfan Fragrance POS

Mobile-first POS khata for Bin Irfan Fragrances (Rawalpindi). Live version opens in Chrome and requires the shared Supabase owner login.

## Login
Use username `Irfan` with the password set for the Supabase user `irfan@binirfan.com`. The same login works on every phone and browser from the same live URL. While the khata is in use, refresh and page changes do not ask for login again. After 5 minutes without use (including time left in the background), the page stays frozen and the next touch or page change asks for login again before anything opens.

## Features
- Sell: billing with quantity steppers, per-item discount %, bill discount, cash/card/other payment, paid amount and change
- Inventory: Bin Irfan products with SKU, category, variant, sale rate, cost rate, margin and stock; add/edit products
- Stock input/output with notes, low-stock alerts and movement history
- Sales: today's total, saved bills, void returns stock

## Data note
Products, sales, stock movements and bill numbers are stored in Supabase behind login and row-level security, so changes are shared across devices. The public website code contains only the Supabase publishable key, which is safe to share publicly when row-level security is enabled. Real stock and cost rates live in Supabase, not in the public website code. Run `shared-login/seed.sql` once in the Supabase SQL Editor to load the 50-product catalogue with real stock and cost rates.
