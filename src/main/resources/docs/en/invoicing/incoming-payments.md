---
title: Incoming payments
---

An incoming payment records **money received from a [partner](../masterdata/partners.md)** (for example, a customer) to a company **bank account** or **cash register**.

Incoming payments are typically used to:

- register the fact of money receipt;
- match payment with documents (close [debt](debt-and-calendar.md) by [invoices](invoices.md));
- see which documents are fully/partially paid and what [debt](debt-and-calendar.md) remains.

## Where to find it

Open: **“Invoicing” → “Operations” → “Incoming payments”**.

![Incoming payments list](images/incoming-payments-list.webp)

## Creating an incoming payment

1. Open the **“Incoming payments”** list.
2. Click **“Add”**.
3. Fill in the required fields (see below).
4. If needed, perform **payments matching** with documents.
5. Save the document.

### Creating an incoming payment from an invoice

If you register payments by [invoices](invoices.md), an incoming payment can be created directly from the invoice.

Typical flow:

1. Open the required **[invoice](invoices.md)**.
2. Move the document to status **“To pay”** (if it is still Draft).
3. Click **“Register Payment”**.
4. The created incoming payment card opens — verify the fields and save.

What is typically filled automatically:

- **partner** and its account/cash register;
- **company** and its account/cash register;
- payment **type** (depending on invoice type and settings);
- **currency** (if used);
- **amount** — usually equal to the current remaining amount due for the invoice.

What happens with matching:

 - the system immediately performs **payments matching** with this invoice so that debt decreases;
 - if you change the payment amount or you need a different matching, adjust it in **“Payments matching”**.

Important about statuses:

- the **“Register Payment”** action is available only when the invoice is in status **“To pay”**;
- the created incoming payment is created in status **“Done”** (i.e., it records the fact of money receipt).

An incoming payment created manually starts in **Draft**; use **"Mark as Done"** to post it. Incoming payments have no separate "To pay" stage — the flow is **Draft → Done → Canceled**.

## Main fields

The exact set of fields depends on configuration, but a typical incoming payment contains:

- **Type** — determines where the money came from (bank/cash) and which accounts can be selected.
- **Date and time** — when the receipt was recorded.
- **Number** — internal document number.
- **Amount** — receipt amount.
- **Partner** — who the money came from.
- **Partner account/cash register** (if used) — [partner](../masterdata/partners.md) details.
- **Company** — the organization receiving the money.
- **Company account/cash register** — where the money was received (bank account or cash register).
- **Contract** — the [contract](../masterdata/contracts.md) with the partner; the field is shown when the partner has contracts with the payment's company (see “Contract in a payment” below).
- **Currency** — derived from the company account/type.
- **Analytic account** (cash-flow item) — the analytic account allowed for the chosen payment type.
- **Note** — free text comment.
- **Reference** — a short reference string (for example, the payer's document number). If the **Note** or the **Reference** contains a document number, the system **auto-matches** the payment against that debt (see below).

The built-in payment types cover the common cases — customer payment (bank/cash), supplier refund (bank/cash), internal transfer, and opening balance. A type flagged as **Internal payment** requires the partner to be one of your own companies.

A type flagged as **Not a partner settlement** is meant for receipts that are not settlements with partners (for example, bank interest). Payments of such a type are not treated as [debt](debt-and-calendar.md): they are not included in the partner's debt, cannot be matched with documents and are not shown by the **“Not matched”** filter. The flag is set on the payment type card (see [Settings and directories](settings.md)).

### Accounts/cash registers selection notes

The payment type can restrict options:

- for some types only **bank accounts** are available;
- for others only **cash** is available.

If you select an account/cash register that does not match the payment type, the system may not allow saving the document.

### Contract in a payment

If the partner has [contracts](../masterdata/contracts.md) with the payment's company, the **Other information** block shows the **Contract** field. In many cases it is filled in automatically:

- a new payment saved without a contract gets the partner's contract with this company when that contract is the **only one** (no contract is substituted for types flagged as **Internal payment**);
- a payment created from an invoice with **“Register Payment”** gets the contract of the invoice;
- if the payment has no contract, the **“Match”** action substitutes the contract of the document the payment is matched with.

If the selected contract no longer fits after the partner or the company is changed, the field is cleared — select a suitable contract again.

## Payments matching and debt closure

To make an incoming payment decrease [debt](debt-and-calendar.md) for specific documents, you need to **match** it with these documents.

In the payment card there is a **“Payments matching”** section with:

- **Matched** — amounts already linked to documents;
- **Available** — documents that can be paid by this payment (for an incoming payment these are customer [invoices](invoices.md));
- **Match** action — link an amount to the selected document.

Matching is only allowed between documents of the **same partner and company** whose debt is kept **in the same currency**. The debt currency is the currency of the [contract](../masterdata/contracts.md) or of the partner when one is set there, otherwise the default currency (or, if converting debt to it is switched off in [settings](settings.md), the document's own currency).

### How to match a payment

1. Open the incoming payment.
2. Go to **“Payments matching”**.
3. In the **“Available”** list select the document you want to pay.
4. Click **“Match”** (or simply double-click the row).
5. Verify that a line appears in **“Matched”** with the matched amount.

Tip: if the **Note** or the **Reference** field of the payment contains the invoice number, the payment matches that invoice automatically — no manual step needed. An amount you entered for that invoice by hand in the same save is not changed by the automatic matching.

### Partial payment

If the payment amount is less than the document amount:

- the document is paid **partially**;
- the remaining amount stays as **[debt](debt-and-calendar.md)**;
- you can close it with the next payments.

### One payment for multiple documents

If a [partner](../masterdata/partners.md) paid several documents at once, match the payment to several lines — one per document.

### Overpayment

If the payment amount is greater than the matched amount, the remainder stays **not matched** and can be applied to later documents from the same [partner](../masterdata/partners.md). (Prepayments that must be offset against a specific future sale are handled by **advance invoices** rather than by the payment itself — see [Invoices](invoices.md).)

## Matching many payments at once

When many payments have to be matched at once (for example, all payments of a day or a month), it is easier not to open each card but to work in the **“Incoming payments matching”** form. To open it, go to the **“Actions”** tab of the **“Incoming payments”** list and click **“Payments matching”**.

![Incoming payments matching form](images/incoming-payments-matching.webp)

Form structure:

- at the top — **Date interval**: selects the payments by date (an empty interval means all dates);
- the upper table lists the payments in status **“Done”**: date, number, **Partner**, **Contract**, the amount and currency of the payment, **Paid**, **Left** with the debt currency, **Note** and **Reference**. The **“Not matched”** filter is on by default and leaves the payments with an unmatched remainder; **“Edit”** opens the payment card;
- bottom left — **Available**: the documents the selected payment can be matched with, with the **Pay before** date, the amount and the remaining amount (**Left**); the documents due earliest come first;
- bottom right — **Matched**: the documents the selected payment is already matched with; the amount in the **Paid** column can be corrected by hand.

How to match payments:

1. Select a payment in the upper table.
2. In the **“Available”** list select a document and click **“Match”** (or double-click the row) — the document gets its remaining amount, but not more than the unmatched remainder of the payment.
3. Repeat for other documents and payments.
4. Click **“Save”**. Until the form is saved, all changes can be undone with **“Cancel”**.

### A payment without a partner

The partner and the contract of a payment can be set right in its row of the upper table. While the partner is not set (for example, the payer is not identified yet), the **“Available”** list shows the open documents of **all partners** of the payment's company in the same debt currency. The **“Match”** action substitutes the partner and the contract of the selected document into such a payment.

### Match by amount

The **“Match by amount”** button matches all the payments shown in the upper table at once (taking the date interval and the filters into account): for each payment it finds an open document of the same partner whose remaining amount is **exactly equal** to the unmatched remainder of the payment.

- If several documents fit, the one due earliest is chosen (**Pay before**; when no due date is set, the document date is used instead).
- If several payments of one partner have the same amount, one click matches the earliest of them; click the button again — the next payment is matched with the next document of that amount.
- Payments without a partner and payments with no document of the same amount stay unmatched — match them by hand.

## Linking to an outgoing payment

If the payment type has a linked outgoing type, a posted incoming payment shows a **"Create outgoing payment"** action (or creates one automatically when the type has **Automatically create outgoing payment** set). This drives internal transfers between your own accounts — an incoming "transfer in" paired with an outgoing "transfer out". The outgoing payment takes the date of the incoming one; a payment created automatically also follows later changes of that date.

## Finding “not matched” payments

The incoming payments list has a **“Not matched”** filter — it helps quickly find payments that are not linked to documents yet and therefore do not close any specific document's remaining amount. (Such a payment still affects the partner's overall balance.) Payments of types flagged as **Not a partner settlement** are not shown by this filter, and neither are drafts and canceled payments: it lists only payments in status **“Done”**.

The payments found are convenient to match in the mass matching form (see “Matching many payments at once” above).

## Printing

The predefined print form is titled **"Incoming payment"**; printing uses the **Incoming payment templates** configured for the payment type.

Customer payments are printed with the standard **Payment receipt** template: the amount received and the documents the payment is matched to.

See: [Reports and printing](reports-and-printing.md).

## Typical situations and solutions

### The payment is entered, but debt did not decrease

Check:

1. Whether **payments matching** with documents was performed.
2. Whether the correct partner and company are selected.
3. Whether the document is Canceled (if cancellation is used in your configuration).
4. Whether the payment type is flagged as **Not a partner settlement** — such payments do not take part in debt.
5. Whether the debt currency of the payment and of the document is the same — documents in another currency are not shown in the **“Available”** list.

### Cannot select an account/cash register

The usual reason is a mismatch between the payment **type** and the account/cash register kind. Try:

- changing the payment **type**;
- selecting a different company account/cash register.

### I don’t see the “Register Payment” button in an invoice

This is usually caused by one of the following:

- the [invoice](invoices.md) is not moved to status **“To pay”**;
- a suitable incoming payment type is not configured for the invoice type;
- there is no remaining amount due for the invoice (already paid or amount due is zero).