---
title: Eksport płatności do banku
---

**„Eksportuj do banku”** zapisuje oznaczone na liście [płatności wychodzące](outgoing-payments.md) — płatności oczekujące w statusie **„Do zapłaty”** — do pliku, który bank ich konta firmowego importuje jako polecenia przelewu, zamiast ręcznego wpisywania każdego przelewu w bankowości internetowej. Jedno uruchomienie zapisuje plik jednego konta bankowego firmy: wszystkie oznaczone płatności muszą być z jednego konta, a plik otwiera się do pobrania.

## Gdzie to znaleźć

- Akcja: zakładka **„Akcje”** listy **„Fakturowanie” → „Operacje” → „Płatności wychodzące”** — **„Eksportuj do banku”**. Przycisk jest aktywny, gdy na liście są oznaczone płatności.
- Formaty plików płatności: **„Fakturowanie” → „Konfiguracja” → „Formaty plików płatności”**.
- Format, w którym eksportowane są płatności konta firmowego: pole **„Format pliku płatności”** w sekcji **„Płatności”** karty konta (**„Fakturowanie” → „Konfiguracja” → „Konta”**).

## Szybki start

1. Otwórz kartę konta bankowego firmy i wybierz **„Format pliku płatności”** (w razie potrzeby utwórz go w **„Konfiguracja” → „Formaty plików płatności”**).
2. Otwórz **„Płatności wychodzące”** i oznacz płatności do wysłania w kolumnie **„Ozn.”**: muszą mieć status **„Do zapłaty”** i być z jednego konta bankowego firmy. Zebrać je pomagają filtry — filtr **„Konto firmowe”** na zakładce **„Filtry”** zawęża listę do jednego konta, a przycisk `*` pod listą odwraca oznaczenia: gdy nic nie jest oznaczone, oznacza wszystko, co pokazuje lista.
3. Kliknij **„Eksportuj do banku”** na zakładce **„Akcje”** (przycisk jest aktywny, gdy są oznaczone płatności).
4. Oznaczone płatności trafiają do pliku ich konta, a plik jest otwierany. Płatność, której typ pliku nie przyjmuje (nieodpowiednia waluta, brak kodu banku...), zatrzymuje eksport komunikatem z regułą.
5. Zaimportuj plik do bankowości internetowej. Po wykonaniu płatności przez bank wczytaj jego [wyciąg](bank-statements.md): pozycje zostaną powiązane z wyeksportowanymi płatnościami, które otrzymają status **„Wykonano”**. Bez wyciągów potwierdź płatności przyciskiem **„Zatwierdź”**.

## Formaty plików płatności

Format mówi, w jakiej postaci bank konta firmowego przyjmuje polecenia przelewu. Ma **nazwę** i **typ pliku**; pozostałe ustawienia zależą od typu. Tekstowy typ pliku wymaga **kodowania**; przy wyborze typu odpowiednie podstawia się samo.

| Typ pliku | Ustawienia |
|---|---|
| **ISO 20022 pain.001** | — |
| **CSV** | **Separator**, **Format daty**, **Kodowanie**, **Kolumny** |
| **Elixir-0** | **Kodowanie** |
| **1CClientBankExchange** | **Kodowanie** (tylko lokalizacja rosyjska) |

Nowa baza danych zawiera formaty **pain.001**, **Generic CSV** i **Elixir-0** (oraz **1CClientBankExchange** w lokalizacji rosyjskiej).

### ISO 20022 pain.001

Komunikat customer credit transfer initiation w XML — format importowany przez większość banków; w SEPA to jedyny format pakietowych przelewów w euro. Plik jest zapisywany w wersji **pain.001.001.09** (rewizja z 2019 roku, na którą przechodzą banki; rewizja z 2009 roku jest wycofywana).

Plik zawiera blok informacji o płatności na każdą datę wykonania i transakcję na każdą płatność:

- **data wykonania** to data płatności;
- **kwota** i **waluta** pochodzą z płatności (dowolna waluta akceptowana przez bank);
- odbiorca jest zapisywany z **nazwą partnera** i **kontem partnera** — jako IBAN, gdy numer nim jest, inaczej jako zwykły identyfikator konta; **BIC/SWIFT** banku partnera jest zapisywany, gdy jest wypełniony w [banku](settings.md);
- płatność z zaznaczeniem **SEPA Instant** (pole wyboru w bloku **„Inne informacje”** karty płatności) niesie typ płatności `SEPA`/`INST` — prośbę do banku o wykonanie przelewu w kilka sekund; taka płatność musi być w euro między kontami IBAN — inaczej eksport się zatrzymuje;
- **numer płatności** trafia do identyfikatora end-to-end (`EndToEndId`). Bank zwraca go w wyciągu, gdzie [import](bank-statements.md) camt.053 wczytuje go do pola **„Odnośnik wewnętrzny”** pozycji (gdy bank księguje każdy przelew osobną operacją i zwraca identyfikator — przy operacji zbiorczej lub bez identyfikatora zostaje tylko referencja banku) — po tym numerze pozycja wyciągu znajduje wyeksportowaną płatność;
- tytuł przelewu trafia do niestrukturalnej informacji o płatności (patrz niżej).

