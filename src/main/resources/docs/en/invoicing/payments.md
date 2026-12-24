---
title: Payments
---

Payments in **“Invoicing”** are divided into two types:

- **[incoming](incoming-payments.md)** — money received from a [partner](../masterdata/partners.md);
- **[outgoing](outgoing-payments.md)** — money paid to a [partner](../masterdata/partners.md).

Detailed instructions are provided on separate pages:

- [Incoming payments](incoming-payments.md)
- [Outgoing payments](outgoing-payments.md)

Payments can also be created from a [bank statement](bank-statements.md): the operations of the file of the bank become incoming and outgoing payments, and an operation whose payment is already entered is linked to that payment.

## Payments matching

To make a payment close the [debt](debt-and-calendar.md) of documents, it is matched with these documents. There are three ways to do it:

- in the payment card — in the **“Payments matching”** section;
- automatically — when the **Note** or the **Reference** field of the payment contains the document number;
- for many payments at once — in the mass matching form: the **“Payments matching”** button on the **“Actions”** tab of the payments list. Its **“Match by amount”** button matches the payments with the documents of the same partner that have exactly the same amount.

Payments of types flagged as **Not a partner settlement** (for example, bank fees and interest) take no part in debt and matching.

See the pages on [incoming](incoming-payments.md) and [outgoing](outgoing-payments.md) payments for details.

## Printing

If print forms are connected in your configuration, payments can be printed.

See: [Reports and printing](reports-and-printing.md).