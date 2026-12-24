---
title: Bank statements
---

A bank statement loads the operations of a company **bank account** from the file its bank exports, finds the [partners](../masterdata/partners.md) of the operations and turns them into [incoming](incoming-payments.md) and [outgoing payments](outgoing-payments.md): an operation whose payment is already in the system is linked to that payment, and a payment is created for each of the others.

Bank statements are typically used to:

- register the bank payments of a period at once instead of entering them one by one;
- link the operations to the payments entered in advance — for example, with **“Register Payment”** on a bill — instead of creating them once more;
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
3. Click **“Import”** and choose the file exported by the bank. The lines are created, the partners are found, the lines whose payments are already in the system are linked to them, and for camt.053 and MT940 the balances and the date are filled in.
4. Check the lines: set the missing partners, choose the payment of the lines whose **Payment** cell is highlighted, change the **Payment type** where needed (for example, for bank fees) and make sure the **Difference** is empty.
5. Click **“Post”**: a payment is created for every line that has none; the payments the lines are linked to get the **Done** status and are not changed otherwise. When every line is linked to its payment, there is nothing to post: save the statement.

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
- **Balance**: **Opening balance** and **Closing balance**, **Turnover** — the sum of the lines, and **Difference** = closing balance − opening balance − turnover. A non-empty difference, highlighted in red, means that the lines do not explain the balances;
- **Posted** — set when every line of the statement has its payment (see “Posting” below).

Each line holds the **Date**, the **Amount** (positive — money received, negative — money paid), the **Counterparty** and the **Counterparty account** as written in the file, the **Note**, the **Reference**, the **Partner**, the **Payment type** and the **Payment** — the payment the line is linked to or the one created from it by posting. Lines can also be added and edited by hand; a line that has its payment is read-only.

![A bank statement imported from a camt.053 file](images/bank-statement-card.webp)

## Importing a file

Select the **Company account** and the **Format** (otherwise the message *Select the format and the account first* is shown), click **“Import”** and choose the file. The import:

1. reads the file as the **File type** of the format;
2. takes the operations of the statement's account only — account numbers are compared by their letters and digits, an IBAN with or without its country code; the operations of other accounts in the file are skipped;
3. checks that the operations are in the currency of the account;
4. adds a line per operation;
5. for camt.053 and MT940 fills the **Opening balance** of the earliest day and the **Closing balance** of the latest day of the file, and sets the **Date** of the statement to the date of the closing balance; for CSV and Excel the date of the statement becomes the date of its last operation;
6. finds the partners and the payments entered before the statement (see below) and shows *Import completed: N lines*.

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

The company of the statement is never taken as a partner. The partner of a line can also be chosen by hand; **“Recognize”** repeats the search for the lines that still have no partner and no payment.

For a counterparty that is not yet a partner:

- **“Create partner”** creates a legal entity with the name and the account of the line and opens its card. Fill in the bank of the account on the accounts tab and save the card — the statement then repeats the search, as **“Recognize”** does, and finds the new partner.
- **“Create account”** adds the counterparty account to the partner chosen in the line; the account is saved with the statement.

A line without a partner can be posted too: its payment is created without a partner, which can be set in the payment later.

## Payment types

A line gets the first bank payment type that is not an internal payment — an incoming payment type for money received and an outgoing one for money paid. Change it where needed, for example to a bank fees or bank interest type. The payment type is required (*Payment type is not specified*).

## Payments entered before the statement

An operation of the bank may already have its payment in the system: an outgoing payment waiting in the **To pay** status, a payment registered with **“Register Payment”** on an invoice or a bill, the incoming payment of an internal transfer. The line of such an operation is linked to that payment, so that posting the statement does not create a second one.

The **candidates** of a line are the payments that:

