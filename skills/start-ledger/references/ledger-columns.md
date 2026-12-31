# Ledger columns

The ledger has one row for each document version: every quote version and every invoice gets its own row. Rows are never deleted. A sent row is never edited, except for the columns marked "may be updated later".

| Column | What goes in it |
|---|---|
| Job number | The quote number without its version, for example 20270105-1. All rows of one job share it. |
| Document | Quote or Invoice. |
| Document number | For a quote, the full number with its version, for example 20270105-1-2. For an invoice, see numbering.md. |
| Based on | For an invoice, the quote number and version it is based on. For a quote version, the version it replaced. Empty for the first version. |
| Status | Draft, Sent, Accepted, Declined, Replaced, or Cancelled. May be updated later. |
| Issue date | The date shown on the document. |
| Client | The client's business name or name, as shown on the document. |
| Items | A short list of the items, quantities, and unit prices. |
| Subtotal | Before tax. |
| Tax name | As set by the user. |
| Tax rate | As set by the user. |
| Tax amount | |
| Total | After tax. |
| Currency | The currency code. |
| Delivery date | The delivery date promised in this version. |
| Valid until | For a quote, the last day the quote is valid. |
| Payment due | For an invoice, the date payment is due. |
| What changed | For a new version or an invoice: what is different from the version before, line by line, with the difference in money and any change of delivery date. |
| Private note | The user's own note of why it changed. Never printed on documents or in emails. |
| Stage | Quote, Order, Delivery, Invoice, or Paid. May be updated later. |
| Delivered on | The date the work or goods were delivered. May be updated later. |
| Paid on | The date the user confirmed the payment. May be updated later. Only fill it in when the user says the payment arrived. |
| Sent by user on | The date the user says they sent the document. May be updated later. |
