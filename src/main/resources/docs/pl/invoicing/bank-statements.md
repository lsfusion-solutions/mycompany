---
title: Wyciągi bankowe
---

Wyciąg bankowy wczytuje operacje **konta bankowego** firmy z pliku eksportowanego przez bank, znajduje [partnerów](../masterdata/partners.md) operacji i tworzy z nich [płatności przychodzące](incoming-payments.md) i [wychodzące](outgoing-payments.md).

Wyciągi bankowe służą zwykle do:

- zarejestrowania płatności bankowych za okres naraz, zamiast wprowadzać je pojedynczo;
- sprawdzenia, czy operacje z pliku zgadzają się z saldami podanymi przez bank;
- znalezienia partnera każdej operacji po numerze rachunku lub nazwie.

## Gdzie znaleźć

- Wyciągi: **„Fakturowanie” → „Operacje” → „Wyciągi bankowe”**.
- Formaty plików banków: **„Fakturowanie” → „Konfiguracja” → „Formaty wyciągów bankowych”**.
- Format, w jakim przychodzą wyciągi konta firmy: pole **„Format wyciągu bankowego”** w sekcji **„Wyciągi bankowe”** karty konta (**„Fakturowanie” → „Konfiguracja” → „Konta”**).

![Lista wyciągów bankowych](images/bank-statements-list.webp)

## Szybki start

1. Otwórz **„Wyciągi bankowe”** i kliknij **„Dodaj”**.
2. Wybierz **„Konto firmowe”**: format konta zostanie podstawiony; w razie potrzeby wybierz inny **„Format”**.
3. Kliknij **„Import”** i wybierz plik wyeksportowany z banku. Zostaną utworzone pozycje i znalezieni partnerzy, a dla camt.053 i MT940 także salda i data.
4. Sprawdź pozycje: uzupełnij brakujących partnerów, w razie potrzeby zmień **„Typ płatności”** (np. dla opłat bankowych) i upewnij się, że pole **„Różnica”** jest puste.
5. Kliknij **„Zaksięguj”**: dla każdej pozycji zostanie utworzona płatność.

## Formaty wyciągów bankowych

Format opisuje, jak bank eksportuje operacje. Ma **„Nazwę”** i **„Typ pliku”**; pozostałe ustawienia zależą od typu:

| Typ pliku | Ustawienia |
|---|---|
| **CSV** | **„Separator”**, **„Kodowanie”**, **„Kolumny”** |
| **Excel** | **„Kolumny”** |
| **camt.053** | brak |
| **MT940** | **„Kodowanie”**, **„Szczegóły operacji (:86:)”** |

Nowa baza danych zawiera formaty **Generic CSV**, **Generic Excel**, **camt.053** i **MT940 (PL)**.

### CSV i Excel

**„Kolumny”** to numery kolumn pliku, pierwsza kolumna ma numer 1:

- **„Data”** (wymagana) — data operacji;
- **„Kwota”** — kwota ze znakiem: dodatnia dla wpływów, ujemna dla wypłat; albo zamiast niej
- **„Wn”** i **„Ma”** — kwoty wypłacone i otrzymane w dwóch kolumnach (znaki są pomijane);
- **„Waluta”** — jeśli jest wypełniona w pliku, musi być walutą konta;
- **„Kontrahent”**, **„Rachunek kontrahenta”**, **„Notatka”**, **„Odnośnik wewnętrzny”** — płatnik lub odbiorca, jego rachunek, tytuł płatności i odnośnik operacji.

Daty i kwoty są rozpoznawane automatycznie: daty w postaci `2026-12-01` lub `01.12.2026`, kwoty z kropką lub przecinkiem i znakiem minus. Wiersz bez rozpoznawalnej daty nie jest operacją — w ten sposób pomijane są nagłówki i podsumowania. Wiersz z datą, ale bez kwoty, jest pomijany i liczony w komunikacie importu. Kwoty z separatorem tysięcy (`1 234,56`) nie są rozpoznawane w CSV.

Dla CSV **„Separator”** to separator kolumn (domyślnie `;`), a **„Kodowanie”** to kodowanie pliku (domyślnie `UTF-8`; polskie banki często używają `Cp1250`). Pliki Excel (`.xlsx`, `.xls`) są czytane z pierwszego arkusza; komórki z datami i liczbami są brane bez zmian.

![Format Generic CSV](images/bank-statement-format-csv.webp)

### camt.053

Wyciąg ISO 20022 w XML, w dowolnej wersji. Plik może zawierać wyciągi z kilku dni i kilku rachunków. Ustawienia nie są potrzebne.

