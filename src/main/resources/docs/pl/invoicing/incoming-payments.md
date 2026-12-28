---
title: Płatności przychodzące
---

Płatność przychodząca rejestruje **wpływ środków od [partnera](../masterdata/partners.md)** (np. klienta) na firmowe **konto bankowe** lub do **kasy**.

Płatności przychodzące są zwykle używane do:

- zarejestrowania faktu wpływu środków;
- dopasowania płatności do dokumentów (zamykanie [długu](debt-and-calendar.md) dla [faktur](invoices.md));
- sprawdzenia, które dokumenty są opłacone w całości/częściowo i jaki [dług](debt-and-calendar.md) pozostaje.

## Gdzie znaleźć

Otwórz: **„Fakturowanie” → „Operacje” → „Płatności przychodzące”**.

## Tworzenie płatności przychodzącej

1. Otwórz listę **„Płatności przychodzące”**.
2. Kliknij **„Dodaj”**.
3. Uzupełnij wymagane pola (patrz niżej).
4. W razie potrzeby wykonaj **dopasowanie płatności** z dokumentami.
5. Zapisz dokument.

### Tworzenie płatności przychodzącej z faktury

Jeśli rejestrujesz płatności na podstawie [faktur](invoices.md), płatność przychodząca może zostać utworzona bezpośrednio z faktury.

Typowy przebieg:

1. Otwórz wymaganą **[fakturę](invoices.md)**.
2. Ustaw dokument w status **„Do zapłaty”** (jeśli nadal jest w statusie Projekt).
3. Kliknij **„Rejestruj płatność”**.
4. Otworzy się utworzona karta płatności przychodzącej — zweryfikuj pola i zapisz.

Co zwykle jest wypełniane automatycznie:

- **partner** i jego konto/kasa;
- **firma** i jej konto/kasa;
- **typ** płatności (w zależności od typu faktury i ustawień);
- **waluta** (jeśli używana);
- **kwota** — zwykle równa bieżącej pozostałej kwocie do zapłaty dla faktury.

Co dzieje się z dopasowaniem:

- system od razu wykonuje **dopasowanie płatności** z tą fakturą, dzięki czemu dług maleje;
- jeśli zmienisz kwotę płatności albo potrzebujesz innego dopasowania, dostosuj je w sekcji **„Dopasowanie płatności”**.

Ważne o statusach:

- akcja **„Rejestruj płatność”** jest dostępna tylko wtedy, gdy faktura ma status **„Do zapłaty”**;
- utworzona płatność przychodząca jest tworzona w statusie **„Wykonano”** (tzn. rejestruje fakt wpływu środków).

Płatność przychodząca utworzona ręcznie zaczyna w statusie **„Projekt”**; użyj akcji **„Zatwierdź”**, aby ją zaksięgować. Płatności przychodzące nie mają osobnego etapu „Do zapłaty” — przebieg to **„Projekt” → „Wykonano” → „Anulowano”**.

## Pola główne

Dokładny zestaw pól zależy od konfiguracji, ale typowa płatność przychodząca zawiera:

- **Typ** — określa, skąd pochodzą środki (bank/kasa) i jakie konta można wybierać.
- **Data i czas** — kiedy zarejestrowano wpływ.
- **Numer** — wewnętrzny numer dokumentu.
- **Kwota** — kwota wpływu.
- **Partner** — od kogo pochodzą środki.
- **Konto/kasa partnera** (jeśli używane) — dane [partnera](../masterdata/partners.md).
- **Firma** — organizacja przyjmująca środki.
- **Konto/kasa firmy** — gdzie przyjęto środki (konto bankowe lub kasa).
- **Umowa** — [umowa](../masterdata/contracts.md) z partnerem; pole jest widoczne, gdy partner ma umowy z firmą płatności (zobacz „Umowa w płatności” niżej).
- **Waluta** — wynika z konta firmy lub typu płatności.
- **Konto analityczne** (pozycja przepływów pieniężnych) — konto analityczne dozwolone dla wybranego typu płatności.
- **Notatka** — dowolny komentarz.
- **Odnośnik wewnętrzny** — krótki opis (np. numer dokumentu płatnika). Jeśli **Notatka** lub **Odnośnik wewnętrzny** zawiera numer dokumentu, system **automatycznie dopasowuje** płatność do tego długu (zobacz niżej).

