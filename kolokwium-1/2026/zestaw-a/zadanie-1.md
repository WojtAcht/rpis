---
tytul: "Dwa detektory: kolokwium pisane przez Claude’a"
punkty: 30
rozdzialy: [calculus/bayes, calculus/conditional-independence]
---

Na pewnym kursie kolokwium pisze się zdalnie. $10\%$ oddanych prac jest w całości napisanych przez Claude’a, a pozostałe studenci piszą samodzielnie. Detektor tekstów generowanych przez AI oznacza pracę jako podejrzaną z prawdopodobieństwem $0.9$, jeśli napisał ją Claude, oraz z prawdopodobieństwem $0.2$, jeśli student napisał ją samodzielnie. Każdą pracę sprawdzają dwa różne detektory o takich właśnie parametrach. Zakładamy, że jeśli wiadomo, czy pracę napisał Claude, czy student samodzielnie, to wynik pierwszego detektora nie zmienia prawdopodobieństwa, że drugi detektor oznaczy pracę jako podejrzaną. Prowadzący wybiera losowo jedną pracę.

a)  (7 pkt) Pierwszy detektor oznaczył pracę jako podejrzaną. Jakie jest prawdopodobieństwo, że napisał ją Claude?

b)  (9 pkt) Pierwszy detektor oznaczył pracę jako podejrzaną. Jakie jest prawdopodobieństwo, że drugi detektor także ją oznaczy?

c)  (6 pkt) Czy zdarzenia „pierwszy detektor oznaczy pracę jako podejrzaną” i „drugi detektor oznaczy pracę jako podejrzaną” są niezależne? Uzasadnij odpowiedź.

d)  (8 pkt) Prowadzący sprawdza pracę $n$ detektorami tego typu (jeśli wiadomo, kto napisał pracę, wyniki dowolnych detektorów nie zmieniają prawdopodobieństw wyników pozostałych) i uznaje ją za podejrzaną, jeśli oznaczy ją co najmniej jeden z nich. Oblicz, w zależności od $n$, prawdopodobieństwo, że praca napisana samodzielnie zostanie uznana za podejrzaną. Od jakiego $n$ prawdopodobieństwo to przekracza $\frac12$?

## Rozwiązanie

**Oznaczenia:** $C$ – pracę napisał Claude, $C'$ – student samodzielnie, $D_k$ – $k$-ty detektor oznaczył pracę jako podejrzaną ($k = 1, 2$). Z treści:
$$P(C) = 0.1, \quad P(C') = 0.9, \quad P(D_k \mid C) = 0.9, \quad P(D_k \mid C') = 0.2,$$
a zdarzenia $D_1$, $D_2$ są warunkowo niezależne względem $C$ oraz względem $C'$ (tak należy odczytać założenie: $P(D_2 \mid D_1 \cap C) = P(D_2 \mid C)$, równoważnie $P(D_1 \cap D_2 \mid C) = P(D_1 \mid C)P(D_2 \mid C)$, i tak samo dla $C'$; to samo dla wyniku „nie oznaczył”).

### a) (7 pkt)

Zdarzenia $C$, $C'$ tworzą układ zupełny, więc z twierdzenia o prawdopodobieństwie całkowitym:
$$P(D_1) = P(D_1 \mid C)P(C) + P(D_1 \mid C')P(C') = 0.9 \cdot 0.1 + 0.2 \cdot 0.9 = 0.27,$$
a z twierdzenia Bayesa:
$$P(C \mid D_1) = \frac{P(D_1 \mid C)P(C)}{P(D_1)} = \frac{0.09}{0.27} = \frac{1}{3}.$$

### b) (9 pkt)

Z definicji $P(D_2 \mid D_1) = \dfrac{P(D_1 \cap D_2)}{P(D_1)}$. Licznik liczymy z prawdopodobieństwa całkowitego i warunkowej niezależności:
$$P(D_1 \cap D_2) = P(D_1 \mid C)P(D_2 \mid C)P(C) + P(D_1 \mid C')P(D_2 \mid C')P(C') = 0.9^2 \cdot 0.1 + 0.2^2 \cdot 0.9 = 0.081 + 0.036 = 0.117.$$
Zatem
$$P(D_2 \mid D_1) = \frac{0.117}{0.27} = \frac{13}{30} \approx 0.43.$$

### c) (6 pkt)

Z symetrii $P(D_2) = P(D_1) = 0.27$. Ponieważ
$$P(D_1 \cap D_2) = 0.117 \neq 0.0729 = P(D_1)P(D_2)$$
(równoważnie: $P(D_2 \mid D_1) = \frac{13}{30} \neq 0.27 = P(D_2)$), zdarzenia **nie są niezależne**.

Nie ma tu sprzeczności z treścią: założono niezależność *warunkową* (przy ustalonym autorze pracy), która nie pociąga zwykłej niezależności. Wynik pierwszego detektora jest informacją o autorze – zwiększa prawdopodobieństwo, że pracę napisał Claude (z $0.1$ do $\frac13$), a tym samym prawdopodobieństwo, że oznaczy ją także drugi detektor.

### d) (8 pkt)

Niech $S_n$ – praca uznana za podejrzaną (co najmniej jeden z $n$ detektorów ją oznaczył). Przechodzimy do zdarzenia przeciwnego: żaden detektor nie oznaczył pracy. Przy ustalonym autorze wyniki detektorów są niezależne, więc
$$P(S_n \mid C') = 1 - P(D_1' \cap \ldots \cap D_n' \mid C') = 1 - 0.8^n.$$
$1 - 0.8^n > \frac12 \iff 0.8^n < \frac12$: dla $n = 3$ mamy $0.8^3 = 0.512$, dla $n = 4$ mamy $0.8^4 = 0.4096$. Prawdopodobieństwo przekracza $\frac12$ od $n = 4$ (np. przy $n = 4$ wynosi $\approx 0.59$).

Uwaga (poza kolokwium): przy tej regule $P(C \mid S_n) \to 0.1$ dla $n \to \infty$ – prawie każda praca zostaje uznana za podejrzaną, więc ta informacja przestaje cokolwiek mówić o autorze.

Źródło: J. Blitzstein, J. Hwang, *Introduction to Probability*, rozdz. 2 (przykłady z testem na rzadką chorobę i dwoma warunkowo niezależnymi wynikami testu); zmieniony kontekst i liczby, podpunkt d) dopisany.
