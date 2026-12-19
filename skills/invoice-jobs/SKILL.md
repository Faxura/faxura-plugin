---
name: invoice-jobs
description: Prepare draft invoices in Faxura for completed jobs (interventions) and contract hours — find who still has to be invoiced, show a preview, then create the draft. Use when the merchant asks to invoice finished jobs, a customer's work, or the month's interventions.
---

# Invoice completed jobs

Invoices made here are **drafts**: the merchant reviews and sends them from Faxura. Say so when you create one.

## Steps

1. Call `customers_to_invoice` with `through` = the location's `today` (from `whoami`) or the day the merchant names. It lists each customer with what has matured: completed jobs, contract charges, delivery notes, payments.
2. Show the list briefly (customer, what is to invoice, amount) and ask which customers to invoice, unless the merchant already said.
   - `blockedRule` → explain why it cannot be invoiced yet and skip it.
   - `missingFiscalData` → the customer's tax data is incomplete: say what is missing; it can be fixed with `customer_update` if the merchant gives the data.
   - `awaitingPurchaseOrder` → ask for the purchase order number or the CIG before going on.
3. For each chosen customer, find the job ids with `works_search` (`billing: "to_invoice"`, that customer) and the contract ids with `contracts_search` — the list gives only how many there are — then call `work_invoice_preview` with the same `customer_id`, `work_ids`, `contract_ids` or `hour_block_ids`.
4. Show the preview: lines, VAT and total. If it shows more than one recipient group, ask which address the invoice goes to (`recipient_address_id`).
5. Only after the merchant confirms, call `invoice_draft_from_works` with exactly the same selection, plus `purchase_order` when needed.
6. Report the draft's number and total, and remind the merchant to review and send it from Faxura. Deleting the draft (`invoice_draft_delete`) puts the jobs back in the list to invoice.

## Rules

- Never create a draft the merchant has not confirmed from a preview.
- One customer at a time: one preview, one confirmation, one draft.