Wbudowane typy płatności obejmują typowe przypadki — płatność klienta (bank/kasa), zwrot od dostawcy (bank/kasa), przelew wewnętrzny oraz saldo początkowe. Typ oznaczony jako **Płatność wewnętrzna** wymaga, aby partnerem była jedna z Twoich własnych firm.

Typ oznaczony jako **Nie jest rozliczeniem z partnerem** jest przeznaczony dla wpływów, które nie są rozliczeniami z partnerami (np. odsetki bankowe). Płatności takiego typu nie są traktowane jako [dług](debt-and-calendar.md): nie wchodzą do długu partnera, nie są dopasowywane do dokumentów i nie są pokazywane przez filtr **„Nierozliczone”**. Flagę ustawia się w karcie typu płatności (zobacz [Ustawienia i katalogi](settings.md)).

### Uwagi dotyczące wyboru kont/kas

Typ płatności może ograniczać dostępne opcje:

- dla niektórych typów dostępne są tylko **konta bankowe**;
- dla innych dostępna jest tylko **kasa**.

Jeśli wybierzesz konto/kasę niezgodną z typem płatności, system może nie pozwolić na zapis dokumentu.

### Umowa w płatności

Jeśli partner ma [umowy](../masterdata/contracts.md) z firmą płatności, w bloku **„Inne informacje”** widoczne jest pole **„Umowa”**. W wielu przypadkach jest ono wypełniane automatycznie:

- nowa płatność zapisana bez umowy otrzymuje umowę partnera z tą firmą, jeśli jest to **jedyna** taka umowa (dla typów oznaczonych jako **Płatność wewnętrzna** umowa nie jest podstawiana);
- płatność utworzona z faktury akcją **„Rejestruj płatność”** otrzymuje umowę faktury;
- jeśli w płatności nie wskazano umowy, akcja **„Rozlicz”** podstawia umowę dokumentu, z którym płatność jest rozliczana.

Jeśli po zmianie partnera lub firmy wybrana umowa już do nich nie pasuje, pole jest czyszczone — wybierz odpowiednią umowę ponownie.

## Dopasowanie płatności i zamykanie długu

Aby płatność przychodząca zmniejszała [dług](debt-and-calendar.md) dla konkretnych dokumentów, musisz **dopasować** ją do tych dokumentów.

W karcie płatności jest sekcja **„Dopasowanie płatności”** z:

- **Rozliczone** — kwoty już powiązane z dokumentami;
- **Dostępne** — dokumenty, które można opłacić tą płatnością (dla płatności przychodzącej są to [faktury](invoices.md) klientów);
- akcją **Rozlicz** — powiązanie kwoty z wybranym dokumentem.

Dopasowanie jest dozwolone tylko między dokumentami **tego samego partnera i firmy**, których dług jest prowadzony **w tej samej walucie**. Waluta długu to waluta [umowy](../masterdata/contracts.md) lub partnera, jeśli jest u nich ustawiona, w przeciwnym razie waluta domyślna (a jeśli przeliczanie długu na nią wyłączono w [ustawieniach](settings.md) — waluta samego dokumentu).

### Jak rozliczyć płatność

1. Otwórz płatność przychodzącą.
2. Przejdź do **„Dopasowanie płatności”**.
3. Na liście **„Dostępne”** wybierz dokument, który chcesz opłacić.
4. Kliknij **„Rozlicz”** (albo po prostu dwuklik na wierszu).
5. Sprawdź, czy w **„Rozliczone”** pojawiła się pozycja z rozliczoną kwotą.