### MT940

Tekstowy wyciąg SWIFT. **„Kodowanie”** to kodowanie pliku (np. `UTF-8`, `Cp1250`, `Cp852`, `ISO-8859-2`).

Szczegóły operacji (pole `:86:`) składają się z podpól — separatora i dwucyfrowego kodu — których znaczenie różni się między bankami. W sekcji **„Szczegóły operacji (:86:)”** ustaw:

- **„Separator podpól”**, np. `~` lub `?`;
- **„Kontrahent”**, **„Rachunek kontrahenta”**, **„Notatka”** — kody podpól, w których się znajdują, oddzielone przecinkami; kilka podpól jest łączonych w tej kolejności.

Typowe ustawienia:

| Banki | Separator podpól | Kontrahent | Rachunek kontrahenta | Notatka |
|---|---|---|---|---|
| polskie | `~` | `32,33` | `38` | `20,21,22,23,24,25` |
| niemieckie | `?` | `32,33` | `31` | `20,21,22,23,24,25,26,27,28,29` |

Bez separatora albo gdy szczegóły nie mają podpól, cały tekst `:86:` staje się notatką.

![Format MT940 (PL)](images/bank-statement-format-mt940.webp)

## Wyciąg

Nagłówek zawiera:

- **„Numer”** i **„Data”** wyciągu;
- **„Konto firmowe”** — konto bankowe firmy; wynikają z niego **„Firma”** i **„Waluta”**. Gdy wyciąg ma pozycje, konta nie można zmienić;
- **„Format”** i zaimportowany **„Plik”**, który można otworzyć z wyciągu;
- **„Bilans”**: **„Saldo otwarcia”** i **„Saldo zamknięcia”**, **„Obrót”** — suma pozycji, oraz **„Różnica”** = saldo zamknięcia − saldo otwarcia − obrót. Niepusta różnica, podświetlona na czerwono, oznacza, że pozycje nie wyjaśniają sald.

Każda pozycja zawiera **„Datę”**, **„Kwotę”** (dodatnia — wpływ, ujemna — wypłata), **„Kontrahenta”** i **„Rachunek kontrahenta”** tak, jak zapisano je w pliku, **„Notatkę”**, **„Odnośnik wewnętrzny”**, **„Partnera”**, **„Typ płatności”** oraz, po zaksięgowaniu, **„Płatność”**. Pozycje można też dodawać i edytować ręcznie.

![Wyciąg bankowy zaimportowany z pliku camt.053](images/bank-statement-card.webp)

## Import pliku

Wybierz **„Konto firmowe”** i **„Format”** (w przeciwnym razie pojawi się komunikat *Najpierw wybierz format i rachunek*), kliknij **„Import”** i wybierz plik. Import:

1. czyta plik zgodnie z **„Typem pliku”** formatu;
2. bierze tylko operacje rachunku wyciągu — numery rachunków są porównywane po literach i cyfrach, IBAN z kodem kraju lub bez niego; operacje innych rachunków z pliku są pomijane;
3. sprawdza, czy operacje są w walucie konta;
4. dodaje pozycję dla każdej operacji;
5. dla camt.053 i MT940 wypełnia **„Saldo otwarcia”** najwcześniejszego dnia i **„Saldo zamknięcia”** najpóźniejszego dnia pliku oraz ustawia **„Datę”** wyciągu na datę salda zamknięcia; dla CSV i Excel datą wyciągu staje się data jego ostatniej operacji;
6. znajduje partnerów (zobacz niżej) i pokazuje *Import zakończony: N linie*.

Ponowny import pliku dodaje jego operacje jeszcze raz: system nie szuka już zaimportowanych operacji. Aby zaimportować plik od nowa, najpierw usuń pozycje.

### Co trafia do pozycji

| Pole | camt.053 | MT940 |
|---|---|---|
| **„Data”** | data księgowania, w przeciwnym razie data waluty | data księgowania z `:61:`, w przeciwnym razie data waluty |
| **„Kwota”** | kwota zapisu, ujemna dla obciążenia | kwota z `:61:`, ujemna dla obciążenia; storno (`RC`, `RD`) ma przeciwny znak |
| **„Kontrahent”**, **„Rachunek kontrahenta”** | dłużnik dla wpływu, wierzyciel dla wypłaty | podpola `:86:` ustawione w formacie |
| **„Notatka”** | nieustrukturyzowany tytuł płatności, w przeciwnym razie referencja wierzyciela, w przeciwnym razie informacja dodatkowa zapisu | podpola notatki z `:86:`, w przeciwnym razie całe `:86:` |
| **„Odnośnik wewnętrzny”** | referencja end-to-end płatnika, w przeciwnym razie referencja banku | referencja właściciela rachunku, o ile nie jest to `NONREF`, w przeciwnym razie referencja banku |

