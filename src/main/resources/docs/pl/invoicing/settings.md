---
title: Ustawienia i katalogi
---

## Gdzie znaleźć

Otwórz **„Fakturowanie” → „Konfiguracja” → „Ustawienia”**.

## Formularz „Ustawienia”

Sam formularz **„Ustawienia”** (**„Konfiguracja” → „Ustawienia”**) zawiera:

- katalogi **typów dokumentów** — **typy faktur zakupu**, **typy faktur**, **typy płatności przychodzących**, **typy płatności wychodzących** — każdy z numeratorem, partnerem domyślnym, ustawieniem, czy **cena zawiera podatki**, zachowaniem płatności/wydań oraz (dla zwrotów) flagą **„Zwrot”** i powiązanym polem **„Typ zwrotu”**, opisanymi w sekcji [Zwroty i korekty](refunds-and-corrections.md);
- katalog **grup podatków**;
- zakładkę **„Przedział wiekowania”** — granice przedziałów raportu [wiekowania zadłużenia](debt-and-calendar.md) (zobacz poniżej);
- przełącznik **„Pomiń konwersję długu na domyślną walutę”** — po włączeniu wartości długu są utrzymywane w walucie własnej każdego dokumentu, zamiast być przeliczane na walutę domyślną;
- **„Okres wyszukiwania płatności dla pozycji wyciągu bankowego (dni)”** — ile dni przed datą pozycji [wyciągu bankowego](bank-statements.md) lub po niej szukana jest płatność wprowadzona wcześniej; 5 dni, gdy pole jest puste.

Każdy typ dokumentu może również określać **walutę domyślną** podstawianą do jego dokumentów. Jest to niezależne od ogólnosystemowej **waluty domyślnej**, na którą przeliczane są wartości długu (o ile nie włączono przełącznika powyżej).

## Katalogi konfiguracji (osobne pozycje nawigatora)

Obok formularza „Ustawienia” grupa **„Konfiguracja”** zawiera te katalogi jako własne pozycje menu:

- **[Podatki](taxes.md)** — podatki i stawki podatków;
- **Warunki płatności** — zobacz poniżej;
- **Banki** — katalog banków;
- **Konta** — jeden katalog przechowujący zarówno **konta bankowe**, jak i **kasy** (dodawane odpowiednimi przyciskami); karta konta bankowego firmy zawiera też format jego wyciągów bankowych;
- **Konta analityczne** (pozycje przepływów pieniężnych) — służą do klasyfikacji płatności; dopuszczone per typ płatności;
- **Formaty wyciągów bankowych** — jak banki eksportują operacje kont firmy (CSV, Excel, camt.053, MT940), zobacz [Wyciągi bankowe](bank-statements.md);
- **Formaty plików płatności** — jak banki przyjmują polecenia przelewu kont firmy (ISO 20022 pain.001, CSV, Elixir-0, 1CClientBankExchange), zobacz [Eksport płatności do banku](payment-export.md).

Typy płatności dodatkowo mają flagę **„Płatność wewnętrzna”** oraz ustawienie **„Dozwolone typy konta”** (kasa / bank, wymagany co najmniej jeden).

Flaga **„Nie jest rozliczeniem z partnerem”** w karcie typu płatności oznacza typy, których płatności nie są rozliczeniami z partnerami — np. prowizje i odsetki bankowe, podatki. Płatności takiego typu nie są traktowane jako [dług](debt-and-calendar.md): nie wchodzą do długu partnera, nie są dopasowywane do dokumentów i nie są pokazywane w formularzach dopasowania (zobacz [Płatności przychodzące](incoming-payments.md), [Płatności wychodzące](outgoing-payments.md)).

[Bazy alokacji kosztów](bill-cost.md) do rozdziału kosztów usług ustawia się na towarach usługowych, a szablony wydruku konfiguruje się per typ dokumentu (zobacz [Raporty i drukowanie](reports-and-printing.md)).

## Warunki płatności

Warunki płatności przechowują liczbę **dni**; przypisane do partnera (osobno dla sprzedaży i zakupów) i kopiowane na dokumenty, sterują:

- obliczaniem daty **„Termin płatności”**;
- generowaniem [kalendarza płatności](debt-and-calendar.md);
- kontrolą przeterminowań.

## Przedziały wiekowania

Zakładka **„Przedział wiekowania”** formularza „Ustawienia” przechowuje przedziały raportu [wiekowania zadłużenia](debt-and-calendar.md). Każdy wiersz to przedział z górną granicą w dniach po terminie (**„Do (dni)”**); **nazwa** przedziału (`1-30`, `31-60`, …) jest wyliczana z granic. Nowa baza startuje z granicami 30, 60 i 90 dni; dodawaj i usuwaj wiersze, aby zmienić podział — długi starsze niż ostatnia granica trafiają do kolumny **„> N”** raportu. Granice muszą być dodatnie i różne.

## Import faktur zakupu z pliku

Jeśli w konfiguracji używane jest rozpoznawanie faktur zakupu z pliku, przygotuj wcześniej dwie grupy ustawień:

- w ogólnych ustawieniach integracji OpenAI uzupełnij klucz API. Jeśli chcesz sterować modelem, rozumowaniem albo wspólnymi dodatkowymi instrukcjami, utwórz konfiguracje GPT (zobacz [OpenAI i konfiguracje GPT](../administration/openai.md)). Jeśli model nie jest podany ani w żądaniu, ani w konfiguracji, używany jest `gpt-5`;
- w karcie **typu faktury zakupu** uzupełnij opis rozpoznawania. Przy pierwszej konfiguracji wygodnie jest najpierw wstawić tekst **domyślny**, a potem dopasować go do własnych dokumentów.

Jeśli dostępnych jest kilka konfiguracji GPT, podczas importu system poprosi o wybór konfiguracji przed wysłaniem pliku. Jeśli istnieje jedna konfiguracja, zostanie wybrana automatycznie.

Przed uruchomieniem rozpoznawania sprawdź też dane słownikowe:

- dostawcy oraz [towary](../masterdata/items.md) muszą być wcześniej wprowadzone i aktywne;
- [waluty](../masterdata/currencies.md) i [podatki](taxes.md) muszą już istnieć w systemie.

Działanie importu pojawia się na karcie faktury zakupu tylko dla tych typów, dla których uzupełniono opis rozpoznawania.
