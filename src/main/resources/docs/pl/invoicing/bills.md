---
title: Faktury zakupu
---

## Gdzie znaleźć

Otwórz **„Fakturowanie” → „Operacje” → „Faktury zakupu”**.

Dla kompaktowego wprowadzania z telefonu lub tabletu zobacz [Mobilne faktury zakupu](mobile-bills.md).

## Przeznaczenie

Faktura zakupu służy do:

- rejestrowania przyjęcia towarów/usług od dostawcy;
- obliczania [podatku](taxes.md) i sumy dokumentu;
- kontroli płatności do dostawcy oraz [długu](debt-and-calendar.md).

Jeśli w Twojej organizacji faktury zakupu są pobierane z **Krajowego Systemu e‑Faktur (KSeF)**, zobacz: [KSeF — faktury ustrukturyzowane](ksef/ksef.md).

Faktura zakupu może być używana jako:

- **podstawa do planowania [płatności wychodzących](outgoing-payments.md)** (jeśli używany jest [kalendarz płatności](debt-and-calendar.md));
- **punkt kontrolny [długu](debt-and-calendar.md)** dostawcy (jeśli rozliczanie długu jest prowadzone na podstawie faktur zakupu).

## Lista faktur zakupu

Lista pokazuje między innymi:

- **Numer** i **Datę**;
- **Datę dostawy** oraz **Termin płatności**;
- **Dostawcę** i **Typ** faktury zakupu;
- **Firmę** i **Warunki płatności**;
- **Konto dostawcy** / **Konto firmowe** (konta używane do rozliczeń);
- **Kod wewnętrzny dostawcy** (kod dokumentu u dostawcy);
- **Walutę**;
- **Opłacono** — kwotę już pokrytą dopasowanymi płatnościami;
- **Notatkę**.

Lista ma także gotowe grupy filtrów **Nieopłacone** / **Opłacone** / **Częściowo opłacone**, aby szybko wyszukiwać dokumenty według stanu rozliczenia; wszystkie trzy pokazują tylko zatwierdzone dokumenty, bez dokumentów w statusach Projekt i Anulowano.

## Karta faktury zakupu

### Pola główne

W nagłówku faktury zakupu zwykle uzupełnia się:

- **Typ** — [typ faktury zakupu](settings.md); ustawia wartości domyślne (numerator, domyślnego dostawcę, walutę, typ płatności, czy cena zawiera podatki);
- **Datę**, **Numer**;
- **Datę dostawy** oraz **Datę realizacji** (jeśli używana);
- **Dostawcę** — [partnera](../masterdata/partners.md) będącego dostawcą;
- **Umowa** (jeśli używana);
- **Konto dostawcy** / **Konto firmowe** — konta rozliczeniowe. Konto dostawcy musi należeć do wybranego dostawcy, a konto firmy — do firmy;
- **Warunki płatności** (jeśli używane);
- **Walutę** — domyślnie z typu faktury zakupu; kurs zasila kwotę bazową w walucie;
- **Kod wewnętrzny dostawcy** — własny kod dokumentu u dostawcy, przydatny do wyszukiwania;
- **Nasz przedstawiciel** — domyślnie bieżący użytkownik;
- **Notatkę** oraz pole sformatowanego tekstu **Szczegóły**.

Karta ma także zakładki **Komentarze** i **Pliki** (`Plik faktury zakupu`) do dołączania dokumentu źródłowego i omawiania go.

#### Warunki płatności

**Warunki płatności** niosą liczbę **Dni**; po ich wybraniu system oblicza datę **Termin płatności** (`data + dni`) i zapisuje ją w dokumencie. Zapisana data następnie:

- zasila **kalendarz płatności**;
- określa, czy dokument jest **przeterminowany**.

Zobacz: [Ustawienia i katalogi](settings.md), [Dług i kalendarz płatności](debt-and-calendar.md).

### Linie

Linie zwykle zawierają:

- [towar](../masterdata/items.md)/usługę;
- ilość i cenę;
- **Kwotę** — bazę linii (`ilość × cena`); gdy typ faktury zakupu ma ustawione **Cena zawiera podatki**, kwota ta jest brutto;
- **Podatki** — [podatek](taxes.md) zastosowany do linii;
- opcjonalne kolumny **Indeks**, **Kod kreskowy** i **Kategoria**.

Jeśli podatki są skonfigurowane, podatek jest podstawiany automatycznie z karty towaru/usługi (jego podatki **zakupowe**) albo z typu dokumentu. Zobacz [Podatki](taxes.md).