Wskazówka: jeśli pole **Notatka** lub **Odnośnik wewnętrzny** płatności zawiera numer faktury, płatność dopasuje się do tej faktury automatycznie — bez ręcznego kroku. Kwoty, którą w tym samym zapisie wprowadzono dla tej faktury ręcznie, automatyczne dopasowanie nie zmienia.

### Płatność częściowa

Jeśli kwota płatności jest mniejsza niż kwota dokumentu:

- dokument jest opłacony **częściowo**;
- pozostała kwota pozostaje jako **[dług](debt-and-calendar.md)**;
- można ją zamknąć kolejnymi płatnościami.

### Jedna płatność dla wielu dokumentów

Jeśli [partner](../masterdata/partners.md) opłacił jednocześnie kilka dokumentów, dopasuj płatność do kilku pozycji — po jednej na każdy dokument.

### Nadpłata

Jeśli kwota płatności jest większa niż kwota rozliczona, pozostała część pozostaje **nierozliczona** i może zostać zastosowana do późniejszych dokumentów tego samego [partnera](../masterdata/partners.md). (Przedpłaty, które muszą zostać rozliczone z konkretną przyszłą sprzedażą, obsługuje się za pomocą **faktur zaliczkowych**, a nie samej płatności — zobacz [Faktury](invoices.md).)

## Dopasowanie wielu płatności naraz

Gdy trzeba rozliczyć wiele płatności naraz (np. wszystkie płatności z dnia lub miesiąca), wygodniej jest nie otwierać każdej karty, lecz pracować w formularzu **„Dopasowanie płatności przychodzących”**. Aby go otworzyć, na liście **„Płatności przychodzące”** przejdź do zakładki **„Akcje”** i kliknij **„Dopasowanie płatności”**.

Struktura formularza:

- u góry — **„Zakres dat”**: wybór płatności według daty (pusty zakres oznacza wszystkie daty);
- górna tabela zawiera płatności w statusie **„Wykonano”**: data, numer, **„Partner”**, **„Umowa”**, kwota i waluta płatności, **„Opłacono”**, **„Pozostało”** z walutą długu, **„Notatka”** i **„Odnośnik wewnętrzny”**. Filtr **„Nierozliczone”** jest domyślnie włączony i pozostawia płatności z nierozliczoną pozostałością; **„Edytuj”** otwiera kartę płatności;
- na dole po lewej — **„Dostępne”**: dokumenty, z którymi można rozliczyć wybraną płatność, z datą **„Termin płatności”**, kwotą i kwotą pozostałą (**„Pozostało”**); pierwsze są dokumenty z najwcześniejszym terminem płatności;
- na dole po prawej — **„Rozliczone”**: dokumenty, z którymi wybrana płatność jest już rozliczona; kwotę w kolumnie **„Opłacono”** można poprawić ręcznie.

Jak rozliczyć płatności:

1. Wybierz płatność w górnej tabeli.
2. Na liście **„Dostępne”** wybierz dokument i kliknij **„Rozlicz”** (albo dwukrotnie kliknij wiersz) — z dokumentem rozliczana jest jego kwota pozostała, ale nie więcej niż nierozliczona pozostałość płatności.
3. Powtórz dla innych dokumentów i płatności.
4. Kliknij **„Zapisz”**. Dopóki formularz nie został zapisany, wszystkie zmiany można cofnąć przyciskiem **„Anuluj”**.

### Płatność bez partnera

Partnera i umowę płatności można wskazać bezpośrednio w wierszu górnej tabeli. Dopóki partner nie jest wskazany (np. płatnik nie został jeszcze ustalony), lista **„Dostępne”** pokazuje otwarte dokumenty **wszystkich partnerów** firmy płatności w tej samej walucie długu. Akcja **„Rozlicz”** podstawia do takiej płatności partnera i umowę wybranego dokumentu.

### Rozlicz według kwoty

Przycisk **„Rozlicz według kwoty”** rozlicza naraz wszystkie płatności pokazane w górnej tabeli (z uwzględnieniem zakresu dat i filtrów): dla każdej płatności wyszukiwany jest otwarty dokument tego samego partnera, którego kwota pozostała jest **dokładnie równa** nierozliczonej pozostałości płatności.

