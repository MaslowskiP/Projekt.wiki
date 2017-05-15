# Baza danych

Baza danych składa się tylko z jednej tabeli `COMICS`. Jej pola to: <br>`id` - nr produktu<br>`name` - nazwa produktu<br>`code` - kod produktu<br>`status` - status produktu.<BR><BR>

![](http://wizard.uek.krakow.pl/~s181008/tabela.jpg)<BR>

Produkt może przyjmować 4 statusy:<br>
0 - produkt nie został znaleziony<BR>
1 - produkt znaleziony<BR>
2 - ostatnia sztuka produktu została znaleziona<br>
3 - produkt został znaleziony ale jest uszkodzony

***
# Główne funkcje aplikacji

## cofnij()

Funkcja odpowiedzialna za przywracanie wcześniej przypadkowo "zdjętego" produktu. Wartość przechowywana w zmiennej `ostatniNumer` jest numerem id z bazy produktu który został ostatnio zmieniony. Funkcja wykonuje zapytanie do bazy danych aby wydobyć informacje o tym produkcie (nazwa oraz kod produktu). Następnie wykonywane jest zapytanie aktualizujące bazę danych.

## raport()

Funkcja odpowiedzialna jest za wygenerowanie raportu oraz następnie wysłanie go mailem na wcześniej zdefiniowany adres. Na początku funkcja pobiera aktualną datę. Następnie wykonuje zapytania do bazy danych służące wyciągnięciu wszystkich produktów. Gdy to zostanie zrobione dane te są odpowiednio formatowane i przypisywane do jednej zmiennej `gotowyEmail`.

## kasuj(numer, wiadomosc)

Funkcja usuwa z listy komiks który został znaleziony. Zmienna `numer` oznacza id produktu z bazy danych. Zmienna `wiadomosc` służy do przekazania statusu. Statusy produktów objaśnione są przy opisie bazy danych.

## usun(id)

Funkcja usuwa z listy znaleziony komiks. Zmienna `id` oznacza id produktu z bazy danych

## pobierzListe()

Funkcja w pierwszej kolejności opróżnia bazę danych. Następnie zaczytuje najnowszą listę produktów z zewnętrznego źródła `lista`. Dane są w formacie `Nazwa_produktu;kod_produktu`. Są one odpowiednio formatowane a następnie używane do wywołania funkcji `dodaj(nazwa, kod, num)` oraz do dodania produktów do bazy danych.

## dodaj(nazwa, kod, num)

Funkcja dodaje komiksy na listę. Jej parametry to odpowiednio nazwa produktu, jego kod oraz id z bazy danych. Funkcja wywoływana przez funkcje pobierzListe(). Zmienna `link` przechowuje adres strony zawierającej obrazki produktów. 