Gdy dostawca posługuje się inną [jednostką miary](../masterdata/items.md) niż jednostka bazowa towaru, pojawiają się dodatkowe kolumny **jednostka dostawcy / ilość dostawcy / cena dostawcy**, aby można było wprowadzać dokument w jednostkach dostawcy.

Jeśli używane jest śledzenie **partii (lotów)**, każda linia może nieść ilości partii, a pole **kodu kreskowego** pozwala dodawać linie przez skanowanie.

Jeśli w typie faktury zakupu jest ustawiony **domyślny towar**, jest on automatycznie podstawiany do nowej linii, gdy towar nie został jeszcze wskazany (analogicznie do tego, jak **domyślny dostawca** jest podstawiany do nagłówka faktury zakupu). Przyspiesza to wprowadzanie dla typów, w których zwykle używany jest ten sam towar/usługa.

### Import z pliku z użyciem OpenAI

Jeśli dla wybranego typu faktury zakupu skonfigurowano opis rozpoznawania, na karcie dokumentu pojawia się działanie importu z pliku z użyciem OpenAI.

#### Co trzeba przygotować

- uzupełnić klucz API OpenAI i w razie potrzeby utworzyć konfiguracje GPT dla modelu, rozumowania i dodatkowego promptu;
- skonfigurować opis rozpoznawania w typie faktury zakupu;
- wcześniej sprawdzić dane dostawców, towarów i usług, walut oraz podatków.

Szczegóły przygotowania: [Ustawienia i katalogi](settings.md).

#### Jak używać

1. Otwórz fakturę zakupu dostępną do edycji.
2. Upewnij się, że bieżące zmiany w dokumencie są poprawne. Przed importem system próbuje zapisać dokument i jeśli walidacja się nie powiedzie, import nie rozpocznie się.
3. Uruchom import i wskaż plik z dokumentem od dostawcy. Jeśli skonfigurowano kilka konfiguracji GPT, wybierz tę, której chcesz użyć. Standardowy scenariusz zakłada jeden dokument w jednym pliku.
4. Po uzupełnieniu sprawdź nagłówek i linie faktury zakupu, a w razie potrzeby popraw wynik ręcznie.

#### Co zwykle jest uzupełniane

Z pliku system próbuje określić:

- w nagłówku: numer, datę, datę dostawy, termin płatności, dostawcę i walutę;
- w liniach: opis, towar/usługę, ilość, cenę, kwotę netto i podatki.

#### Ograniczenia i cechy działania

- Nowe dane słownikowe nie są tworzone automatycznie. OpenAI dopasowuje wartości wyłącznie do danych, które już istnieją w systemie.
- Przy dopasowaniu towarów i usług wykorzystywane są kod, nazwa, indeks i kod kreskowy. Przy dopasowaniu dostawcy wykorzystywane są kod, nazwa i adres.
- Jeśli wartości nie uda się rozpoznać albo dopasować, odpowiednie pole może pozostać puste.
- Przy imporcie do już uzupełnionej faktury zakupu nagłówek jest nadpisywany danymi z pliku, a nowe linie są dodawane do istniejących. Ponowny import wygodniej wykonywać do nowej faktury zakupu albo po ręcznym usunięciu linii.
- Jeśli dla typu faktury zakupu nie uzupełniono opisu rozpoznawania, działanie importu nie jest pokazywane.
- Jeśli nie uzupełniono klucza API OpenAI albo zewnętrzne żądanie zakończyło się błędem, system pokaże komunikat i nie wykona importu.

### Statusy

Faktura zakupu przechodzi przez statusy:

- **„Projekt”**;
- **„Do zapłaty”**;
- **„Opłacono”**;
- **„Anulowano”**.

Statusy wpływają na możliwość edycji oraz dostępność wydruków. Wewnętrznie są to kumulacyjne flagi, a nie jedno pole, więc pokazywany status to „najwyższy” osiągnięty.

- w statusie **„Projekt”** można swobodnie zmieniać nagłówek i linie. Akcja **„Oznacz jako Do zrobienia”** (widoczna tylko w statusie Projekt) przenosi fakturę zakupu do statusu **„Do zapłaty”**;
- w statusie **„Do zapłaty”** dokument jest potwierdzony do dalszych działań (rejestracja płatności, drukowanie, korekty). Przełącznik **„Opłacono”** w grupie statusów go zamyka;
- w statusie **„Opłacono”** faktura zakupu jest uznawana za rozliczoną. Status ten jest także **ustawiany automatycznie**, gdy dopasowane płatności w pełni pokryją fakturę zakupu;
- **„Anuluj”** wyłącza fakturę zakupu z rozliczeń i długu. Anulowanie jest dostępne w każdym statusie z wyjątkiem Projekt/Anulowano.

