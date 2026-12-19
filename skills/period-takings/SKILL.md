---
name: period-takings
description: Summarise a Faxura merchant's takings for a day, week or month — total, covers, spend per person, payment methods, best sellers and the comparison with the period just before. Use when the merchant asks how a period went, for the month-end close, or how much they took.
---

# Period takings

## Steps

1. Call `whoami` once if you do not know the merchant yet. Take "today" from the location's `today`, never from your own clock. With several locations, ask which one unless the request names it.
2. Turn the request into days (`from_day`, `to_day`, both inclusive):
   - "yesterday" → that one day;
   - "this week" / "last 7 days" → the 7 days ending yesterday;
   - "this month" → the 1st of the month to yesterday; "last month" → the whole previous month.
3. Call `sales_report` for the period, then once more for the period just before it, of the same length, so the merchant sees a real comparison:
   - one day → the same weekday one week before;
   - 7 days → the 7 days before;
   - month to date → the same days of the previous month.
   The report's own `previousValue` is the same period one year before and is empty for a business that is newer than a year: use it only if the merchant asks for the year-on-year figure.
4. If the merchant asks what is behind a number, use `payments_list` (single payments) or `sales_documents_list` (receipts and invoices, and payments that have none or are still pending).

## How to present it

- Amounts arrive in cents: show them in euros, in the merchant's language and number format.
- Lead with four figures: takings, the change against the period before (as a percentage), covers, and the average spend **per person** — `perCoverCents`. `averageTicketCents` is per order (per table): show it only when the business has no covers (bars, takeaway), and call it "average per receipt".
- Then at most three short lines: the best and worst day (`byDay`), the payment-method split (`byMethod`), and anything unusual — days with no sales, sales left without a receipt, deferred payments in `excluded`.
- Do not list every product unless asked: name the top three of `topProducts`.
