# Parts Receiving & Invoice Reconciliation

**Milan Minott · Collision repair operations**

[**Try the parts receiving demo**](https://milanminott.github.io/parts-receiving-reconciliation/)

Before the production manager assigns a repair, he needs to know which parts are in the shop. Now he can check his phone. A shared project in the shop’s Claude workspace has replaced the paper binder. Everyone in the parts department has access, along with the production manager.

## Why I changed the process

The team used to highlight each delivery on a printed parts list. A missed mark could leave a part sitting on the shelf while a repair waited. A highlighted line could send a technician looking for a part that never arrived.

I separated two questions. **What did the vendor bill?** The workflow matches the invoice to the parts list and flags differences in part numbers, quantities and prices. **What actually arrived?** Staff check the labels and count the parts. The production manager uses those delivery updates to decide which jobs to assign.

## Checking the negotiated discount

The workflow calculates the percentage off list for each invoiced part so the team can check it against the rate agreed with the vendor. It uses the vendor’s list and net prices for the same quantity.

In the fictional example, the right insert lists for **$85** and the vendor bills **$68**. The $17 difference is a **20% discount**. Change the sample negotiated discount to **25%**. The expected price drops to **$63.75** and the demo flags **$4.25** for review. The shop can ask the vendor about the difference before final reconciliation.

[See the original binder sheet](./binder-sheet.pdf) · [Compare the sample parts list and invoice](./parts-receiving-example.pdf)

## Reading the demo

Yellow means the part number appears on the invoice. A star marks a list price difference. Staff still need to confirm a changed part number with the supplier and trace any extra charge to a purchase order.

The **Shelf** column records a physical count. Blank means nobody has checked. Zero means someone looked and found none.

## Try the fictional repair

Start with the sample rate set to **20%**. For offline use, download all four files together and open `index.html` in a browser.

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

The demo uses fictional records and runs in your browser. The sample rates illustrate how the check works. The original binder sheet is included to show where the process started. Export a CSV before reloading to keep your trial counts and discount comparison.

## How AI was used

I first used ChatGPT to compare uploaded parts lists and vendor invoices. The shop now uses a shared Claude project for parts reconciliation. Staff confirm deliveries and the production manager assigns the work. ChatGPT helped build this public demo and create the fictional documents. The demo has no connection to the shop’s Claude project or customer records.