Możesz również bezpośrednio przełączać te flagi przyciskami w grupie statusów oraz zablokować dokument przed edycją ręcznym przełącznikiem blokady na karcie.

Akcja **„Kopiuj”** tworzy nową fakturę zakupu w stanie „Projekt” z tym samym dostawcą i firmą (wraz z ich kontami), umową, typem, notatką i liniami (daty i kod wewnętrzny dostawcy nie są kopiowane).

Faktury zakupu można także tworzyć programowo przez punkt końcowy importu HTTP JSON (`importBill`), niezależnie od opisanego wyżej importu z pliku/GPT.

### Płatność i dług

Faktura zakupu może być powiązana z [płatnościami wychodzącymi](outgoing-payments.md). Na podstawie dopasowanych płatności system oblicza:

- opłacono;
- dług.

Karta zawiera blok **Dopasowanie płatności** z dwiema podlistami — płatności **Rozliczone** oraz **Dostępne**. Dwuklik na dostępnej płatności (lub akcja **„Rozlicz”**) rozlicza ją z fakturą zakupu; rozliczona kwota zmniejsza pozostały dług, a gdy faktura zostanie w pełni pokryta, jej status automatycznie zmienia się na **„Opłacono”**. Dopasowanie jest możliwe tylko między dokumentami tego samego partnera i firmy, których dług jest prowadzony w tej samej walucie.

#### Szybka płatność z dokumentu

W niektórych konfiguracjach można utworzyć płatność wychodzącą bezpośrednio z faktury zakupu.

Typowy przebieg:

1. Ustaw dokument w status **„Do zapłaty”**.
2. Kliknij **„Rejestruj płatność”**.
3. Sprawdź utworzoną kartę **[płatności wychodzącej](outgoing-payments.md)** i zapisz ją.

System zwykle:

- podstawia partnera, firmę, konta/kasy oraz typ płatności (w zależności od ustawień);
- ustawia kwotę równą bieżącej pozostałej kwocie do zapłaty;
- od razu wykonuje **dopasowanie płatności** z tą fakturą zakupu, dzięki czemu dług maleje.

Zobacz: [Płatności wychodzące](outgoing-payments.md).

#### Płatność częściowa

Jeśli płatność nie pokrywa w pełni faktury zakupu:

- **Opłacono** zwiększa się o dopasowaną kwotę;
- **Dług** pozostaje dodatni do czasu pełnego rozliczenia.

#### Nadpłata / zaliczka

Jeśli przelana kwota jest większa niż kwota faktury zakupu, zachowanie zależy od reguł dopasowania:

- nadpłata może pozostać jako **niedopasowana** część płatności;
- albo zostać potraktowana jako **zaliczka** dla [partnera](../masterdata/partners.md)/[kontraktu](../masterdata/contracts.md).

Zobacz: [Płatności](payments.md).

Zobacz także: [Dług i kalendarz płatności](debt-and-calendar.md).

## Import i eksport w Excelu

Faktury zakupu można wyeksportować do Excela i zaimportować z niego: aby przenieść dokumenty do innej bazy, pobrać je z innego programu albo poprawić wiele naraz. Akcje **„Import faktur zakupu”** i **„Eksport faktur zakupu”** znajdują się na formularzu migracji danych (**„Administracja” → „Aplikacja” → „Migracja”**).

Do eksportu wybierz obok **„Zakres dat”**: bez niego akcja jest niedostępna. Eksportowane są linie wszystkich faktur zakupu z datą w tym przedziale, łącznie z obiema datami granicznymi, w dowolnym statusie. Faktury zakupu bez linii nie trafiają do pliku.

Jeden wiersz pliku to jedna linia faktury zakupu, a pola nagłówka powtarzają się w każdym wierszu dokumentu:

