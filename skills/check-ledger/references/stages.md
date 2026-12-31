# Stages and what needs attention

## The five stages

1. **Quote**: a quote version exists and the client has not confirmed the order.
2. **Order**: the client confirmed the order (the current version is Accepted). Work has not been delivered.
3. **Delivery**: the work or goods were delivered ("Delivered on" is filled in). Not fully invoiced yet.
4. **Invoice**: the full amount has been invoiced and sent. Not paid yet.
5. **Paid**: the user confirmed every invoice of the job is paid.

A job that was declined or cancelled is closed. Show it only when the user asks for closed jobs.

## What needs attention

1. **Payment past due**: an invoice was sent, its payment due date has passed, and "Paid on" is empty. Suggest the user check their account, and offer to draft a polite reminder for them to send.
2. **Delivery date passed**: the job is at the Order stage and its delivery date has passed. Ask whether the work was delivered, or whether the date needs to change (then use `revise-quote`).
3. **Delivery date within seven days**: the job is at the Order stage and its delivery date is within seven days.
4. **Not invoiced yet**: work was delivered but not everything delivered has been invoiced.
5. **Quote expiring**: a sent quote at the Quote stage is valid for seven days or less.

Count the days from today, and say the date each item is about.
