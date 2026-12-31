---
name: start-ledger
description: Sets up a quote and invoice ledger for any business - asks the first questions (business name, currency, tax name and rate, payment terms, usual delivery time, document language) and gives the user an empty ledger spreadsheet (Excel or CSV) with the columns this plugin uses, or checks a ledger the user already keeps. Use when the user wants to start tracking quotes, estimates, and invoices, or attaches a ledger for the first time in a chat. Requests in any language count.
---

# Start a ledger

## When to use

Use this skill when the user wants to start keeping quotes and invoices with this plugin, or attaches a ledger that this chat has not seen yet.

## Before you start

1. Answer in the language the user writes in. Write documents in the language the user chooses for their clients.
2. Work only on what the user gives you in this chat. Do not send anything to any outside service.
3. Never put another user's or another client's data into this user's ledger.
4. Do not keep bank account numbers, card numbers, or passwords in the ledger. Payment details belong only on the invoice, and only when the user gives them for that invoice.

## Steps

1. Ask the first questions in `references/first-questions.md`, one short list at a time. Skip any the user has already answered.
2. If the user has no ledger yet, make an empty one with the columns in `references/ledger-columns.md`, in the format they choose (Excel or CSV). Add a second sheet, or a short note at the top of a CSV, with their settings from the first questions.
3. If the user attaches a ledger, check it against `references/ledger-columns.md`. List missing or renamed columns, and ask before you change anything. Keep every row the user already has.
4. Explain the numbering in `references/numbering.md` in two or three plain sentences.
5. Hand back the ledger file. Tell the user to keep it on their own device and to attach the newest one each time they come back, because the ledger is the record and a chat is not.

## Output

The user's settings, and a ledger file (new or checked) ready for `make-quote`.
