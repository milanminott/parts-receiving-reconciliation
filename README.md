# Parts Receiving & Invoice Reconciliation

**Milan Minott · Collision repair operations**

[**Try the interactive parts binder**](https://milanminott.github.io/parts-receiving-reconciliation/)

The body technicians, parts staff and office all use the same binder. Each repair order has a parts list. When a delivery comes in, someone goes down the list with a yellow highlighter.

That mark affects what happens next. A part can sit on a shelf for a day because someone missed a line. A technician can start taking a car apart because a line was highlighted, then find out the part never came in.

I used ChatGPT to compare the parts list with the vendor invoice, highlight matching part numbers in yellow and put a star next to price differences. I also check for a different part number or a billed item that I can’t trace to the repair order.

[Open the one-page binder sheet](./binder-sheet.pdf) · [See the marked parts list and vendor invoice](./parts-receiving-example.pdf)

## What the shop needs to know

**What did the vendor bill?** Start with the part number and quantity. Compare list price with list price and the shop’s cost with the vendor’s net. A box of four and an order for six can have different totals at exactly the same price per piece.

**What can the technician find?** The sample binder page adds a **Here** column. Someone checks the label and counts the parts for that job, then writes down the location or expected delivery and initials the line. A blank means nobody has checked. Zero means someone looked and found none.

**What needs attention before closing the repair?** Ask the supplier about a changed number. Check the purchase order for an extra item. Give the estimator the price differences to review before final billing.

## Try the fictional repair

To try the demo offline, download all four files together and open `index.html` in a browser.

1. Choose **Bumper cover**, enter **0** and save the count. The number stays yellow because it appears on the invoice. The item joins the follow-up list because nobody could locate it.
2. Choose **Right headlamp** and enter **1**. The part is on the shelf, yet this invoice has no line for it. Look for another invoice or a transfer before placing another order.
3. Compare the two fender numbers. Both cost $260. Ask the vendor to verify the change before assigning the part to the car.

| Item | What the paperwork shows | Follow-up |
| --- | --- | --- |
| Right insert | List rose from $80 to $85. Net stayed at $68. | Check the approved price before closing the repair. |
| Clips | Six needed, four billed at $2 net each. | Count them and locate the other two. |
| Emblem | A $36 net charge has no repair-order line. | Find who authorized it and which vehicle it belongs to. |

The seven invoice lines total $820 net. None of the flags alone establishes a loss or an amount to collect.

## About this example

The repair order, invoice, prices and part numbers are fictional. The demo runs matching rules in the browser on prepared records. It accepts no customer files, makes no live AI calls and has no connection to shop systems. Export a CSV before reloading to keep your trial counts. The binder PDF is a separate printable form. The shop team decides when work can start.

## How AI was used

I used ChatGPT to compare uploaded parts lists with invoices and flag price and part number differences. ChatGPT also helped create the fictional documents and build the interactive binder. A yellow mark shows an invoice match. Someone at the shop still needs to count the parts and confirm their location.
