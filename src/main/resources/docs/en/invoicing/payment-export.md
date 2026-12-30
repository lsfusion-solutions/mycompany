---
title: Export payments to the bank
---

**Export to bank** writes the [outgoing payments](outgoing-payments.md) selected in the list — payments waiting in the **"To pay"** status — into a file the bank of their company account imports as payment orders, instead of typing each transfer into the online banking by hand. One run writes the file of one company bank account: the selected payments must all be of one account, and the file opens for download.

## Where to find it

- The action: the **"Actions"** tab of the **"Invoicing" → "Operations" → "Outgoing payments"** list — **"Export to bank"**. The button is active when payments are selected in the list.
- Formats of the payment files: **"Invoicing" → "Configuration" → "Payment file formats"**.
- The format the payments of a company account are exported in: the **Payment file format** field in the **Payments** section of the account card (**"Invoicing" → "Configuration" → "Accounts"**).

## Quick start

1. Open the card of the company bank account and select its **Payment file format** (create one under **"Configuration" → "Payment file formats"** if needed).
2. Open **"Outgoing payments"** and select the payments to send in the **Sel.** column: they must be in the **"To pay"** status and of one company bank account. The filters help to gather them — the **Company account** filter of the **"Filters"** tab narrows the list to one account, and the `*` button under the list inverts the selection: with nothing selected, it selects everything the list shows.
3. Click **"Export to bank"** on the **"Actions"** tab (the button is active when payments are selected).
4. The selected payments are written into the file of their account, and the file is opened. A payment the file type cannot carry (a currency it does not take, a missing bank code...) stops the export with a message naming the rule.
5. Import the file into the online banking. After the bank executes the payments, load its [statement](bank-statements.md): the lines are linked to the exported payments, which makes them **Done**. Without statements, confirm the payments with **"Mark as Done"**.

## Payment file formats

A format tells how the bank of a company account takes its payment orders. It has a **Name** and a **File type**; the other settings depend on the type. A text file type requires a **Charset**; choosing the type fills a suitable one in.

| File type | Settings |
|---|---|
| **ISO 20022 pain.001** | — |
| **CSV** | **Separator**, **Date format**, **Charset**, **Columns** |
| **Elixir-0** | **Charset** (Polish localization only) |
| **1CClientBankExchange** | **Charset** (Russian localization only) |

A new database contains the formats **pain.001** and **Generic CSV** (plus **Elixir-0** in the Polish localization and **1CClientBankExchange** in the Russian one).

### ISO 20022 pain.001

The customer credit transfer initiation message in XML — the format most banks import; in SEPA it is the only format of batch euro transfers. The file is written in the **pain.001.001.09** version (the 2019 revision the banks are converging on; the 2009 one is being phased out).

The file holds a payment information block per execution date and a transaction per payment:

- the **execution date** is the date of the payment;
- the **amount** and the **currency** are taken from the payment (any currency the bank accepts);
- the creditor is written with the **name of the partner** and the **partner account** — as an IBAN when the number is one, otherwise as a plain account identifier; the **BIC/SWIFT** of the partner bank is written when it is filled in the [bank](settings.md);
- a payment marked **SEPA Instant** (the check box in the **Other information** block of the payment card) carries the `SEPA`/`INST` payment type, which asks the bank to execute the transfer in seconds; such a payment must be in euros between IBAN accounts — otherwise the export stops;
- the **number of the payment** goes into the end-to-end identifier (`EndToEndId`). The bank returns it in the statement, where the camt.053 [import](bank-statements.md) reads it into the **Reference** of the line (when the bank books each transfer as its own entry and returns the identifier — a batch entry, or one without it, keeps only the bank's reference) — by this number the line of the statement finds the exported payment;
- the title of the transfer goes into the unstructured remittance information (see below).

### CSV

A configurable text file for the banks that import their own CSV layout — the common case in the countries without a national payment-order format. The settings of the format describe the layout:

- **Separator** (`;` by default) and **Charset**;
- **Date format** — the pattern of the dates (`yyyy-mm-dd`, `dd.mm.yyyy`...);
- **Columns** — the column numbers of the fields, 1 through 9: **Date** (the date of the payment), **Number**, **Amount** (with a dot as the decimal separator), **Currency**, **Counterparty** (the partner name), **Counterparty account**, **BIC/SWIFT** (of the partner bank), **Title**, **Company account**. A field without a column number is not exported.

The file has no header row. A value holding the separator, a quote or a line break is quoted the CSV way.

### Elixir-0

The text format the Polish banks import domestic transfers from (Polish localization). Each payment becomes one line of comma-separated fields: the date of the payment, the amount in grosze, the bank codes derived from the account numbers, the quoted names and addresses, and the title, each text split into lines of 35 characters.

Only payments in **PLN** between Polish account numbers (**NRB** — 26 digits, with or without the `PL` prefix) can be exported. **Charset** is the encoding the bank expects (`Cp1250` in the predefined format).

A payment fully matched to a bill whose PLN KSeF invoice with VAT carries the **split payment** mark (MPP) is written as a split-payment transfer: the `53` classification and the structured title `/VAT/.../IDC/.../INV/...` with the VAT part (proportional to the paid part), the supplier NIP and the **KSeF number** of the invoice in the `/INV/` field: from 1 January 2027 the split-payment message has to carry it. The number of the invoice itself is used only when the invoice has no KSeF number. Such a payment must be fully matched to **exactly one** bill — otherwise the export stops.

### 1CClientBankExchange

The text format of the Russian client-bank systems (`СекцияДокумент=Платежное поручение`), available in the Russian localization. Only payments in **RUB** can be exported, the company must have the **TIN** (ИНН) filled, and both banks must have the **ID** (the Russian bank code, БИК) filled on the bank card. The date of an order is the date of the payment. The company **KPP** (КПП) and the partner **TIN** (ИНН) and **KPP** (КПП) are written when they are filled. **Charset** is `Cp1251` (`Кодировка=Windows`) or `Cp866` (`Кодировка=DOS`).

## Which payments are taken

The export takes the payments selected in the list (the **Sel.** column) — exactly them, whatever else the account has in the **"To pay"** status. Only the selection the list shows counts: a selected payment hidden by the filters of the list is not treated as selected. All the selected payments must be in the **"To pay"** status and of one company bank account; otherwise the export stops with a message that names the payments not in **"To pay"**, the payments without a company bank account, or the accounts the selection mixes. The account must have a **Payment file format** set. A payment without a **currency** goes in the default currency. When some of the selected payments have already been exported, the action asks whether to export them again: **Yes** exports everything once more, **No** stops the export.

A payment the file of the format cannot carry stops the export with a message naming the rule and the numbers of the payments:

- no **bank account of the partner** on the payment (pain.001);
- **no bank code (БИК)** of the partner or the company bank, or **no TIN (ИНН) of the company** — 1CClientBankExchange needs the **ID** of the bank (the Russian bank code) and the TIN of the company filled;
- a **currency** the file type does not take (PLN only for Elixir-0, RUB only for 1CClientBankExchange, no currency, not even the default one, for pain.001, a SEPA Instant payment not in euros or not between IBANs);
- an account number that is not a Polish **NRB**, a split payment mixed with other bills, or a split payment whose **MPP title** cannot be built (Elixir-0);
- two payment orders that would get the same **document number and date** (1CClientBankExchange derives the document number from the last six digits of the payment number).

Fix what the message names — or clear the selection of the payment — and run the export again.

## The title of the transfer

The title (the payment purpose the partner sees in its statement) is:

1. the **Note** of the payment, when it is filled;
2. else the **vendor references** (else the numbers) of the [bills](bills.md) the payment is matched to, separated by commas;
3. else the **number** of the payment.

The title is cut to what the file type takes: 140 characters in pain.001, four lines of 35 in Elixir-0, 210 in 1CClientBankExchange.

In the Polish localization, a bill received from KSeF goes into the title by its **KSeF number**: from 1 January 2027, art. 108g of the VAT act requires the KSeF numbers of the paid invoices in the transfer between VAT payers. An MPP bill is paid with the structured split-payment title instead, where the KSeF number goes into the `/INV/` field (see Elixir-0 above).

## After the export

The date and time of the export are stored in the payment (the **Exported** column of the list), and the **"Not exported"** filter finds the payments without an export date — combine it with the **"To pay"** status filter to see what is still to be sent. The payment stays in **"To pay"** until the money actually leaves the account. When the [bank statement](bank-statements.md) with the executed operation is loaded, its line is linked to the exported payment — by the payment number the bank returns in the **Reference**, else as the only payment of the account with that amount, partner and a close date — and the saved link makes the payment **Done**, so it is not exported again. Without statements, confirm the payment with **"Mark as Done"**.

## Typical situations and solutions

### The "Export to bank" button is inactive

The button on the **"Actions"** tab is active only when payments are selected in the list: select the payments to send in the **Sel.** column. A selected payment hidden by the filters of the list does not count.

### The export says the selected payments cannot be exported

The message names what is wrong with the selection: the payments that are not in the **"To pay"** status, the payments without a company bank account (a cash payment, for example), or the company accounts the selected payments are of — one run writes the file of one account. Clear the selection of the named payments, or select the payments of one account, and run the export again. Without a **Payment file format** on the account card no file can be written, and the export reports that.

### The export stops with a message

The message names the rule the file could not satisfy: add the missing partner bank account, fill the **ID** (the Russian bank code, БИК) on the bank's card, or check the currency of the payment against the file type — or clear the selection of the payment to export the rest.

### The bank refuses the file

Check the **Charset** of a text format, the **Columns** and the **Date format** of a CSV format against the bank's template, and the account numbers: for Elixir-0 both accounts must be Polish 26-digit numbers.