| Kolumna | Zawartość |
| --- | --- |
| **TypeID** | Kod [typu faktury zakupu](settings.md). Wymagane. |
| **Number** | Numer. Wymagane. |
| **Date** | Data. Wymagane. |
| **DeliveryDate** | Data dostawy. |
| **DueDate** | Termin płatności. Jeśli pusty, jest obliczany z warunków płatności faktury zakupu; nowa otrzymuje je od dostawcy. |
| **Status** | `draft` — „Projekt”, `ready` — „Do zapłaty”, `done` — „Opłacono”, `canceled` — „Anulowano”. Pusta komórka oznacza „Do zapłaty”. |
| **VendorID** | Kod [dostawcy](../masterdata/partners.md). |
| **VendorReference** | Kod wewnętrzny dostawcy. |
| **ContractID** | Kod [umowy](../masterdata/contracts.md). |
| **CompanyID** | Kod firmy. Jeśli pusty, nowa faktura zakupu otrzymuje firmę domyślną, a istniejąca zachowuje swoją. |
| **CurrencyID** | Kod [waluty](../masterdata/currencies.md). Jeśli pusty, nowa faktura zakupu otrzymuje walutę swojego typu (jeśli jej nie ma, obowiązuje waluta domyślna), a istniejąca zachowuje swoją. |
| **TaxIncluded** | `TRUE`, jeśli cena zawiera podatki. |
| **Note** | Notatka. |
| **ItemID** | Kod [towaru lub usługi](../masterdata/items.md). Wymagane. |
| **Description** | Opis linii. |
| **Quantity**, **Price** | Ilość i cena. |
| **Amount** | Kwota linii. Jeśli pusta, to ilość × cena. |
| **Taxes** | Nazwy [podatków](taxes.md) rozdzielone przecinkiem i spacją. Jeśli puste, linia jest bez podatków. |
| **TaxAmount** | Kwota podatków linii. Jeśli pusta, jest obliczana. |

Import znajduje kolumny po nazwach w pierwszym wierszu: ich kolejność nie ma znaczenia, ale w pliku muszą być wszystkie. Za wzór wygodnie wziąć wyeksportowany plik.

Jak działa import:

- fakturę zakupu określają typ, dostawca i numer. Data nie ma znaczenia, więc numer powtórzony przez dostawcę w następnym roku oznacza tę samą fakturę zakupu. Nagłówek pochodzi z jej pierwszego wiersza;
- nowa faktura zakupu jest tworzona, a istniejąca staje się taka jak w pliku: linie są dopasowywane po towarze (**ItemID**), więc nie powtarzaj towaru w jednej fakturze zakupu. Brakujące linie są dodawane na końcu, zbędne usuwane, a pusta komórka czyści pole, oprócz firmy i waluty. Przyjęcia i rozliczone płatności pozostają powiązane z dokumentem;
- status z pliku otrzymuje tylko projekt, pozostałe faktury zakupu można tylko anulować (`canceled`). To, czy faktura zakupu jest opłacona, zależy jak zwykle od płatności: jeśli kwota opłaconej wzrosła, znów jest nieopłacona;
- nieznany kod, niewypełnione wymagane pole, towar powtórzony w jednej fakturze zakupu lub naruszona kontrola (na przykład umowa innego partnera) anulują cały import. Przyczynę podaje komunikat.

Import nie zmienia pól karty, których nie ma w tabeli: w nowej fakturze zakupu konta i warunki płatności są uzupełniane domyślnie, jak przy ręcznym wprowadzaniu, a lokalizacja pozostaje pusta. Przyjęcia, płatności, pliki i komentarze nie są przenoszone, więc opłacona faktura zakupu w innej bazie pozostaje nieopłacona, dopóki nie ma tam płatności. Jeśli typ automatycznie tworzy przyjęcie, importuj takie faktury jako projekty (`draft`): przyjęcie wymaga lokalizacji, więc ustaw ją na karcie i przenieś dokument do statusu **„Do zapłaty”**.

Tym samym importem wczytuje się długi początkowe. Każdy nieopłacony dokument wymaga jednego wiersza: usługi (utwórz ją wcześniej, na przykład „Dług początkowy”) i kwoty pozostałej do zapłaty w kolumnie **Amount**, bez podatków. Dług wobec dostawcy to faktura zakupu, dług klienta to [faktura](invoices.md#import-i-eksport-w-excelu); faktury trafiają też do raportów sprzedaży z ich datą.

## Drukowanie

Jeśli w Twojej konfiguracji są włączone wydruki, fakturę zakupu można wydrukować z karty dokumentu. Predefiniowany układ nosi tytuł **„Faktura”**, a każdy typ faktury zakupu ma własną listę **Szablonów faktury zakupu**.

Dostępność wydruku najczęściej zależy od:

- statusu (np. drukowanie jest dostępne od „Do zapłaty”);
- obecności co najmniej jednego włączonego szablonu wydruku dla danego typu faktury zakupu.

[Noty uznaniowe](refunds-and-corrections.md#noty-uznaniowe-faktury-zakupu-zwrotu) są drukowane według standardowego szablonu **Credit note**, który wskazuje też fakturę pierwotną.

Zobacz: [Raporty i drukowanie](reports-and-printing.md), [Ustawienia i katalogi](settings.md).
