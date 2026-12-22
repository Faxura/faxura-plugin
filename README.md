# Faxura

Ready-made workflows for [Faxura](https://faxura.com), the management platform for Italian restaurants and service businesses (tills, orders, e-invoicing, menus, stock, field jobs and bookings).

The plugin adds the Faxura connector and four skills that tell the assistant how to answer the questions merchants ask most, in a few calls instead of many:

| Skill | What you ask |
|---|---|
| `period-takings` | "How did this month go?" — takings, covers, spend per person, payment methods, sales without a receipt |
| `invoice-jobs` | "Invoice the jobs I finished" — who is still to invoice, preview, then a draft invoice |
| `money-owed` | "Who owes me money?" / "What do I owe my suppliers?" |
| `menu-margins` | "Which dishes earn the least?" — margins, dish cost, ingredients without a price |

## How it works

- The connector is the same one listed in the directory: `https://mcp.faxura.com/mcp`. If you already added it, the plugin does not add a second copy of the tools.
- You sign in with your Faxura account and choose, area by area, whether the assistant can only read or also make changes. It sees only what your Faxura role allows.
- Invoices are prepared as drafts: you review and send them from Faxura. No tool sends an invoice to the tax authority or takes a payment.

## What it can do in your name

The four skills read data and prepare invoice drafts. The connector has more tools, and in the areas where you allow changes the assistant can use them to:

- **Send**: write, reply to and forward emails from a mailbox you connected to Faxura (from a certified PEC mailbox they have legal value); email a job report to the customer; mark a job as done, which emails its report automatically; create or change a booking, which can notify the guest; reject an employee's timesheet day, which notifies them; open a report to Faxura support.
- **Delete**: customers, products, categories, modifiers, photos, jobs with their lines and hours, contract hours, timesheet entries, and drafts of invoices, quotes and delivery notes; move emails to the trash.
- **Change**: customers, menu and prices, jobs, contracts, bookings and stock waste; approve or reject leave requests and timesheet days; set the invoice issuer details and the e-invoicing provider, which can register your business with that provider.

It does not charge cards, move money, change your Faxura subscription, or change who has access to your account. A few extra tools for handling support reports are offered only to Faxura's own support team.

These tools are marked as changing data, so the assistant can ask you before it uses them. To rule them out, choose read only for an area, or leave the area out, when you connect.

## What it runs, sends and fetches

The skills are plain instructions: they run no code and fetch nothing. All data comes from the Faxura connector above, over HTTPS, with your own sign-in. The plugin itself sends nothing anywhere else; what the connector's tools can send for you is listed above.

Requires a Faxura account. Setup guide and privacy: https://faxura.com/connectors
