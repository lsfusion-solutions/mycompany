---
title: Contracts
---

The **“Contracts”** directory is used to register contracts with partners and then select a contract in documents (if the process implies it).

![Contract list](images/contracts-list.webp)

## Contract card

Typical fields:

- **ID** (can be generated automatically);
- **Number**;
- **Date**;
- **End date** (if applicable);
- **Name** (if used);
- **Type** — the contract type (if used);
- **Company**;
- **Partner**;
- **Currency** (in the **Debt** block) — when set, the [debt](../invoicing/debt-and-calendar.md) of the documents with this contract is kept in this currency.

If the contract type has the **“Cost”** option enabled, the card also shows a **“Cost”** block with **Activation cost**, **Recurring cost** and **Recurring period**.

## Consistency checks

If a document allows selecting a contract, the system may check that:

- the document **company** matches the contract company;
- the document **partner** matches the contract partner.

If the selected contract no longer fits after the company or the partner is changed, it is cleared automatically — this is expected behavior that helps avoid errors. A contract that still fits stays selected. The rule applies to [invoices](../invoicing/invoices.md), [bills](../invoicing/bills.md) and [payments](../invoicing/payments.md) — both in the document card and in other forms where the partner or the company is changed (for example, in the mass payments matching form).

## Contract in payments

In a new [payment](../invoicing/payments.md) saved without a contract, the contract is substituted automatically when it is the partner's only contract with the payment's company. A payment created from an invoice or a bill gets the contract of that document, and a payment without a contract gets the contract of the document it is matched with by the **“Match”** action. See [Incoming payments](../invoicing/incoming-payments.md), [Outgoing payments](../invoicing/outgoing-payments.md).