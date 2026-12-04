# Bin Irfan Fragrance POS

Mobile-first POS khata for Bin Irfan Fragrances (Rawalpindi). Live version opens in Chrome and requires login.

## Login
First open creates the owner account inside the app. Password can contain letters, numbers, `@` and `!` — it is not limited to numeric PIN/integers, and password length is not capped at 4-6; longer passwords are accepted. Use the Lock button to lock the khata. While the khata is in use, refresh and page changes do not ask for login again. After 5 minutes without use (including time left in the background), the page stays frozen and the next touch or page change asks for login again before anything opens.

## Features
- Sell: billing with quantity steppers, per-item discount %, bill discount, cash/card/other payment, paid amount and change
- Inventory: 50 Bin Irfan products with SKU, category, variant, sale rate and stock; add/edit products
- Stock input/output with notes, low-stock alerts and movement history
- Sales: today's total, saved bills, void returns stock

## Data note
This GitHub Pages version stores data in the browser on the device being used, behind the login lock. Cost rates are kept in the proper-login Muse POS, not in this public live code.
