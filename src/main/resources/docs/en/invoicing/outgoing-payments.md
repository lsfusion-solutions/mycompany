---
title: Outgoing payments
---

An outgoing payment records **money withdrawal** from a company bank account or cash register.

Typical scenarios:

- supplier payment;
- refund to a customer;
- other payouts to [partners](../masterdata/partners.md).

## Where to find it

Open: **“Invoicing” → “Operations” → “Outgoing payments”**.

![Outgoing payments list](images/outgoing-payments-list.webp)

## Creating an outgoing payment

1. Open the **“Outgoing payments”** list.
2. Click **“Add”**.
3. Fill in the fields.
4. If needed, perform **payments matching** with documents.
5. Save the document.

### Creating an outgoing payment from a bill

If you register supplier payments by documents, an outgoing payment can be created directly from the [bill](bills.md).

Typical flow:

1. Open the required **[bill](bills.md)**.
2. Move the document to status **“To pay”** (if it is still Draft).
3. Click **“Register Payment”**.
4. The created outgoing payment card opens — verify the fields, adjust the amount if needed, and save.

What is typically filled automatically:

- **partner** and its account/cash register;
- **company** and its account/cash register;
- payment **type** (depending on bill type and settings);
- **currency** (if used);
- **amount** — usually equal to the current remaining amount due for the bill.

What happens with matching:

 - the system immediately performs **payments matching** with this bill so that [debt](debt-and-calendar.md) decreases;
 - if a different matching is needed (partial payment, multiple payments), adjust it in **“Payments matching”**.

Important about statuses:

- the **“Register Payment”** action is available only when the bill is in status **“To pay”**;
- the created outgoing payment is created in status **“To pay”** (i.e., prepared for withdrawal confirmation). Confirm the actual withdrawal with **"Mark as Done"**.

An outgoing payment created manually starts in **Draft**. The full flow is **Draft → To pay → Done → Canceled**: **"Mark as Todo"** moves Draft to **To pay**, **"Mark as Done"** confirms the withdrawal.

## Main fields

Typically, an outgoing payment includes:

- **Type** — determines where the money is withdrawn from (bank/cash) and which accounts can be selected.
- **Date and time**.
- **Number**.
- **Amount**.
- **Partner** — who the money is paid to.
- **Partner account/cash register** (if used).
- **Company**.
- **Company account/cash register** — where the money is withdrawn from.
- **Contract** — the [contract](../masterdata/contracts.md) with the partner; the field is shown when the partner has contracts with the payment's company (see “Contract in a payment” below).
- **Currency** — derived from the company account/type.
- **Analytic account** (cash-flow item) — allowed for the chosen payment type.
- **Note**.
- **Reference** — a short reference string; if the **Note** or the **Reference** contains a bill number, the payment **auto-matches** that bill. An amount you entered for that bill by hand in the same save is not changed by the automatic matching.

A type flagged as **Not a partner settlement** is meant for withdrawals that are not settlements with partners (for example, bank fees or taxes). Payments of such a type are not treated as [debt](debt-and-calendar.md): they are not included in the partner's debt, cannot be matched with documents and are not shown by the **“Not matched”** filter. The flag is set on the payment type card (see [Settings and directories](settings.md)).

### Contract in a payment

If the partner has [contracts](../masterdata/contracts.md) with the payment's company, the **Other information** block shows the **Contract** field. In many cases it is filled in automatically:

- a new payment saved without a contract gets the partner's contract with this company when that contract is the **only one** (no contract is substituted for types flagged as **Internal payment**);
- a payment created from a bill with **“Register Payment”** gets the contract of the bill;
- if the payment has no contract, the **“Match”** action substitutes the contract of the document the payment is matched with.

If the selected contract no longer fits after the partner or the company is changed, the field is cleared — select a suitable contract again.

## Payments matching and debt closure

If you maintain settlements by documents, match the outgoing payment with documents so it closes [debt](debt-and-calendar.md) for the selected documents.

In the outgoing payment card there is a **“Payments matching”** section:

- **Matched** — already linked amounts;
- **Available** — documents that can be paid (for an outgoing payment these are supplier [bills](bills.md));
- **Match** action (or double-click a row).

