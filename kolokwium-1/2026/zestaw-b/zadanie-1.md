---
tytul: "Zgubiona teczka z kolokwiami"
punkty: 30
rozdzialy: [calculus/bayes, calculus/conditional-independence]
---

Prowadzący zgubił teczkę ze sprawdzonymi kolokwiami. Teczka leży w pokoju doktorantów (z prawdopodobieństwem $0.4$) albo w sali wykładowej (z prawdopodobieństwem $0.6$) i nikt jej nie przenosi. Jeśli teczka jest w pokoju doktorantów, a prowadzący szuka jej tam przez cały dzień, to znajdzie ją tego dnia z prawdopodobieństwem $0.25$. Analogiczne prawdopodobieństwo dla sali wykładowej wynosi $0.15$. Jednego dnia prowadzący może przeszukać tylko jedno miejsce. Przy ustalonym miejscu, w którym leży teczka, wyniki poszukiwań w kolejnych dniach są niezależne.

a)  (6 pkt) Gdzie prowadzący powinien szukać pierwszego dnia, żeby prawdopodobieństwo znalezienia teczki tego dnia było największe?

b)  (8 pkt) Pierwszego dnia prowadzący szukał w pokoju doktorantów i nie znalazł teczki. Jakie jest prawdopodobieństwo, że teczka jest w pokoju doktorantów?

c)  (8 pkt) Prowadzący wybrał miejsce na pierwszy dzień rzutem symetryczną monetą i znalazł teczkę pierwszego dnia. Jakie jest prawdopodobieństwo, że szukał w pokoju doktorantów?

d)  (8 pkt) W tym podpunkcie dopuszczamy wyrzucenie teczki: jeśli po pierwszym dniu poszukiwań teczka nadal leży na swoim miejscu, to tego wieczoru sprzątaczka wyrzuci ją na makulaturę z prawdopodobieństwem $\frac13$ (niezależnie od tego, gdzie leży). Prowadzący postanowił szukać w pokoju doktorantów przez pierwsze dwa dni. Jakie jest prawdopodobieństwo, że znajdzie teczkę dopiero drugiego dnia?

## Rozwiązanie

Oznaczenia: $D$ – teczka leży w pokoju doktorantów, $W$ – w sali wykładowej; $P(D)=0.4$, $P(W)=0.6$.

### a) (6 pkt)

$$P(\text{znajdzie w pokoju 1. dnia}) = P(D)\cdot 0.25 = 0.4\cdot0.25 = 0.10,$$
$$P(\text{znajdzie w sali 1. dnia}) = P(W)\cdot 0.15 = 0.6\cdot0.15 = 0.09.$$
Prowadzący powinien szukać w pokoju doktorantów.

### b) (8 pkt)

Szukając w pokoju, na pewno nie znajdzie teczki, która leży w sali. Ze wzoru Bayesa:
$$P(D \mid \text{nie znalazł w pokoju}) = \frac{0.75\cdot0.4}{0.75\cdot0.4 + 1\cdot0.6} = \frac{0.3}{0.9} = \frac13.$$

### c) (8 pkt)

Ze wzoru Bayesa, z wynikami z a):
$$P(\text{szukał w pokoju} \mid \text{znalazł 1. dnia}) = \frac{0.5\cdot0.10}{0.5\cdot0.10 + 0.5\cdot0.09} = \frac{10}{19} \approx 0.53.$$

### d) (8 pkt)

Teczka musi leżeć w pokoju, pierwszego dnia nie zostać znaleziona, przetrwać wieczór i zostać znaleziona drugiego dnia:
$$P(\text{znajdzie dopiero 2. dnia}) = 0.4\cdot0.75\cdot\frac23\cdot0.25 = 0.05.$$

Źródło: adaptacja zadania 4 z MIT OpenCourseWare, 6.041/6.431, *Probabilistic Systems Analysis*, Fall 2010, Problem Set 2 (pies zagubiony w lesie) – zmieniony kontekst, te same liczby. Oryginalne rozwiązanie (po angielsku): [Problem Set 2 Solutions](https://ocw.mit.edu/courses/6-041-probabilistic-systems-analysis-and-applied-probability-fall-2010/9ff5eda7b7032ccefe4270d5f8e2cab0_MIT6_041F10_assn02_sol.pdf).
