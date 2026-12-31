---
name: make-invoice
description: Makes an invoice from the current version of a quote - the invoice carries the same quote number and version, shows line by line and in total what differs from the quote with an optional private reason, sets the payment due date, makes the invoice document, drafts the email for the user to send, and updates the user's ledger spreadsheet. Also handles billing a job in parts and correcting a sent invoice with a new one. Use when the user has delivered work or goods and wants to invoice the client. Requests in any language count.
---

# Make an invoice

## When to use

Use this skill when the user wants to invoice a client for a job in their ledger.

## Before you start

1. Answer in the language the user writes in. Write the invoice and email in the language chosen for this client.
2. Ask for the newest ledger, and find the job. Read every version and any earlier invoice for it.
3. Read `skills/start-ledger/references/numbering.md` and `references/invoice-layout.md`.
4. Never send anything, and never record a payment the user has not confirmed.

## Steps

1. Find the current quote version: the highest version with status Sent or Accepted. If the highest version was never sent, ask the user which version the client agreed to.
2. Ask what was actually delivered and when, if the user has not said. Fill in "Delivered on" and set the stage to Delivery.
3. Start the invoice from the current quote version's items. Change only what the user says was different in reality.
4. **Show the difference from the quote**: line by line and in total, the same way as the change record in `skills/revise-quote/references/change-rules.md`. If nothing differs, say so in one line. Ask for a private reason if anything differs, and say it is optional.
5. Give the invoice its number as described in the numbering rules, set the issue date, and set the payment due date from the user's payment terms.
6. Ask the user for the payment details to print, unless they gave them for this invoice. Do not save them in the ledger.
7. Make the invoice as described in `references/invoice-layout.md`, as a file in the format the user chooses, or as formatted text to copy if files cannot be made.
8. Draft the email as described in the invoice part of `skills/make-quote/references/email-drafts.md`.
9. Add the invoice as a new row in the ledger, with status Draft and stage Invoice. When the user says they sent it, set it to Sent. Hand back the updated ledger.

## Billing in parts

When a job is billed in parts, each invoice gets the next count (I1, I2, and so on). Show what has been invoiced so far against the quote, and what is left.

## Correcting a sent invoice

Never change a sent invoice. Make a new invoice with the next count, write in "What changed" which invoice it replaces and why it changed, and mark the old one Replaced when the user has sent the new one.

## Output

The invoice document, the difference from the quote, the email draft, and the updated ledger.
