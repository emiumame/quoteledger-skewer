# QuoteLedger Skewer

Picture a skewer at a barbecue: the quote, every revised quote, and the invoice all sit on one stick, in order. This plugin keeps each job that way.

- **A numbered history of every exchange.** Each quote you send gets a number and a version, such as 20270105-1-2 (first made on January 5, 2027, the first quote that day, the second version sent). A version you have sent is never overwritten. The highest version is always the current agreement.
- **A record of every change along the way.** When the job changes, Claude makes a new version and writes down what changed. When you invoice, the invoice carries the same quote number and version, and shows the difference from the quote, line by line and in total, with a private note of the reason if you want one.
- **Delivery dates you change on purpose.** The delivery date is set in the quote, before the work starts. Changing it means a new version, a clear before and after, and a reminder to agree the new date with your client, so dates never drift quietly.

Every job is followed through five stages: quote, order, delivery, invoice, and payment. Claude tells you which jobs have a delivery date coming up or passed, which delivered work is not invoiced yet, and which invoices are past their payment date.

It works for any business that quotes and invoices, whether you deliver goods or digital work, in any language and currency. The files in this plugin are written in English; you can talk to Claude in your own language, and Claude writes your documents in the language you choose.

## Skills

1. **start-ledger**: asks a few first questions (your business, currency, tax, payment terms, usual delivery time) and gives you an empty ledger spreadsheet, or checks the one you already keep.
2. **make-quote**: makes a new quote with its number and delivery date, drafts the email to send it, and adds it to your ledger.
3. **revise-quote**: makes the next version when anything changes, including the delivery date, and records what changed and why.
4. **make-invoice**: makes the invoice from the current quote version, shows the difference from the quote, drafts the email, and updates your ledger.
5. **check-ledger**: shows where every job stands and what needs attention: delivery dates, work not yet invoiced, and payments past due.

## How to use

1. Add the plugin to Claude.
2. In a new chat, ask Claude to start your ledger, and answer the first questions. Claude gives you a ledger spreadsheet. Keep it on your own device.
3. When a client asks for a quote, attach your ledger and tell Claude the job. Claude makes the quote, drafts the email, and hands back the updated ledger.
4. When something changes, attach the ledger and tell Claude what changed. Claude makes the next version.
5. When the work is delivered, attach the ledger and ask for the invoice. When the client pays, tell Claude, and it marks the job as paid.
6. Always keep the newest ledger Claude hands back, and attach it next time. Your ledger is the record; the chat is not.

## What it runs and sends

- The plugin contains no programs or script files, only written instructions. Claude reads your ledger and makes the documents with its own abilities in the chat, using only what Claude already has.
- Claude never sends emails, quotes, or invoices for you. It drafts the email and makes the document; you check them and send them yourself.
- The plugin does not send your ledger, your clients' details, or any other data to any outside server. It does not connect to any accounting service or payment service.
- Claude never records payments it has not been told about. You confirm each payment yourself.
- The plugin contains no client data, prices, or personal details of anyone.

## About tax and the law

Claude uses the tax name and rate you give it, such as VAT, GST, or sales tax, and shows them on your documents. It does not decide which tax applies to you, and it does not promise that a document meets the rules of your country. Check the rules for your business, and ask an accountant or your tax office when you are unsure.

## Requirements

- A Claude plan that can read and create files in the chat.
- A spreadsheet app that opens Excel or CSV files, to keep your ledger.

## License

Licensed under the Apache License, Version 2.0. See LICENSE and NOTICE.

The names "QuoteLedger Skewer" and "asaame art design", and the plugin icon, are not covered by this license and may not be used to name or promote other works without permission.