- Jeśli pasuje kilka dokumentów, wybierany jest dokument z najwcześniejszym terminem płatności (**„Termin płatności”**; gdy termin nie jest ustawiony, zamiast niego brana jest data dokumentu).
- Jeśli kilka płatności jednego partnera ma tę samą kwotę, jedno kliknięcie rozlicza najwcześniejszą z nich; kliknij przycisk ponownie — następna płatność zostanie rozliczona z następnym dokumentem o tej kwocie.
- Płatności bez partnera oraz płatności, dla których nie ma dokumentu o tej samej kwocie, pozostają nierozliczone — rozlicz je ręcznie.

## Powiązanie z płatnością wychodzącą

Jeśli typ płatności ma powiązany typ wychodzący, zaksięgowana płatność przychodząca pokazuje akcję **„Utwórz płatność wychodzącą”** (lub tworzy ją automatycznie, gdy typ ma ustawione **Automatycznie utwórz płatność wychodzącą**). Obsługuje to przelewy wewnętrzne między Twoimi własnymi kontami — przychodzący „wpływ przelewu” w parze z wychodzącym „wypływem przelewu”. Płatność wychodząca otrzymuje datę płatności przychodzącej; utworzona automatycznie przejmuje także jej późniejsze zmiany.

## Wyszukiwanie płatności „nierozliczonych”

Lista płatności przychodzących ma filtr **„Nierozliczone”** — pomaga szybko znaleźć płatności, które nie są jeszcze powiązane z dokumentami i dlatego nie zamykają kwoty pozostałej żadnego konkretnego dokumentu. (Taka płatność i tak wpływa na ogólne saldo partnera.) Płatności typów oznaczonych jako **Nie jest rozliczeniem z partnerem** nie są pokazywane przez ten filtr, podobnie jak płatności w statusach **„Projekt”** i **„Anulowano”**: filtr pokazuje tylko płatności w statusie **„Wykonano”**.

Znalezione płatności wygodnie jest rozliczać w formularzu dopasowania wielu płatności (zobacz sekcję „Dopasowanie wielu płatności naraz” powyżej).

## Drukowanie

Predefiniowany dokument wydruku nosi tytuł **„Płatność przychodząca”**; drukowanie korzysta z **Szablonów płatności przychodzącej** skonfigurowanych dla typu płatności.

Płatności od klientów są drukowane według standardowego szablonu **Payment receipt**: otrzymana kwota i dokumenty, z którymi płatność została dopasowana.

Zobacz: [Raporty i drukowanie](reports-and-printing.md).

## Typowe sytuacje i rozwiązania

### Płatność jest wprowadzona, ale dług nie zmalał

Sprawdź:

1. Czy wykonano **dopasowanie płatności** z dokumentami.
2. Czy wybrano właściwego partnera i firmę.
3. Czy dokument jest w statusie Anulowano (jeśli anulowanie jest używane w Twojej konfiguracji).
4. Czy typ płatności nie jest oznaczony jako **Nie jest rozliczeniem z partnerem** — takie płatności nie uczestniczą w długu.
5. Czy waluta długu płatności i dokumentu jest ta sama — dokumenty w innej walucie nie są pokazywane na liście **„Dostępne”**.

### Nie można wybrać konta/kasy

Najczęstsza przyczyna to niezgodność pomiędzy **typem** płatności a rodzajem konta/kasy. Spróbuj:

- zmienić **typ** płatności;
- wybrać inne konto/kasę firmy.

### Nie widzę przycisku „Rejestruj płatność” na fakturze

Zwykle wynika to z jednej z przyczyn:

- [faktura](invoices.md) nie została ustawiona w status **„Do zapłaty”**;
- dla typu faktury nie skonfigurowano odpowiedniego typu płatności przychodzącej;
- dla faktury nie ma pozostałej kwoty do zapłaty (jest już opłacona albo kwota do zapłaty wynosi zero).