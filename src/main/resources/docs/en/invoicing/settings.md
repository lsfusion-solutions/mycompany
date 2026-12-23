---
title: Settings and directories
---

## Where to find it

Open **"Invoicing" → "Configuration" → "Settings"**.

![The "Settings" form of the Invoicing module](images/settings.webp)

## The Settings form

The **Settings** form itself (**Configuration → Settings**) holds:

- the **document-type** directories — **Bill types**, **Invoice types**, **Incoming payment types**, **Outgoing payment types** — each with its numerator, default partner, whether the **price includes taxes**, the payment/shipment behaviour, and (for returns) the **Return** flag and its linked **Return type** described in [Refunds and corrections](refunds-and-corrections.md);
- the **Tax groups** directory;
- the **Aging bucket** tab — the bounds of the [debt aging](debt-and-calendar.md) buckets (see below);
- the **Skip converting debt to default currency** switch — when turned on, debt figures are kept in each document's own currency instead of being converted to the default currency;
- the **Search period for payments of bank statement lines (days)** — how many days before or after the date of a [bank statement](bank-statements.md) line a payment entered earlier is looked for; 5 days when it is empty.

Each document type can also define a **default currency** that is substituted into its documents. This is separate from the system-wide **default currency**, which is the one debt figures are converted to (unless the switch above is on).

## Configuration directories (separate navigator items)

Alongside the Settings form, the **Configuration** group contains these directories as their own menu items:

- **[Taxes](taxes.md)** — taxes and tax rates;
- **Payment terms** — see below;
- **Banks** — the bank reference;
- **Accounts** — a single directory holding both **bank accounts** and **cash accounts** (added via the respective buttons); the card of a company bank account also holds the format of its bank statements;
- **Analytic accounts** (cash-flow items) — used to classify payments; allowed per payment type;
- **Bank statement formats** — how the banks export the operations of the company accounts (CSV, Excel, camt.053, MT940), see [Bank statements](bank-statements.md);
- **Payment file formats** — how the banks take the payment orders of the company accounts (ISO 20022 pain.001, CSV, Elixir-0, 1CClientBankExchange), see [Export payments to the bank](payment-export.md).

Payment types additionally carry an **Internal payment** flag and an **allowed account types** setting (cash / bank, at least one required).

The **Not a partner settlement** flag on the payment type card marks the types whose payments are not settlements with partners — for example, bank fees and interest, taxes. Payments of such a type are not treated as [debt](debt-and-calendar.md): they are not included in the partner's debt, cannot be matched with documents and are not shown in the matching forms (see [Incoming payments](incoming-payments.md), [Outgoing payments](outgoing-payments.md)).

[Cost allocation bases](bill-cost.md) for distributing service costs are set on the service items, and print templates are configured per document type (see [Reports and printing](reports-and-printing.md)).

## Payment terms

Payment terms carry a number of **Days**; assigned to a partner (separately for sales and purchase) and copied onto documents, they drive:

- the **Pay before** date calculation;
- [payment calendar](debt-and-calendar.md) generation;
- overdue control.

![Payment terms directory](images/payment-terms-list.webp)

## Aging buckets

The **Aging bucket** tab of the Settings form keeps the buckets of the [debt aging](debt-and-calendar.md) report. Each row is a bucket with its upper bound in days overdue (**Up to (days)**); the **Name** of the bucket (`1-30`, `31-60`, …) is derived from the bounds. A new database starts with the bounds 30, 60 and 90; add or delete rows to change the breakdown — debts older than the last bound go to the **> N** column of the report. The bounds must be positive and different.

## Bill file import

If your configuration uses bill recognition from files, prepare two groups of settings in advance:

- in the global OpenAI integration settings, fill in the API key. To control the model, reasoning, or common additional instructions, create GPT configurations (see [OpenAI and GPT configurations](../administration/openai.md)). If neither the request nor the configuration specifies a model, `gpt-5` is used;
- in the **bill type** card, fill in the recognition **prompt**. For the initial setup, it is convenient to load the **default** text first and then adjust it to your documents if needed.

If several GPT configurations are available, the import action asks which configuration to use before sending the file. With one configuration, it is selected automatically.

Before starting recognition, also check your master data:

- vendors and [items](../masterdata/items.md) must already exist and be active;
- [currencies](../masterdata/currencies.md) and [taxes](taxes.md) must already exist in the system.

The import action appears on the bill card only for bill types with a configured prompt.
