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
- You sign in with your Faxura account and choose, area by area, whether the assistant can only read or also prepare changes. It sees only what your Faxura role allows.
- Invoices are prepared as drafts: you review and send them from Faxura. Nothing is sent to the tax authority or charged from the chat.

## What it runs, sends and fetches

The skills are plain instructions: they run no code and fetch nothing. All data comes from the Faxura connector above, over HTTPS, with your own sign-in. The plugin sends nothing anywhere else.

Requires a Faxura account. Setup guide and privacy: https://faxura.com/connectors
