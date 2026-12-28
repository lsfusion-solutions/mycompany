---
title: Płatności wychodzące
---

Płatność wychodząca rejestruje **wypłatę środków** z firmowego konta bankowego lub z kasy.

Typowe scenariusze:

- płatność do dostawcy;
- zwrot dla klienta;
- inne wypłaty dla [partnerów](../masterdata/partners.md).

## Gdzie znaleźć

Otwórz: **„Fakturowanie” → „Operacje” → „Płatności wychodzące”**.

## Tworzenie płatności wychodzącej

1. Otwórz listę **„Płatności wychodzące”**.
2. Kliknij **„Dodaj”**.
3. Uzupełnij pola.
4. W razie potrzeby wykonaj **dopasowanie płatności** z dokumentami.
5. Zapisz dokument.

### Tworzenie płatności wychodzącej z faktury zakupu

Jeśli rejestrujesz płatności do dostawców na podstawie dokumentów, płatność wychodząca może zostać utworzona bezpośrednio z [faktury zakupu](bills.md).

Typowy przebieg:

1. Otwórz wymaganą **[fakturę zakupu](bills.md)**.
2. Ustaw dokument w status **„Do zapłaty”** (jeśli nadal jest w statusie Projekt).
3. Kliknij **„Rejestruj płatność”**.
4. Otworzy się utworzona karta płatności wychodzącej — zweryfikuj pola, w razie potrzeby skoryguj kwotę i zapisz.

Co zwykle jest wypełniane automatycznie:

- **partner** i jego konto/kasa;
- **firma** i jej konto/kasa;
- **typ** płatności (w zależności od typu faktury zakupu i ustawień);
- **waluta** (jeśli używana);
- **kwota** — zwykle równa bieżącej pozostałej kwocie do zapłaty dla faktury zakupu.

Co dzieje się z dopasowaniem:

- system od razu wykonuje **dopasowanie płatności** z tą fakturą zakupu, dzięki czemu [dług](debt-and-calendar.md) maleje;
- jeśli potrzebne jest inne dopasowanie (płatność częściowa, kilka płatności), dostosuj je w sekcji **„Dopasowanie płatności”**.

Ważne o statusach:

- akcja **„Rejestruj płatność”** jest dostępna tylko wtedy, gdy faktura zakupu ma status **„Do zapłaty”**;
- utworzona płatność wychodząca jest tworzona w statusie **„Do zapłaty”** (tzn. przygotowana do potwierdzenia wypłaty). Faktyczną wypłatę potwierdzasz akcją **„Zatwierdź”**.

Płatność wychodząca utworzona ręcznie zaczyna w statusie **„Projekt”**. Pełny przepływ to **Projekt → Do zapłaty → Wykonano → Anulowano**: akcja **„Oznacz jako Do zrobienia”** przenosi z „Projekt” do **„Do zapłaty”**, a **„Zatwierdź”** potwierdza wypłatę.

## Pola główne

Typowa płatność wychodząca zawiera:

- **Typ** — określa, skąd są wypłacane środki (bank/kasa) i jakie konta można wybierać.
- **Data i czas**.
- **Numer**.
- **Kwota**.
- **Partner** — komu wypłacane są środki.
- **Konto/kasa partnera** (jeśli używane).
- **Firma**.
- **Konto/kasa firmy** — skąd wypłacane są środki.
- **Umowa** — [umowa](../masterdata/contracts.md) z partnerem; pole jest widoczne, gdy partner ma umowy z firmą płatności (zobacz „Umowa w płatności” niżej).
- **Waluta** — wynika z konta firmy/typu.
- **Konto analityczne** (pozycja przepływów pieniężnych) — dopuszczone dla wybranego typu płatności.
- **Notatka**.
- **Odnośnik wewnętrzny** — krótki tekst odniesienia; jeśli **Notatka** lub **Odnośnik wewnętrzny** zawiera numer faktury zakupu, płatność zostaje **automatycznie dopasowana** do tej faktury zakupu. Kwoty, którą w tym samym zapisie wprowadzono dla tej faktury zakupu ręcznie, automatyczne dopasowanie nie zmienia.

Typ oznaczony jako **Nie jest rozliczeniem z partnerem** jest przeznaczony dla wypłat, które nie są rozliczeniami z partnerami (np. prowizje bankowe lub podatki). Płatności takiego typu nie są traktowane jako [dług](debt-and-calendar.md): nie wchodzą do długu partnera, nie są dopasowywane do dokumentów i nie są pokazywane przez filtr **„Nierozliczone”**. Flagę ustawia się w karcie typu płatności (zobacz [Ustawienia i katalogi](settings.md)).

### Umowa w płatności

Jeśli partner ma [umowy](../masterdata/contracts.md) z firmą płatności, w bloku **„Inne informacje”** widoczne jest pole **„Umowa”**. W wielu przypadkach jest ono wypełniane automatycznie:

