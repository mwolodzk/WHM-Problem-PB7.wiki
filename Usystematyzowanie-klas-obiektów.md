# Usystematyzowanie klas obiektów

Ustalenia przeprowadziłem na podstawie [Symfonii C++ standard Jerzego Grębosza](https://www.ifj.edu.pl/private/grebosz/symfonia_c++_std_p.html), *rozdział 28. Projektowanie programów orientowanych obiektowo.*

## Ustalenie hierarchii

> Na tym etapie projektowania należy mieć wyostrzoną uwagę na wszelkie podobieństwa zachowań między klasami.
> Ewentualne powiązanie klas w związki dziedziczenia sprawdza się bardzo łatwo. Wystarczy wypowiedzieć głośno zdanie
> ,,Obiekt klasy A jest szczególnym rodzajem obiektu klasy B''

* Obiekt rozwiązany graf ważony jest szczególnym rodzajem obiektu klasy graf ważony,

## Mieszczenie (zawieranie) w sobie obiektów innych klas

> Związek klas polegający na mieszczeniu w sobie obiektu innej klasy łatwo sprawdzamy wygłaszając stwierdzenie ― 
> ,,Obiekt klasy A składa się między innymi z obiektu klasy B.''
> Jeśli zdanie zabrzmi sensownie, to obiekt klasy B jest składnikiem klasy A.

* Analizator wyników składa się między innymi z wizualizatora wyników,
* Graf ważony składa się między innymi z wierzchołków i krawędzi,