### CSV

Konfigurowalny plik tekstowy dla banków importujących własny układ CSV — typowy przypadek w krajach bez krajowego formatu poleceń przelewu. Układ opisują ustawienia formatu:

- **separator** (domyślnie `;`) i **kodowanie**;
- **format daty** — wzorzec dat (`yyyy-mm-dd`, `dd.mm.yyyy`...);
- **kolumny** — numery kolumn pól, od 1 do 9: **Data** (data płatności), **Numer**, **Kwota** (z kropką jako separatorem dziesiętnym), **Waluta**, **Kontrahent** (nazwa partnera), **Rachunek kontrahenta**, **BIC/SWIFT** (banku partnera), **Tytuł**, **Konto firmowe**. Pole bez numeru kolumny nie jest eksportowane.

Plik nie ma wiersza nagłówka. Wartość zawierająca separator, cudzysłów lub znak nowej linii jest ujmowana w cudzysłowy zgodnie z zasadami CSV.

### Elixir-0

Format tekstowy, z którego polskie banki importują przelewy krajowe. Każda płatność staje się jednym wierszem pól rozdzielonych przecinkami: data płatności, kwota w groszach, kody banków wyprowadzone z numerów rachunków, nazwy i adresy w cudzysłowach oraz tytuł — każdy tekst podzielony na linie po 35 znaków.

Eksportowane są tylko płatności w **PLN** między polskimi numerami rachunków (**NRB** — 26 cyfr, z prefiksem `PL` lub bez). **Kodowanie** to kodowanie oczekiwane przez bank (`Cp1250` w formacie predefiniowanym).

Płatność w całości rozliczona z fakturą zakupu, której złotowa faktura KSeF z VAT ma znacznik **mechanizmu podzielonej płatności** (MPP), jest zapisywana jako przelew split payment: klasyfikacja `53` i ustrukturyzowany tytuł `/VAT/.../IDC/.../INV/...` z częścią VAT (proporcjonalną do opłaconej części), NIP dostawcy i **numerem KSeF** faktury w polu `/INV/`: od 1 stycznia 2027 r. komunikat przelewu MPP musi go zawierać. Numer samej faktury jest używany tylko wtedy, gdy faktura nie ma numeru KSeF. Taka płatność musi być w całości rozliczona z **dokładnie jedną** fakturą zakupu — inaczej eksport się zatrzymuje.

### 1CClientBankExchange

Format tekstowy rosyjskich systemów klient-bank (`СекцияДокумент=Платежное поручение`), dostępny w lokalizacji rosyjskiej. Eksportowane są tylko płatności w **RUB**, firma musi mieć wypełnione pole **ИНН**, a oba banki — pole **ID** (rosyjski kod banku, БИК) na karcie banku. Data polecenia to data płatności.

## Które płatności są brane

Eksport bierze płatności oznaczone na liście (kolumna **„Ozn.”**) — dokładnie je, niezależnie od tego, co jeszcze konto ma w statusie **„Do zapłaty”**. Liczą się tylko oznaczenia widoczne na liście: oznaczona płatność ukryta przez filtry listy nie jest traktowana jako oznaczona. Wszystkie oznaczone płatności muszą mieć status **„Do zapłaty”** i być z jednego konta bankowego firmy; w przeciwnym razie eksport zatrzymuje się komunikatem, który wskazuje płatności w innym statusie niż **„Do zapłaty”**, płatności bez konta bankowego firmy albo konta, których płatności oznaczono razem. Konto musi mieć ustawiony **format pliku płatności**. Płatność bez **waluty** jest eksportowana w walucie domyślnej. Gdy część oznaczonych płatności była już eksportowana, akcja pyta, czy wyeksportować je ponownie: **„Tak”** eksportuje wszystko jeszcze raz, **„Nie”** zatrzymuje eksport.

Płatność, której plik formatu nie może przyjąć, zatrzymuje eksport komunikatem z regułą i numerami płatności:

- **brak rachunku bankowego kontrahenta** w płatności (pain.001);
- **brak kodu banku (БИК)** partnera albo firmy lub **brak ИНН firmy** — 1CClientBankExchange wymaga wypełnionego pola **ID** (rosyjski kod banku) na karcie banku oraz ИНН firmy;
- **waluta**, której typ pliku nie przyjmuje (tylko PLN dla Elixir-0, tylko RUB dla 1CClientBankExchange, brak waluty (także domyślnej) dla pain.001, płatność SEPA Instant nie w euro albo nie między rachunkami IBAN);
- numer rachunku niebędący polskim **NRB**, płatność podzielona zmieszana z innymi fakturami albo płatność podzielona bez możliwego do zbudowania **tytułu MPP** (Elixir-0);
- dwa polecenia przelewu otrzymujące ten sam **numer dokumentu i datę** (1CClientBankExchange wyprowadza numer dokumentu z ostatnich sześciu cyfr numeru płatności).

Popraw to, co wskazuje komunikat — albo usuń oznaczenie płatności — i uruchom eksport ponownie.

## Tytuł przelewu

Tytuł (opis, który partner widzi w swoim wyciągu) to:

1. **notatka** płatności, gdy jest wypełniona;
2. inaczej **numery u dostawcy** (lub numery własne) [faktur zakupu](bills.md), z którymi płatność jest rozliczona, rozdzielone przecinkami;
3. inaczej **numer** płatności.

Tytuł jest przycinany do tego, co przyjmuje typ pliku: 140 znaków w pain.001, cztery linie po 35 w Elixir-0, 210 w 1CClientBankExchange.

Faktura zakupu otrzymana z [KSeF](ksef/ksef.md) trafia do tytułu po swoim **numerze KSeF**: od 1 stycznia 2027 r. art. 108g ustawy o VAT wymaga podawania numerów KSeF opłacanych faktur w przelewie między podatnikami VAT. Faktura MPP jest zamiast tego opłacana z ustrukturyzowanym tytułem split payment, w którym numer KSeF trafia do pola `/INV/` (patrz Elixir-0 wyżej).

## Po eksporcie

Data i czas eksportu są zapisywane w płatności (kolumna **„Wyeksportowano”** listy), a filtr **„Niewyeksportowane”** znajduje płatności bez daty eksportu — połącz go z filtrem statusu **„Do zapłaty”**, aby zobaczyć, co jeszcze trzeba wysłać. Płatność pozostaje w statusie **„Do zapłaty”**, dopóki pieniądze nie zejdą z konta. Po wczytaniu [wyciągu bankowego](bank-statements.md) z wykonaną operacją jego pozycja zostaje powiązana z wyeksportowaną płatnością — po numerze płatności, który bank zwraca w polu **„Odnośnik wewnętrzny”**, a jeśli go brak, jako z jedyną płatnością konta o tej kwocie, partnerze i bliskiej dacie — a zapisane powiązanie nadaje płatności status **„Wykonano”**, więc nie jest ona eksportowana ponownie. Bez wyciągów potwierdź płatność przyciskiem **„Zatwierdź”**.

## Typowe sytuacje i rozwiązania

### Przycisk „Eksportuj do banku” jest nieaktywny

Przycisk na zakładce **„Akcje”** jest aktywny tylko wtedy, gdy na liście są oznaczone płatności: oznacz płatności do wysłania w kolumnie **„Ozn.”**. Oznaczona płatność ukryta przez filtry listy nie jest liczona.

### Eksport informuje, że oznaczonych płatności nie można wyeksportować

Komunikat wskazuje, co jest nie tak z oznaczonymi płatnościami: płatności w innym statusie niż **„Do zapłaty”**, płatności bez konta bankowego firmy (na przykład płatność gotówkowa) albo konta firmowe, do których należą oznaczone płatności — jedno uruchomienie zapisuje plik jednego konta. Usuń oznaczenia wskazanych płatności albo oznacz płatności jednego konta i uruchom eksport ponownie. Bez **formatu pliku płatności** na karcie konta plik nie zostaje zapisany, o czym eksport informuje.

### Eksport zatrzymuje się komunikatem

Komunikat podaje regułę, której plik nie spełnia: dodaj brakujące konto bankowe partnera, wypełnij pole **ID** (kod banku) na karcie banku albo porównaj walutę płatności z typem pliku — albo usuń oznaczenie płatności, aby wyeksportować pozostałe.

### Bank odrzuca plik

Sprawdź **kodowanie** formatu tekstowego, **kolumny** i **format daty** formatu CSV według szablonu banku oraz numery rachunków: dla Elixir-0 oba rachunki muszą być polskimi numerami 26-cyfrowymi.