Zapis camt.053 z kilkoma transakcjami (paczka) staje się jedną pozycją bez kontrahenta.

## Partnerzy

Po imporcie dla każdej pozycji bez partnera wyszukiwany jest **„Partner”**:

1. aktywny partner, który ma **„Rachunek kontrahenta”** wśród swoich kont bankowych;
2. w przeciwnym razie aktywny partner o najdłuższej nazwie (co najmniej 7 znaków) zawartej w nazwie **„Kontrahenta”**.

Firma wyciągu nigdy nie jest brana jako partner. Partnera pozycji można też wybrać ręcznie; **„Rozpoznaj”** powtarza wyszukiwanie dla pozycji, które nadal nie mają partnera.

Dla kontrahenta, który nie jest jeszcze partnerem:

- **„Utwórz partnera”** tworzy przedsiębiorstwo z nazwą i rachunkiem pozycji i otwiera jego kartę. Uzupełnij bank rachunku na zakładce kont i zapisz kartę — wyciąg znajdzie wtedy nowego partnera.
- **„Utwórz rachunek”** dodaje rachunek kontrahenta do partnera wybranego w pozycji; rachunek jest zapisywany razem z wyciągiem.

Pozycję bez partnera też można zaksięgować: jej płatność zostanie utworzona bez partnera, którego można później ustawić w płatności.

## Typy płatności

Pozycja otrzymuje pierwszy bankowy typ płatności, który nie jest płatnością wewnętrzną — typ płatności przychodzącej dla wpływu i wychodzącej dla wypłaty. W razie potrzeby zmień go, np. na typ opłat bankowych lub odsetek. Typ płatności jest wymagany (*Nie określono typu płatności*).

## Księgowanie

Kliknij **„Zaksięguj”**. Wyciąg zostanie zapisany, a dla każdej pozycji zostanie utworzona płatność w statusie **„Wykonano”**:

- [płatność przychodząca](incoming-payments.md) dla kwoty dodatniej, [płatność wychodząca](outgoing-payments.md) dla ujemnej;
- z firmą, kontem firmowym i jego walutą, partnerem, datą, kwotą, typem płatności, notatką i odnośnikiem pozycji;
- z kontem partnera, jeśli partner ma rachunek kontrahenta.

Jak każda płatność, płatność, której **„Odnośnik wewnętrzny”** zawiera numer dokumentu jej partnera, jest automatycznie dopasowywana do tego dokumentu (zobacz [Płatności przychodzące](incoming-payments.md)).

Zaksięgowany wyciąg jest tylko do odczytu; kolumna **„Płatność”** otwiera płatność pozycji.

![Zaksięgowany wyciąg bankowy](images/bank-statement-posted.webp)

**„Rozksięguj”** prosi o potwierdzenie (*Wszystkie płatności wyciągu zostaną usunięte. Kontynuować?*), usuwa płatności wyciągu razem z ich dopasowaniem do dokumentów i przywraca wyciąg do edycji. Pozycji, która ma płatność, nie można usunąć (*Nie można usunąć pozycji, z której utworzono płatność*).

## FAQ

#### „Plik nie zawiera wyciągu rachunku …”

Plik należy do innego rachunku albo w ogóle nie jest wyciągiem (np. plik camt.052 lub camt.054). Sprawdź **„Konto firmowe”** wyciągu i numery rachunków w pliku.

#### „Nie można odczytać pliku jako …”

Plik nie pasuje do **„Typu pliku”** formatu — np. plik MT940 wybrany dla formatu camt.053. Wybierz inny format lub inny plik.

#### „Waluta różni się od waluty rachunku w wierszu N”

Operacja z pliku jest w innej walucie niż konto. Sprawdź kolumnę **„Waluta”** formatu i konto wyciągu.

#### Import nie utworzył pozycji albo pominął wiersze

Sprawdź numery kolumn formatu — przede wszystkim kolumnę **„Data”** — oraz **„Kodowanie”**. Wiersze bez kwoty mają zwykle pustą kwotę albo kwotę zapisaną z separatorem tysięcy.

#### Pole „Różnica” nie jest puste

Pozycje nie sumują się do sald: część wierszy pliku została pominięta, pozycje dodano lub usunięto ręcznie albo salda wpisane ręcznie dotyczą innego okresu.