- nowa płatność zapisana bez umowy otrzymuje umowę partnera z tą firmą, jeśli jest to **jedyna** taka umowa (dla typów oznaczonych jako **Płatność wewnętrzna** umowa nie jest podstawiana);
- płatność utworzona z faktury zakupu akcją **„Rejestruj płatność”** otrzymuje umowę faktury zakupu;
- jeśli w płatności nie wskazano umowy, akcja **„Rozlicz”** podstawia umowę dokumentu, z którym płatność jest rozliczana.

Jeśli po zmianie partnera lub firmy wybrana umowa już do nich nie pasuje, pole jest czyszczone — wybierz odpowiednią umowę ponownie.

## Dopasowanie płatności i zamykanie długu

Jeśli rozliczenia prowadzisz na podstawie dokumentów, dopasuj płatność wychodzącą do dokumentów, aby zamykała [dług](debt-and-calendar.md) dla wybranych dokumentów.

W karcie płatności wychodzącej jest sekcja **„Dopasowanie płatności”**:

- **Rozliczone** — już powiązane kwoty;
- **Dostępne** — dokumenty, które można opłacić (dla płatności wychodzącej są to [faktury zakupu](bills.md) dostawców);
- akcja **Rozlicz** (albo dwukrotne kliknięcie wiersza).

Dopasowanie jest dozwolone tylko pomiędzy dokumentami **tego samego partnera i tej samej firmy**, których dług jest prowadzony **w tej samej walucie**. Waluta długu to waluta [umowy](../masterdata/contracts.md) lub partnera, jeśli jest u nich ustawiona, w przeciwnym razie waluta domyślna (a jeśli przeliczanie długu na nią wyłączono w [ustawieniach](settings.md) — waluta samego dokumentu).

### Płatność częściowa

Jeśli kwota płatności jest mniejsza niż kwota dokumentu, [dług](debt-and-calendar.md) dokumentu pozostaje częściowo otwarty — można go zamknąć kolejnymi płatnościami.

### Jedna wypłata dla wielu dokumentów

Płatność wychodząca może zostać rozliczona z kilkoma dokumentami (np. opłacenie kilku [faktur zakupu](bills.md) jedną kwotą).

### Nadpłata

Jeśli zapłacono więcej, niż rozliczono z dokumentami, pozostałość pozostaje **nierozliczona**, dopóki nie zostanie zastosowana do innego dokumentu tego samego [partnera](../masterdata/partners.md).

## Dopasowanie wielu płatności naraz

Gdy trzeba rozliczyć wiele płatności naraz (np. wszystkie płatności z dnia lub miesiąca), wygodniej jest nie otwierać każdej karty, lecz pracować w formularzu **„Dopasowanie płatności wychodzących”**. Aby go otworzyć, na liście **„Płatności wychodzące”** przejdź do zakładki **„Akcje”** i kliknij **„Dopasowanie płatności”**.

Struktura formularza:

- u góry — **„Zakres dat”**: wybór płatności według daty (pusty zakres oznacza wszystkie daty);
- górna tabela zawiera płatności w statusach **„Do zapłaty”** i **„Wykonano”**: data, numer, **„Partner”**, **„Umowa”**, kwota i waluta płatności, **„Opłacono”**, **„Pozostało”** z walutą długu, **„Notatka”** i **„Odnośnik wewnętrzny”**. Filtr **„Nierozliczone”** jest domyślnie włączony i pozostawia płatności z nierozliczoną pozostałością; **„Edytuj”** otwiera kartę płatności;
- na dole po lewej — **„Dostępne”**: dokumenty, z którymi można rozliczyć wybraną płatność, z datą **„Termin płatności”**, kwotą i kwotą pozostałą (**„Pozostało”**); pierwsze są dokumenty z najwcześniejszym terminem płatności;
- na dole po prawej — **„Rozliczone”**: dokumenty, z którymi wybrana płatność jest już rozliczona; kwotę w kolumnie **„Opłacono”** można poprawić ręcznie.

Jak rozliczyć płatności:

1. Wybierz płatność w górnej tabeli.
2. Na liście **„Dostępne”** wybierz dokument i kliknij **„Rozlicz”** (albo dwukrotnie kliknij wiersz) — z dokumentem rozliczana jest jego kwota pozostała, ale nie więcej niż nierozliczona pozostałość płatności.
3. Powtórz dla innych dokumentów i płatności.
4. Kliknij **„Zapisz”**. Dopóki formularz nie został zapisany, wszystkie zmiany można cofnąć przyciskiem **„Anuluj”**.

### Płatność bez partnera

Partnera i umowę płatności można wskazać bezpośrednio w wierszu górnej tabeli. Dopóki partner nie jest wskazany (np. odbiorca nie został jeszcze ustalony), lista **„Dostępne”** pokazuje otwarte dokumenty **wszystkich partnerów** firmy płatności w tej samej walucie długu. Akcja **„Rozlicz”** podstawia do takiej płatności partnera i umowę wybranego dokumentu.

