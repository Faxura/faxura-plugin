---
name: menu-margins
description: Analyse the margins of a Faxura merchant's menu — which dishes earn the most or the least, what one dish costs to make, and which ingredients have no price yet. Use when the merchant asks about food cost, margins, dish profitability or menu prices.
---

# Menu margins

## Steps

1. Call `dish_margins` with `worst_first: true` when the merchant asks what earns least or what to fix, `false` (the default) for the best.
2. For a dish the merchant asks about, call `product_cost`: it splits the cost across the ingredients.
3. When `missingPrices` is above zero some ingredients have no price: call `ingredients_list` to find them and say which ones, so the merchant can add the price in Faxura.

## How to present it

- Show for each dish: price, cost and margin in euros, and the margin in percent (`marginCents` ÷ `netPriceCents`). Amounts arrive in cents, and the price is net of VAT: say so.
- `missingPrices` above zero means the cost is incomplete: say it instead of trusting the margin.
- Point out the two or three dishes that most need attention and why (low margin, very popular but cheap, cost incomplete).
- Do not suggest a new price unless asked; if asked, show the margin the new price would give.
- Changing a price is a change to the menu: do it only if the merchant asks, with `product_quick_edit`.