Matching is only allowed between documents of the **same partner and company** whose debt is kept **in the same currency**. The debt currency is the currency of the [contract](../masterdata/contracts.md) or of the partner when one is set there, otherwise the default currency (or, if converting debt to it is switched off in [settings](settings.md), the document's own currency).

### Partial payment

If the payment amount is less than the document amount, the document [debt](debt-and-calendar.md) remains partially open — it can be closed by the next payments.

### One payout for multiple documents

An outgoing payment can be matched with several documents (for example, paying several [bills](bills.md) in one amount).

### Overpayment

If you paid more than matched with documents, the remainder stays **not matched** until it is applied to another document of the same [partner](../masterdata/partners.md).

## Matching many payments at once

When many payments have to be matched at once (for example, all payments of a day or a month), it is easier not to open each card but to work in the **“Outgoing payments matching”** form. To open it, go to the **“Actions”** tab of the **“Outgoing payments”** list and click **“Payments matching”**.

![Outgoing payments matching form](images/outgoing-payments-matching.webp)

Form structure:

- at the top — **Date interval**: selects the payments by date (an empty interval means all dates);
- the upper table lists the payments in statuses **“To pay”** and **“Done”**: date, number, **Partner**, **Contract**, the amount and currency of the payment, **Paid**, **Left** with the debt currency, **Note** and **Reference**. The **“Not matched”** filter is on by default and leaves the payments with an unmatched remainder; **“Edit”** opens the payment card;
- bottom left — **Available**: the documents the selected payment can be matched with, with the **Pay before** date, the amount and the remaining amount (**Left**); the documents due earliest come first;
- bottom right — **Matched**: the documents the selected payment is already matched with; the amount in the **Paid** column can be corrected by hand.

How to match payments:

1. Select a payment in the upper table.
2. In the **“Available”** list select a document and click **“Match”** (or double-click the row) — the document gets its remaining amount, but not more than the unmatched remainder of the payment.
3. Repeat for other documents and payments.
4. Click **“Save”**. Until the form is saved, all changes can be undone with **“Cancel”**.

### A payment without a partner

The partner and the contract of a payment can be set right in its row of the upper table. While the partner is not set (for example, the payee is not identified yet), the **“Available”** list shows the open documents of **all partners** of the payment's company in the same debt currency. The **“Match”** action substitutes the partner and the contract of the selected document into such a payment.

### Match by amount

The **“Match by amount”** button matches all the payments shown in the upper table at once (taking the date interval and the filters into account): for each payment it finds an open document of the same partner whose remaining amount is **exactly equal** to the unmatched remainder of the payment.

- If several documents fit, the one due earliest is chosen (**Pay before**; when no due date is set, the document date is used instead).
- If several payments of one partner have the same amount, one click matches the earliest of them; click the button again — the next payment is matched with the next document of that amount.
- Payments without a partner and payments with no document of the same amount stay unmatched — match them by hand.

## Linking to an incoming payment

If the payment type has a linked incoming type, an outgoing payment in **To pay** shows a **"Create an incoming payment"** action (or creates one automatically when the type has **Automatically create incoming payment** set). This is how internal transfers are recorded — a "transfer out" paired with a "transfer in". The incoming payment takes the date of the outgoing one; a payment created automatically also follows later changes of that date.

## Finding “not matched” payments

The outgoing payments list has a **“Not matched”** filter — it helps find payments that are not linked to documents yet (they still affect the partner's overall balance, but do not close any specific document's remaining amount). Payments of types flagged as **Not a partner settlement** are not shown by this filter, and neither are drafts and canceled payments: it lists only payments in statuses **“To pay”** and **“Done”**.

The payments found are convenient to match in the mass matching form (see “Matching many payments at once” above).

## Export to a bank file

The payments waiting in **“To pay”** can be written into a file the bank imports as payment orders (ISO 20022 pain.001, CSV, Elixir-0, 1CClientBankExchange) instead of being typed into the online banking one by one: select them in the **Sel.** column of the list and click **“Export to bank”** on the **“Actions”** tab. The selected payments — and only they — go into the file; they must be of one company bank account. The date and time of the export are stored in the payment (**Exported**), and the **“Not exported”** filter finds the payments without an export date.

See: [Export payments to the bank](payment-export.md).

## Printing

The predefined print form is titled **"Outgoing payment"**; printing uses the **Outgoing payment templates** configured for the payment type.

See: [Reports and printing](reports-and-printing.md).

## Typical situations and solutions

### The payment is entered, but document debt did not change

Usually you need to perform **payments matching** with documents. If the document you need is not in the **“Available”** list, check the partner and the company of the payment, the debt currency of the payment and of the document, and whether the payment type is flagged as **Not a partner settlement** — such payments do not take part in debt.

### Cannot select an account/cash register

Check that the payment **type** matches the selected account/cash register kind (bank/cash). If needed, change the type.

### I don’t see the “Register Payment” button in a bill

This is usually caused by one of the following:

- the [bill](bills.md) is not moved to status **“To pay”**;
- a suitable outgoing payment type is not configured for the bill type;
- there is no remaining amount due for the bill (already paid or amount due is zero).