### Rozlicz według kwoty

Przycisk **„Rozlicz według kwoty”** rozlicza naraz wszystkie płatności pokazane w górnej tabeli (z uwzględnieniem zakresu dat i filtrów): dla każdej płatności wyszukiwany jest otwarty dokument tego samego partnera, którego kwota pozostała jest **dokładnie równa** nierozliczonej pozostałości płatności.

- Jeśli pasuje kilka dokumentów, wybierany jest dokument z najwcześniejszym terminem płatności (**„Termin płatności”**; gdy termin nie jest ustawiony, zamiast niego brana jest data dokumentu).
- Jeśli kilka płatności jednego partnera ma tę samą kwotę, jedno kliknięcie rozlicza najwcześniejszą z nich; kliknij przycisk ponownie — następna płatność zostanie rozliczona z następnym dokumentem o tej kwocie.
- Płatności bez partnera oraz płatności, dla których nie ma dokumentu o tej samej kwocie, pozostają nierozliczone — rozlicz je ręcznie.

## Powiązanie z płatnością przychodzącą

Jeśli typ płatności ma powiązany typ przychodzący, płatność wychodząca w statusie **„Do zapłaty”** pokazuje akcję **„Utwórz przychodzącą płatność”** (albo tworzy ją automatycznie, gdy typ ma ustawione **„Automatycznie utwórz przychodzącą płatność”**). W ten sposób rejestruje się przelewy wewnętrzne — „przelew wychodzący” w parze z „przelewem przychodzącym”. Płatność przychodząca otrzymuje datę płatności wychodzącej; utworzona automatycznie przejmuje także jej późniejsze zmiany.

## Wyszukiwanie płatności „nierozliczonych”

Lista płatności wychodzących ma filtr **„Nierozliczone”** — pomaga znaleźć płatności, które nie są jeszcze powiązane z dokumentami (wpływają one na ogólne saldo partnera, ale nie zamykają kwoty pozostałej żadnego konkretnego dokumentu). Płatności typów oznaczonych jako **Nie jest rozliczeniem z partnerem** nie są pokazywane przez ten filtr, podobnie jak płatności w statusach **„Projekt”** i **„Anulowano”**: filtr pokazuje tylko płatności w statusach **„Do zapłaty”** i **„Wykonano”**.

Znalezione płatności wygodnie jest rozliczać w formularzu dopasowania wielu płatności (zobacz sekcję „Dopasowanie wielu płatności naraz” powyżej).

## Eksport do pliku bankowego

Płatności oczekujące w statusie **„Do zapłaty”** można zapisać do pliku, który bank importuje jako polecenia przelewu (ISO 20022 pain.001, CSV, Elixir-0, 1CClientBankExchange), zamiast wpisywać je w bankowości internetowej pojedynczo: oznacz je w kolumnie **„Ozn.”** listy i kliknij **„Eksportuj do banku”** na zakładce **„Akcje”**. Do pliku trafiają oznaczone płatności — i tylko one; muszą być z jednego konta bankowego firmy. Data i czas eksportu są zapisywane w płatności (**„Wyeksportowano”**), a filtr **„Niewyeksportowane”** znajduje płatności bez daty eksportu.

Zobacz: [Eksport płatności do banku](payment-export.md).

## Drukowanie

Predefiniowany formularz wydruku nosi tytuł **„Płatność wychodząca”**; drukowanie korzysta z **szablonów płatności wychodzącej** skonfigurowanych dla typu płatności.

Zobacz: [Raporty i drukowanie](reports-and-printing.md).

## Typowe sytuacje i rozwiązania

### Płatność jest wprowadzona, ale dług dokumentu nie zmienił się

Zwykle trzeba wykonać **dopasowanie płatności** z dokumentami. Jeśli potrzebnego dokumentu nie ma na liście **„Dostępne”**, sprawdź partnera i firmę płatności, walutę długu płatności i dokumentu oraz to, czy typ płatności nie jest oznaczony jako **Nie jest rozliczeniem z partnerem** — takie płatności nie uczestniczą w długu.

### Nie można wybrać konta/kasy

Sprawdź, czy **typ** płatności odpowiada rodzajowi wybranego konta/kasy (bank/kasa). W razie potrzeby zmień typ.

### Nie widzę przycisku „Rejestruj płatność” na fakturze zakupu

Zwykle wynika to z jednej z przyczyn:

- [faktura zakupu](bills.md) nie została ustawiona w status **„Do zapłaty”**;
- dla typu faktury zakupu nie skonfigurowano odpowiedniego typu płatności wychodzącej;
- dla faktury zakupu nie ma pozostałej kwoty do zapłaty (jest już opłacona albo kwota do zapłaty wynosi zero).