# Określenie sekwencji działań obiektów i cykli życiowych

Określenie sekwencji przeprowadziłem na podstawie [Symfonii C++ standard Jerzego Grębosza](https://www.ifj.edu.pl/private/grebosz/symfonia_c++_std_p.html), *rozdział 28. Projektowanie programów orientowanych obiektowo*.

> Jest to usystematyzowanie naszej wiedzy o obiektach. Praca tutaj przypomina trochę reżyserowanie spektaklu: najpierw wchodzisz *ty* i robisz *to* ...

## Rozpoczęcie programu doświadczeń

Na początek [sterownik doświadczeniem](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Do%C5%9Bwiadczenie) określa rozmiar grafu ważonego, w tym ilość wierzchołków lewego podgrafu i ilość wierzchołków prawego podgrafu oraz określa dopuszczalny zakres wag krawędzi grafu. Jeśli graf ma być odczytany z pliku, ustala ścieżkę do pliku zawierającego graf w podanym formacie. Ustala także rodziaj algorytmu schładzania, jaki będzie zastosowany. 

Wielkości te przesyła do [rozwiązanego grafu ważonego](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Rozwi%C4%85zany-graf-wa%C5%BCony), który tworzy kompletną listę krawędzi między każdym z wierzchołków w podgrafie lewym i każdym wierzchołkiem w podgrafie prawym, a także dobiera losowe wartości wag wszystkich krawędzi. Tworzy również losowe rozwiązanie problemu przydziału. Efektem działania generatora grafów jest [graf ważony](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Graf-wa%C5%BCony) z rozwiązanym problemem przydziału.

## N-te doświadczenie

Sterownik doświadczeniem ustala ― 
* rodzaj algorytmu schładzania,
* zakres temperatury wyżarzania,
* schemat schładzania.

[Rozwiązany graf ważony](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Rozwi%C4%85zany-graf-wa%C5%BCony) udostępnia utworzone rozwiązanie problemu przydziału i strukturę grafu ważonego do symulatora wyżarzania. Sterownik doświadczenia przesyła parametry doświadczenia potrzebne do zbadania efektywności algorytmu symulowanego wyżarzania i obliczenia jego złożoności obliczeniowej do analizatora wyników.

### Wykonanie algorytmu symulowanego wyżarzania

[Symulator wyżarzania](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Sumulator-wy%C5%BCarzania) odbiera parametry doświadczenia od sterownika doświadczeniem. Tworzy również lokalną kopię grafu ważonego na potrzeby algorytmu. 

Symulator szuka optymalnego rozwiązania problemu przydziału w grafie ważonym metodą symulowanego wyżarzania. Przechowuje czas rozwiązywania problemu, ilość użytej pamięci, ilość iteracji .... 

Obliczone rozwiązanie problemu oraz dane o efektywności algorytmu sterownik doświadczeniem przekazuje do [analizatora wyników](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Analizator-wynik%C3%B3w).

## Analiza wyników

Analizator wyników na podstawie zgromadzonych z N doświadczeń danych ―
* oblicza złożoność obliczeniową algorytmu symulowanego wyżarzania, 
* bada efektywność algorytmu w znajdowaniu optimum dla różnych zakresów parametru wyżarzania,
* dokonuje porównania różnych algorytmów schładzania
* zapamiętuje rozwiązania uzyskane z algorytmu symulowanego wyżarzania,
* zapamiętuje wyniki działania algorytmu symulowanego wyżarzania

Efekt analizy analizator wyników przekazuje do [wizualizatora wyników](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Wizualizator-wynik%C3%B3w), który ―
* przedstawia graficznie proces dochodzenia algorytmu do rozwiązania,
* tworzy wykresy złożoności obliczeniowej algorytmu w zależności od jego parametrów.

## Zakończenie programu doświadczeń

Zamknięcie wszystkich aktywnych okien graficznych, usunięcie wszystkich zadeklarowanych obiektów i zwolnienie pamięci.