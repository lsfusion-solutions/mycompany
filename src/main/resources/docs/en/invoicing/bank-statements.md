---
title: Bank statements
---

A bank statement loads the operations of a company **bank account** from the file its bank exports, finds the [partners](../masterdata/partners.md) of the operations and creates [incoming](incoming-payments.md) and [outgoing payments](outgoing-payments.md) from them.

Bank statements are typically used to:

- register the bank payments of a period at once instead of entering them one by one;
- check that the operations of the file add up to the balances reported by the bank;
- find the partner of each operation by its account number or its name.

## Where to find it

- Statements: **“Invoicing” → “Operations” → “Bank statements”**.
- Formats of the bank files: **“Invoicing” → “Configuration” → “Bank statement formats”**.
- The format the statements of a company account come in: the **Bank statement format** field in the **Bank statements** section of the account card (**“Invoicing” → “Configuration” → “Accounts”**).

![The list of bank statements](images/bank-statements-list.webp)

## Quick start

1. Open **“Bank statements”** and click **“Add”**.
2. Select the **Company account**: the format of the account is filled in; choose another **Format** if needed.
3. Click **“Import”** and choose the file exported by the bank. The lines are created, the partners are found, and for camt.053 and MT940 the balances and the date are filled in.
4. Check the lines: set the missing partners, change the **Payment type** where needed (for example, for bank fees) and make sure the **Difference** is empty.
5. Click **“Post”**: a payment is created for every line.

## Bank statement formats

A format tells how a bank exports its operations. It has a **Name** and a **File type**; the other settings depend on the type:

| File type | Settings |
|---|---|
| **CSV** | **Separator**, **Charset**, **Columns** |
| **Excel** | **Columns** |
| **camt.053** | none |
| **MT940** | **Charset**, **Operation details (:86:)** |

A new database contains the formats **Generic CSV**, **Generic Excel**, **camt.053** and **MT940 (PL)**.

### CSV and Excel

**Columns** are the numbers of the columns of the file, the first column being 1:

- **Date** (required) — the date of the operation;
- **Amount** — the signed amount: positive for money received, negative for money paid; or, instead of it,
- **Debit** and **Credit** — the amounts paid and received in two columns (their signs are ignored);
- **Currency** — when filled in the file, it must be the currency of the account;
- **Counterparty**, **Counterparty account**, **Note**, **Reference** — the payer or the payee, their account, the purpose of the payment and the reference of the operation.

Dates and amounts are recognized automatically: dates like `2026-12-01` or `01.12.2026`, amounts with a dot or a comma and a minus sign. A row without a recognizable date is not an operation — headers and totals are skipped this way. A row with a date and without an amount is skipped and counted in the import message. Amounts with thousands separators (`1 234,56`) are not recognized in CSV.

For CSV, **Separator** is the delimiter of the columns (`;` by default) and **Charset** is the encoding of the file (`UTF-8` by default; Polish banks often use `Cp1250`). Excel files (`.xlsx`, `.xls`) are read from the first sheet; cells with dates and numbers are taken as they are.

![The Generic CSV format](images/bank-statement-format-csv.webp)

### camt.053

The ISO 20022 statement in XML, of any version. A file may contain the statements of several days and several accounts. No settings are needed.

### MT940

The SWIFT text statement. **Charset** is the encoding of the file (for example `UTF-8`, `Cp1250`, `Cp852`, `ISO-8859-2`).

The details of an operation (field `:86:`) consist of subfields — a separator followed by a two-digit code — whose meaning differs between banks. In **Operation details (:86:)** set:

- **Subfield separator**, for example `~` or `?`;
- **Counterparty**, **Counterparty account**, **Note** — the codes of the subfields that hold them, separated by commas; several subfields are joined in this order.

Typical settings:

| Banks | Subfield separator | Counterparty | Counterparty account | Note |
|---|---|---|---|---|
| Polish | `~` | `32,33` | `38` | `20,21,22,23,24,25` |
| German | `?` | `32,33` | `31` | `20,21,22,23,24,25,26,27,28,29` |

Without a separator, or when the details have no subfields, the whole text of `:86:` becomes the note.

![The MT940 (PL) format](images/bank-statement-format-mt940.webp)

## The statement

The header holds:

- **Number** and **Date** of the statement;
- **Company account** — a bank account of a company; the **Company** and the **Currency** follow from it. Once the statement has lines, the account cannot be changed;
- **Format** and the imported **File**, which can be opened from the statement;
- **Balance**: **Opening balance** and **Closing balance**, **Turnover** — the sum of the lines, and **Difference** = closing balance − opening balance − turnover. A non-empty difference, highlighted in red, means that the lines do not explain the balances.

