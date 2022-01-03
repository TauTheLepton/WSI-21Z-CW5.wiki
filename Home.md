# Polecenie

Ćw 5. (8 pkt), data oddania: do 03.01.2022 - Sztuczne sieci neuronowe

Zaimplementować sztuczną sieć neuronową z warstwą ukrytą.

Implementacja powinna być elastyczna na tyle, żeby można było zdefiniować liczbę neuronów wejściowych, ukrytych i wyjściowych.

Wykorzystać sigmoidalną funkcję aktywacji i do trenowania użyć wstecznej propagacji błędu z użyciem metody stochastycznego najszybszego spadku.

Sieć nauczyć rozpoznawać jakość wina jak w ćwiczeniu 4. i porównać wyniki z otrzymanymi poprzednio.

Na wykresie pokazać jak zmieniał się błąd uczonej sieci w kolejnych epokach.

Poeksperymentować ze współczynnikiem uczenia oraz liczbą epok.

# Eksperymenty

Eksperymenty przeprowadziliśmy dla zbioru win czerwonych znajdującego się w pliku `winequality-red.csv` jak i zbioru danych *iris* z biblioteki *sklearn*.

Jakość modelu sprawdziliśmy podziałem na zbiór treningowy i testowy w proporcjach odpowiednio 60/40.

W obu eksperymentach stworzyliśmy sieć neuronową o 5 neuronach w warstwie ukrytej i jednym neuronie w warstwie wyjściowej.
Sieć uczyliśmy na przestrzeni 1000 epok ze współczynnikiem uczenia równym 0.7

Dla danych win czerwonych uzyskaliśmy skuteczność na poziomie ~31% i średni błąd na poziomie ~1.068

Wykres błędu w kolejnych epokach został przedstawiony poniżej.

![wykres błedu](https://media.discordapp.net/attachments/899315140661481532/927607033430155374/Figure_1.png)

Dla danych *iris* uzyskaliśmy skuteczność na poziomie ~83% i średni błąd na poziomie ~0.068 

Wykres błędu w kolejnych epokach został przedstawiony poniżej.

![wykres błedu](https://media.discordapp.net/attachments/899315140661481532/927607051507621898/Figure_2.png)

# Wnioski

Sieć neuronowa działa całkiem dobrze.
Jej skuteczność jest wyższa niż losowa (~14% dla win i ~33% dla *iris*).
Dla zbioru *iris* działa on bardzo dobrze, średni błąd jest bardzo mały.
Dla zbioru win sieć działa już zdecydowanie gorzej, średni błąd przekroczył wartość 1.
Podejrzewamy, że jest to spowodowane gorszym dopasowaniem danych do tego rodzaju algorytmu. 