# Pierwsza propozycja do przeglądnięcia
1. Szukamy czy jest odpowiedni komponent MaterialUI spełniający nasze zadanie
  * a) Jest
    -> Sprawdzamy/Próbujemy czy da się go przestylować na naszą wersję
    * a) Da się -> koniec
    * b) Nie da się -> pkt 1b
  * b) Nie ma
    -> Tworzymy osobny komponent (coś w stylu material ui) nie zawierający żadnej logiki biznesowej (reużywalny), którego style customowe zapisujemy w pliku scss w tym samym folderze co komponent, a style wspólne piszemy w pliku stylów wspólnych, który importujemy i używamy w naszym pliku styli komponentu