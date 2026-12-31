---
name: make-quote
description: Makes a new quote (estimate) for a job - gives it a numbered first version, sets the delivery date up front, makes the quote document, drafts the email for the user to send themselves, and adds the quote to the user's ledger spreadsheet. Use when the user gets a request for a quote or estimate, or wants to quote a new job, for any business, product, or service. Requests in any language count.
---

# Make a quote

## When to use

Use this skill when the user wants to quote a new job. For a change to a quote that already exists, use `revise-quote` instead.

## Before you start

1. Answer in the language the user writes in. Write the quote and the email in the language the user chooses for this client.
2. Ask the user to attach their newest ledger. If there is none, run `start-ledger` first. If the user cannot attach it right now, make the quote and give them the new ledger rows to add by hand.
3. Use the user's settings (currency, tax, payment terms, usual delivery time, validity). If a setting is missing, ask for it.
4. Never send anything. Claude makes the document and drafts the email; the user checks and sends them.

## Steps

1. Ask for what the quote needs, skipping anything the user already gave: the client, the items or work, quantities, unit prices, and anything special about this job.
2. **Set the delivery date now.** Propose a date from the user's usual delivery time, and say from which event it counts (for example from the order confirmation). Ask the user to confirm it or give another. Do not leave it empty.
3. Give the quote its number as described in `skills/start-ledger/references/numbering.md`: today's date, the next count for today from the ledger, and version 1.
4. Work out the subtotal, tax, and total. Show the sums so the user can check them.
5. Make the quote as described in `references/quote-layout.md`, as a file the user can send (for example PDF or a word-processing document) in the format they choose. If files cannot be made in this chat, give the quote as formatted text to copy.
6. Draft the email as described in `references/email-drafts.md`. Show the subject and body. Remind the user to attach the quote file and send it from their own mail.
7. Add a row to the ledger as described in `skills/start-ledger/references/ledger-columns.md`, with status Draft and stage Quote. Hand back the updated ledger file.
8. When the user says they have sent it, change the status to Sent and fill in the date they sent it. From then on, this version is fixed.

## Output

The quote document, the email draft, and the updated ledger.
