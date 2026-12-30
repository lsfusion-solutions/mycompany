---
title: Księgowanie z dokumentów źródłowych
---

Moduł księgowy dodaje pola konfiguracyjne do typów dokumentów oraz zakładkę **Zapisy księgowe** do dokumentów operacyjnych w innych modułach.

## Które typy dokumentów są rozszerzane

Ustawienia księgowe pojawiają się dla następujących typów:

- **Faktury zakupu** i **Faktury**: dziennik oraz pary debet/kredyt dla **Łącznej sumy**, **Kwoty netto** i **Podatku**; faktury zakupu mają też **Usługi**
- **Płatności przychodzące** i **Płatności wychodzące**: dziennik oraz pary debet/kredyt dla **Kwoty**
- **Przyjęcia**, **Wydania**, **Korekty zapasów** i **Odpad**: dziennik oraz pary debet/kredyt dla **Kosztu**
- **Odcinki płacowe**: dziennik oraz pary debet/kredyt dla **Wynagrodzenia netto**

Dodatkowo **typ faktury zakupu** może wskazywać **typ środka trwałego**, wykorzystywany przy tworzeniu środka trwałego z linii dokumentu.

## Co skonfigurować na karcie typu

Otwórz kartę typu dokumentu i sprawdź zakładkę **Księgowość**.

Minimalnie należy ustawić:

- **Dziennik**, do którego będą tworzone zapisy księgowe;
- wymagane pary kont debet/kredyt dla kwot używanych przez ten typ.

Jeśli para kont jest pusta, odpowiadająca jej linia zapisu nie zostanie utworzona.

## Zakładka Zapisy księgowe na karcie dokumentu

Dokumenty takie jak faktury zakupu, faktury, płatności, dokumenty magazynowe i odcinki płacowe otrzymują w szczegółach zakładkę **Zapisy księgowe**.

Zakładka pokazuje:

- **Wygeneruj**, jeśli zapis księgowy jeszcze nie istnieje;
- **Wygeneruj ponownie**, jeśli zapis księgowy już istnieje;
- nagłówek powiązanego zapisu: flaga zaksięgowania, firma, dziennik, numer, data, opis;
- linie zapisu z kontem, debetem i kredytem.

`Wygeneruj ponownie` jest niedostępne, jeśli powiązany zapis jest zablokowany datą blokady.

## Jak działa generowanie

Podczas generowania zapisu z dokumentu system przenosi:

- **Firmę**
- **Dziennik** z typu dokumentu
- **Datę** (datę dokumentu, datę wykonania lub termin płatności zależnie od rodzaju dokumentu)
- **Numer**
- **Opis**

Flaga **Zaksięgowano** w utworzonym zapisie zależy od statusu biznesowego dokumentu źródłowego:

- faktury zakupu i faktury używają statusu **Do zapłaty**;
- płatności przychodzące/wychodzące, przyjęcia, wydania, korekty i odpady używają statusu **Wykonano**;
- odcinki płacowe są traktowane jako aktywne i mogą być zaksięgowane od razu.

W rezultacie zapis może zostać utworzony, ale pozostać niezaksięgowany, jeśli dokument źródłowy nie znajduje się jeszcze w końcowym statusie procesu.

## Generowanie zbiorcze

Akcja **Generuj zapisy księgowe** w [Księdze głównej](reports.md) tworzy tylko brakujące zapisy dla dokumentów, które spełniają wymagany status biznesowy i należą do wybranej firmy oraz okresu.

## Dokumenty w innej walucie

Zapisy księgowe są prowadzone w walucie domyślnej. Kwoty faktury zakupu, faktury, płatności lub odcinka płacowego w innej walucie są przeliczane według [kursu walutowego](../masterdata/currencies.md) z daty dokumentu (dla odcinka płacowego — z terminu płatności). W fakturach zakupu i fakturach przeliczane są **Łączna suma** i **Podatek**, a **Kwota netto** to reszta przeliczonej sumy, dzięki czemu zapis pozostaje zbilansowany.

Różnica kursowa między dokumentem a jego płatnością nie jest księgowana: pozostaje na koncie rozrachunków, dopóki nie zdejmie jej ręczny zapis księgowy. Zapis zachowuje kwoty, z którymi został wygenerowany, dlatego po poprawieniu kursu użyj **Wygeneruj ponownie**.

## Usługi w fakturach zakupu

Para **Usługi** na karcie **typu faktury zakupu** księguje usługi z faktury zakupu, które nie zostały przydzielone do kosztu towarów. Bez niej zostają one na koncie Wn **Kwoty netto**: przyjęcia zdejmują z tego konta tylko koszt towarów. Zwykle po stronie Wn ustawia się konto kosztów, a po stronie Ma — konto Wn **Kwoty netto**.

Kwota pary to kwota linii usług bez podatku, tak jak w **Kwocie netto**, pomniejszona o część [przydzieloną](../invoicing/bill-cost.md) do linii faktur zakupu z towarami: tę część zdejmuje z konta przyjęcie tych towarów razem z towarami. Część przydzielona do zamówień produkcji wchodzi do kwoty pary.

Jeśli w fakturze zakupu nie ma takich usług, para nie tworzy linii.

## Tworzenie środka trwałego z linii faktury zakupu

Jeśli **typ faktury zakupu** ma przypisany **typ środka trwałego**, w linii dokumentu może pojawić się akcja **Utwórz środek trwały**.

Akcja jest dostępna, gdy:

- pozycja linii jest **towarem**;
- ilość w linii jest większa niż liczba już powiązanych z nią środków trwałych.

Podczas tworzenia środka trwałego system wypełnia:

- **Towar**
- **Firmę**
- **Typ** z typu faktury zakupu
- **Datę nabycia** z daty dokumentu
- **Koszt nabycia** z wartości netto linii, przeliczonej na walutę domyślną, gdy faktura zakupu jest w innej walucie
- **Notatkę** z opisu linii

Utworzony środek trwały jest następnie widoczny obok linii faktury zakupu.
