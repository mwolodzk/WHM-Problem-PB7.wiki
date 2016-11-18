# Określenie sekwencji działań obiektów i cykli życiowych

Określenie sekwencji przeprowadziłem na podstawie [Symfonii C++ standard Jerzego Grębosza](https://www.ifj.edu.pl/private/grebosz/symfonia_c++_std_p.html), *rozdział 28. Projektowanie programów orientowanych obiektowo.

> Jest to usystematyzowanie naszej wiedzy o obiektach. Praca tutaj przypomina trochę reżyserowanie spektaklu: najpierw wchodzisz *ty* i robisz *to* ...

## Rozpoczęcie programu doświadczeń

Na początek sterownik doświadczenia określa rozmiar grafu ważonego, w tym ilość wierzchołków lewego podgrafu i ilość wierzchołków prawego podgrafu oraz określa dopuszczalny zakres wag krawędzi grafu. Ustala także rodziaj algorytmu schładzania, jaki będzie zastosowany 

Wielkości te przesyła do generatora grafów, który tworzy kompletną listę krawędzi między każdym z wierzchołków w podgrafie lewym i każdym wierzchołkiem w podgrafie prawym, a także dobiera losowe wartości wag wszystkich krawędzi. Efektem działania generatora grafów jest [graf ważony](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Graf-wa%C5%BCony).

## N-te doświadczenie

Sterownik doświadczeniem ustala ― 
* rodzaj algorytmu schładzania,
* zakres temperatury wyżarzania,
* schemat schładzania.

Generator grafu przesyła utworzony graf ważony do symulatora wyżarzania. Sterownik doświadczenia przesyła parametry doświadczenia potrzebne do zbadania efektywności algorytmu symulowanego wyżarzania i obliczenia jego złożoności obliczeniowej do analizatora wyników.

### Wykonanie algorytmu symulowanego wyżarzania

Symulator wyżarzania odbiera parametry doświadczenia od sterownika doświadczeniem. Tworzy również lokalną kopię grafu ważonego na potrzeby algorytmu. 

Symulator szuka optymalnego rozwiązania problemu przydziału w grafie ważonym metodą symulowanego wyżarzania. Przechowuje czas rozwiązywania problemu, ilość użytej pamięci, ilość iteracji .... 

Obliczone rozwiązanie problemu oraz dane o efektywności algorytmu sterownik doświadczeniem przekazuje do [analizatora wyników](https://github.com/mwolodzk/WHM-Problem-PB7/wiki/Analizator-wynik%C3%B3w).