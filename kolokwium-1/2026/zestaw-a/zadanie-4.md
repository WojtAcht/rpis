---
tytul: "Kto sprawdza kolokwia? Mecz szachowy do pierwszej wygranej"
punkty: 25
rozdzialy: [rv/real/well-known, rv/real/moments]
---

Dwóch doktorantów (Wojciech i Hubert) rozgrywa mecz szachowy o to, kto sprawdzi $100$ kolokwiów. Mecz kończy się w chwili, gdy któryś z nich po raz pierwszy wygra partię. Każdą partię, niezależnie od poprzednich, Wojciech wygrywa z prawdopodobieństwem $0.4$, Hubert z prawdopodobieństwem $0.3$, a z prawdopodobieństwem $0.3$ partia kończy się remisem. Niech $N$ oznacza liczbę partii rozegranych w meczu.

a)  (5 pkt) Wyznacz rozkład zmiennej losowej $N$ (nazwa rozkładu, parametr, funkcja prawdopodobieństwa).


b)  (5 pkt) Oblicz prawdopodobieństwo, że mecz wygra Wojciech.

c)  (15 pkt) Wyznacz z definicji funkcję tworzącą momenty $M_N(t)$ zmiennej $N$ i podaj, dla jakich $t$ jest ona określona. Korzystając z $M_N$, oblicz $E(N)$.

## Rozwiązanie

### a) (5 pkt)

Partia jest rozstrzygnięta (ktoś wygrywa) z prawdopodobieństwem $\theta = 0.4 + 0.3 = 0.7$, niezależnie od pozostałych partii. $N$ to czas oczekiwania na pierwszy „sukces” (partię rozstrzygniętą) w schemacie Bernoulliego, więc
$$N \sim Geom(0.7), \qquad P(N = k) = 0.3^{\,k-1} \cdot 0.7, \quad k = 1, 2, \dots$$

### b) (5 pkt)

Wojciech wygrywa mecz w $k$-tej partii, gdy pierwsze $k - 1$ partii to remisy, a $k$-tą wygrywa Wojciech. Zdarzenia te dla różnych $k$ wykluczają się, więc sumujemy ich prawdopodobieństwa:
$$P(\text{mecz wygra Wojciech}) = \underbrace{0.4}_{\text{wygrana w 1. partii}} + \underbrace{0.3 \cdot 0.4}_{\text{remis, wygrana w 2.}} + \underbrace{0.3^2 \cdot 0.4}_{\text{2 remisy, wygrana w 3.}} + \ldots = \sum_{k=1}^{\infty} 0.3^{\,k-1} \cdot 0.4.$$
To szereg geometryczny o pierwszym wyrazie $0.4$ i ilorazie $0.3$, więc
$$P(\text{mecz wygra Wojciech}) = \frac{0.4}{1 - 0.3} = \frac{4}{7}.$$

### c) (15 pkt)

Z definicji, dla rozkładu dyskretnego:
$$M_N(t) = E\left(e^{tN}\right) = \sum_{k=1}^{\infty} e^{tk} \cdot 0.3^{\,k-1} \cdot 0.7 = 0.7\,e^t \sum_{k=1}^{\infty} \left(0.3\,e^t\right)^{k-1}.$$
Jest to szereg geometryczny o ilorazie $0.3\,e^t$, zbieżny wtedy i tylko wtedy, gdy $0.3\,e^t < 1$, czyli dla $t < \ln\frac{10}{3}$. Wtedy
$$M_N(t) = \frac{0.7\,e^t}{1 - 0.3\,e^t}, \qquad t < \ln\frac{10}{3}.$$
Różniczkujemy:
$$M_N'(t) = \frac{0.7\,e^t\left(1 - 0.3\,e^t\right) + 0.7\,e^t \cdot 0.3\,e^t}{\left(1 - 0.3\,e^t\right)^2} = \frac{0.7\,e^t}{\left(1 - 0.3\,e^t\right)^2},$$
$$E(N) = M_N'(0) = \frac{0.7}{0.49} = \frac{10}{7},$$
zgodnie ze wzorem $E(N) = 1/\theta$ dla rozkładu geometrycznego.

Źródło: D. Bertsekas, J. Tsitsiklis, *Introduction to Probability* (MIT 6.041), rozdz. 2, zadanie o meczu Fischer–Spasski (te same liczby, zmienieni gracze i stawka meczu; w oryginale mecz jest przerywany po 10 remisach – tu pominięto to ograniczenie; podpunkt c) dopisany).
