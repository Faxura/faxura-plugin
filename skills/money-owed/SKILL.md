---
name: money-owed
description: Show who owes a Faxura merchant money and what the merchant owes suppliers — amounts due, overdue and by how long, and what falls due next. Use when the merchant asks about unpaid invoices, late customers, cash coming in or bills to pay.
---

# Money owed

## Customers who owe the merchant

1. Call `receivables` (omit `as_of`: "overdue" means against the location's today).
2. The totals are `openAmountCents` (still to collect) and `overdueAmountCents` (already late); `buckets` splits them by how late. Each row of `dueSchedule` is one instalment: count its `outstandingCents`, not its `amountCents`, because an instalment can be partly paid. Page with `after` while `hasMore` is true.
3. Present:
   - the total still to collect and how much of it is late;
   - the customers with the most overdue (group the rows by `invoice.customer`), oldest first, with `daysPastDue`;
   - what falls due in the next 30 days.
   - If `exclusions` counts invoices left out (no payment plan, not issued), say how many.
4. For one invoice's detail (lines, instalments, why it was rejected) use `invoices_search` then `invoice_get`.

## Suppliers the merchant owes

1. Call `payables_search` (omit `as_of` for today). Use `query` for one supplier's name or a document number.
2. Present the total due, what is already late, and the next payments by date.
3. `registered: false` is the inbox — invoices received but not booked yet: mention them if there are any.

## Rules

- Amounts arrive in cents: show euros in the merchant's language and format.
- These tools only read. Reminders and payments are done from Faxura.