- are of the company account of the statement and have the direction and the amount of the line;
- are not canceled and are not linked to a line of any statement;
- are dated within the search period before or after the date of the line — the **Search period for payments of bank statement lines (days)** of the [settings](settings.md), 5 days when it is empty;
- have the partner of the line, unless the payment or the line has no partner.

After the import, and with **“Recognize”**, a line without a payment is linked to the payment found for it unambiguously:

1. the candidate whose **Number** is the **Reference** of the line. A bank returns the number an exported payment was sent with as the end-to-end reference;
2. else the only candidate of the line. A line without a partner is linked this way only to a payment that has no partner either or is a transfer between the accounts of the company: the payment of another partner with the same amount is left for you to confirm.

A line with several candidates is left to you. When two lines find the same payment — two equal operations and one payment entered before — the statement cannot be saved until you drop the payment in one of them. The **Payment** cell of a line that has candidates and no payment is highlighted: double-click it to see the candidates with their dates, partners and notes, select one and click **“Ok”**. The same window opens for a line that has its payment: **“Edit”** opens the card of the selected payment, another payment can be chosen instead, and **“Drop”** leaves the line without a payment — the payment it had stays in the system as it is, with the **Done** status a saved link has given it. **“Recognize”** links a line left without a payment again when its payment is found unambiguously. A linked line needs no partner of its own.

![The payments a line can be linked to](images/bank-statement-payments.webp)

A payment a line is linked to has gone through the bank: when the link is saved, the payment gets the **Done** status — an outgoing payment waiting in **To pay** leaves it. The date and the other fields of the payment stay as they were entered.

For a transfer between two accounts of the company, post the statement of the sending account first — when the transfer was not entered in advance, with an internal payment type in the **Payment type** of its line and, with several companies, the receiving company as its **Partner**. The incoming payment created automatically from the outgoing one (see [Outgoing payments](outgoing-payments.md)) is then found for the line of the statement of the receiving account. Deleting the outgoing payment cancels that incoming payment — also when a line of the statement of the receiving account is linked to it: drop the link of that line then.

## Posting

Click **“Post”**. The statement is saved, and a payment in status **Done** is created for every line that has none:

- an [incoming payment](incoming-payments.md) for a positive amount, an [outgoing payment](outgoing-payments.md) for a negative one;
- with the company, the company account and its currency, the partner, the date, the amount, the payment type, the note and the reference of the line;
- with the partner's account when the partner has the counterparty account.

As with any payment, a payment whose **Note** or **Reference** contains the number of a document of its partner is matched with that document automatically (see [Incoming payments](incoming-payments.md)).

The payments the lines are linked to only get the **Done** status.

A line is posted when it has its payment, and a statement is **Posted** when every line of it has. **“Post”** is shown while there are lines without a payment; a statement whose lines are all linked to payments is posted as soon as it is saved. A line that has its payment cannot be edited or deleted; to open the payment, double-click its **Payment** cell and click **“Edit”**. The card of the payment shows its **Bank statement**, which opens from there; the lists of payments have this column too.

![A posted bank statement](images/bank-statement-posted.webp)

A statement is not unposted as a whole: each line follows its own payment.

- To correct what a line was posted as, open its payment and change it there.
- To post a line anew, delete its payment in the list of incoming or outgoing payments, or detach the payment with **“Drop”** — a canceled payment, for example. The line can be edited again, and **“Post”** creates a new payment for it.

A posted statement cannot be deleted; deleting a statement leaves the payments of its lines in the system.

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

#### How to undo the posting of a statement

There is no action that unposts a statement. Delete the payments that should not have been created in the lists of incoming and outgoing payments — or correct them there. A line whose payment was deleted has no payment again: it can be edited, deleted or posted anew.

#### A line was not linked to its payment

Check that the payment is of the account of the statement, has the amount of the line, is not canceled and is not linked to another line; that its date is within the search period and its partner is the partner of the line. A line with several candidates and a line without a partner whose candidate has one are not linked automatically: choose the payment in the highlighted **Payment** cell.
