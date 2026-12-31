---
name: revise-quote
description: Makes the next numbered version of a quote whenever a job changes after the quote was sent - items, quantities, prices, tax, or the delivery date - without ever overwriting a sent version, records exactly what changed and an optional private reason, handles delivery date changes as a deliberate step, and can bring back an earlier offer as a new version. Use when the user says a client changed the job, asked for a different price or date, or wants to go back to an earlier quote. Requests in any language count.
---

# Revise a quote

## When to use

Use this skill when something about a quoted job changes after a version was sent: the items, quantities, prices, tax, or the delivery date. Also use it when the user wants to go back to an earlier offer.

## Before you start

1. Answer in the language the user writes in.
2. Ask for the newest ledger. Find the job by its number or the client, and read every version of it, newest first. If the ledger is not attached, ask for it before you change any number.
3. Read the rules in `skills/start-ledger/references/numbering.md` and `references/change-rules.md`.
4. Never send anything. Never change a row whose status is Sent.

## Steps

1. Show the current version (the highest one) in a few lines: number, total, and delivery date.
2. Ask what changed, if the user has not said. Ask for the reason too, and say it is optional and stays private.
3. **If the delivery date changes**, follow the delivery date steps in `references/change-rules.md`. Do not change it without the user's clear yes.
4. Make the next version: the same job number, the next version number, today as the issue date, and a new valid until date.
5. Write the change record as described in `references/change-rules.md`, and show it to the user.
6. Make the new quote document as described in `skills/make-quote/references/quote-layout.md`, and draft the email as described in the new version part of `skills/make-quote/references/email-drafts.md`.
7. Add the new version as a new row in the ledger, with status Draft. When the user says they sent it, set it to Sent and set the version before it to Replaced. Hand back the updated ledger.

## Going back to an earlier offer

1. Make the next version with the content of the earlier version.
2. In the change record, write which version it brings back.
3. Never reuse the old number.

## Output

The new version, its change record, the quote document, the email draft, and the updated ledger.
