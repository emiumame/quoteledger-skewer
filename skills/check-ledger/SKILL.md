---
name: check-ledger
description: Reads the user's quote and invoice ledger and shows where every job stands across five stages (quote, order, delivery, invoice, payment), and what needs attention - delivery dates coming up within seven days or already passed, delivered work not yet invoiced, invoices past their payment date, and quotes about to expire - and records payments and stage changes the user confirms. Use when the user asks how their jobs are going, what is due, what is unpaid, or tells Claude a client confirmed an order or paid. Requests in any language count.
---

# Check the ledger

## When to use

Use this skill when the user wants to see where their jobs stand, or tells Claude that something happened to a job (an order confirmed, work delivered, a payment received).

## Before you start

1. Answer in the language the user writes in.
2. Ask for the newest ledger. Work only from it and from what the user tells you.
3. Use today's date, and say which date you used.
4. Claude cannot see the user's bank or email. A payment is only recorded when the user says it arrived.

## Steps

1. Group the rows by job number. For each job, use the highest quote version and every invoice.
2. Work out each job's stage as described in `references/stages.md`.
3. List what needs attention first, in this order, as described in `references/stages.md`: payments past due, delivery dates passed, delivery dates within seven days, delivered work not yet invoiced, and quotes that expire within seven days.
4. Then list the other open jobs, one line each: job number, client, stage, and the next date that matters.
5. When the user confirms an event, update the ledger: Order (status Accepted), Delivery (fill in "Delivered on"), Paid (fill in "Paid on" with the date the user gives). Never edit any other column of a sent row.
6. Hand back the updated ledger whenever anything changed.

## Output

A short list of what needs attention, a one-line status for each open job, and the updated ledger when something changed.
