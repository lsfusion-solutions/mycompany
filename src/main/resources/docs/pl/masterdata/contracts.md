---
title: Umowy
---

Słownik **„Umowy”** służy do rejestrowania umów z partnerami, a następnie wybierania umowy w dokumentach (jeśli proces tego wymaga).

## Karta umowy

Typowe pola:

- **ID** (może być generowane automatycznie);
- **Numer**;
- **Data**;
- **Data końcowa** (jeśli dotyczy);
- **Nazwa** (jeśli używana);
- **Typ** — typ umowy (jeśli używany);
- **Firma**;
- **Partner**;
- **Waluta** (w bloku **„Dług”**) — jeśli jest ustawiona, [dług](../invoicing/debt-and-calendar.md) dokumentów z tą umową jest prowadzony w tej walucie.

Jeśli typ umowy ma włączoną opcję **„Koszt”**, karta pokazuje również blok **„Koszt”** z polami **Koszt początkowy**, **Rata** i **Okres płatności**.

## Kontrole spójności

Jeśli dokument pozwala wybrać umowę, system może sprawdzać, czy:

- **firma** w dokumencie pasuje do firmy w umowie;
- **partner** w dokumencie pasuje do partnera w umowie.

Jeśli po zmianie firmy lub partnera wybrana umowa już do nich nie pasuje, jest automatycznie czyszczona — to oczekiwane zachowanie, które pomaga uniknąć błędów. Umowa, która nadal pasuje, pozostaje wybrana. Reguła działa w [fakturach](../invoicing/invoices.md), [fakturach zakupu](../invoicing/bills.md) i [płatnościach](../invoicing/payments.md) — zarówno w karcie dokumentu, jak i w innych formularzach, w których zmienia się partnera lub firmę (np. w formularzu dopasowania wielu płatności).

## Umowa w płatnościach

W nowej [płatności](../invoicing/payments.md) zapisanej bez umowy umowa jest podstawiana automatycznie, jeśli jest to jedyna umowa partnera z firmą płatności. Płatność utworzona z faktury lub faktury zakupu otrzymuje umowę tego dokumentu, a płatność bez umowy — umowę dokumentu, z którym jest rozliczana akcją **„Rozlicz”**. Zobacz: [Płatności przychodzące](../invoicing/incoming-payments.md), [Płatności wychodzące](../invoicing/outgoing-payments.md).