Each line holds the **Date**, the **Amount** (positive — money received, negative — money paid), the **Counterparty** and the **Counterparty account** as written in the file, the **Note**, the **Reference**, the **Partner**, the **Payment type** and, after posting, the **Payment**. Lines can also be added and edited by hand.

![A bank statement imported from a camt.053 file](images/bank-statement-card.webp)

## Importing a file

Select the **Company account** and the **Format** (otherwise the message *Select the format and the account first* is shown), click **“Import”** and choose the file. The import:

1. reads the file as the **File type** of the format;
2. takes the operations of the statement's account only — account numbers are compared by their letters and digits, an IBAN with or without its country code; the operations of other accounts in the file are skipped;
3. checks that the operations are in the currency of the account;
4. adds a line per operation;
5. for camt.053 and MT940 fills the **Opening balance** of the earliest day and the **Closing balance** of the latest day of the file, and sets the **Date** of the statement to the date of the closing balance; for CSV and Excel the date of the statement becomes the date of its last operation;
6. finds the partners (see below) and shows *Import completed: N lines*.

Importing a file once more adds its operations again: the system does not look for operations already imported. To import a file anew, delete the lines first.

### What goes into a line

| Field | camt.053 | MT940 |
|---|---|---|
| **Date** | the booking date, else the value date | the entry date of `:61:`, else its value date |
| **Amount** | the amount of the entry, negative for a debit | the amount of `:61:`, negative for a debit; a reversal (`RC`, `RD`) has the opposite sign |
| **Counterparty**, **Counterparty account** | the debtor for money received, the creditor for money paid | the subfields of `:86:` set in the format |
| **Note** | the unstructured remittance information, else the reference of the creditor, else the additional information of the entry | the note subfields of `:86:`, else the whole `:86:` |
| **Reference** | the end-to-end reference of the payer, else the reference of the bank | the reference of the account owner unless it is `NONREF`, else the reference of the bank |

A camt.053 entry of several transactions (a batch) becomes one line without a counterparty.

## Partners

After the import, the **Partner** of each line without one is found:

1. an active partner that has the **Counterparty account** among its bank accounts;
2. else the active partner with the longest name (at least 7 characters) contained in the **Counterparty** name.

The company of the statement is never taken as a partner. The partner of a line can also be chosen by hand; **“Recognize”** repeats the search for the lines that still have no partner.

For a counterparty that is not yet a partner:

- **“Create partner”** creates a legal entity with the name and the account of the line and opens its card. Fill in the bank of the account on the accounts tab and save the card — the statement then finds the new partner.
- **“Create account”** adds the counterparty account to the partner chosen in the line; the account is saved with the statement.

A line without a partner can be posted too: its payment is created without a partner, which can be set in the payment later.

## Payment types

A line gets the first bank payment type that is not an internal payment — an incoming payment type for money received and an outgoing one for money paid. Change it where needed, for example to a bank fees or bank interest type. The payment type is required (*Payment type is not specified*).

## Posting

Click **“Post”**. The statement is saved and a payment in status **Done** is created for every line:

- an [incoming payment](incoming-payments.md) for a positive amount, an [outgoing payment](outgoing-payments.md) for a negative one;
- with the company, the company account and its currency, the partner, the date, the amount, the payment type, the note and the reference of the line;
- with the partner's account when the partner has the counterparty account.

As with any payment, a payment whose **Reference** contains the number of a document of its partner is matched with that document automatically (see [Incoming payments](incoming-payments.md)).

A posted statement is read-only; the **Payment** column opens the payment of a line.

![A posted bank statement](images/bank-statement-posted.webp)

**“Unpost”** asks for confirmation (*All payments of the statement will be deleted. Continue ?*), deletes the payments of the statement together with their matching with documents, and returns the statement to editing. A line that has a payment cannot be deleted (*You cannot delete the line from which the payment was created*).

## FAQ

#### “The file has no statement of the account …”

The file belongs to another account, or it is not a statement at all (for example, a camt.052 or camt.054 file). Check the **Company account** of the statement and the account numbers in the file.

#### “The file cannot be read as …”

The file does not match the **File type** of the format — for example, an MT940 file chosen for a camt.053 format. Choose another format or another file.

#### “The currency differs from the account currency in row N”

An operation of the file is in another currency than the account. Check the **Currency** column of the format and the account of the statement.

#### The import created no lines or skipped rows

Check the column numbers of the format — the **Date** column first — and the **Charset**. Rows without an amount usually have an empty amount or an amount written with thousands separators.

#### The Difference is not empty

The lines do not add up to the balances: some rows of the file were skipped, lines were added or deleted by hand, or the balances entered by hand cover another period.
