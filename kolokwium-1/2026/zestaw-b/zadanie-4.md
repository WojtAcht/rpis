---
tytul: "Telefon do dziekanatu"
punkty: 25
rozdzialy: [rv/real/well-known, rv/real/moments]
---

Student dzwoni do dziekanatu Wydziału Informatyki. Czas $T$ (w minutach), po jakim ktoś wreszcie odbierze, ma rozkład wykładniczy. Prawdopodobieństwo, że czekamy dłużej niż $10$ minut, wynosi $e^{-2}$.

a)  (5 pkt) Wyznacz parametr $\lambda$ rozkładu zmiennej $T$. Zapisz gęstość i dystrybuantę $T$.

b)  (5 pkt) Czekamy już $10$ minut. Jakie jest prawdopodobieństwo, że poczekamy jeszcze co najmniej $5$ minut? Porównaj wynik z $P(T > 5)$ i skomentuj.

c)  (15 pkt) Wyznacz z definicji funkcję tworzącą momenty $M_T(t)$ zmiennej $T$ i podaj, dla jakich $t$ jest ona określona. Korzystając z $M_T$, oblicz $E(T)$.

## Rozwiązanie

### a) (5 pkt)

Dla $T \sim Exp(\lambda)$ mamy $F(x) = 1 - e^{-\lambda x}$ dla $x \ge 0$, więc $P(T > x) = e^{-\lambda x}$. Z treści
$$P(T > 10) = e^{-10\lambda} = e^{-2} \quad\Longrightarrow\quad \lambda = \frac{1}{5}.$$
Zatem
$$f(x) = \frac{1}{5}e^{-x/5} \ \text{ dla } x \ge 0, \qquad f(x) = 0 \ \text{ dla } x < 0,$$
$$F(x) = 1 - e^{-x/5} \ \text{ dla } x \ge 0, \qquad F(x) = 0 \ \text{ dla } x < 0.$$

### b) (5 pkt)

Szukamy $P(T \ge 15 \mid T > 10)$. Ponieważ $\{T \ge 15\} \subset \{T > 10\}$, a rozkład jest ciągły ($P(T = 15) = 0$),
$$P(T \ge 15 \mid T > 10) = \frac{P(T \ge 15)}{P(T > 10)} = \frac{e^{-3}}{e^{-2}} = e^{-1} \approx 0.37.$$
Tyle samo wynosi $P(T > 5) = e^{-5/5} = e^{-1}$. To brak pamięci rozkładu wykładniczego: po $10$ minutach czekania szansa na kolejne $5$ minut jest taka sama jak na samym początku, bo dotychczasowe czekanie nic nie zmienia (dziekanat „nie pamięta”, że już czekamy).

### c) (15 pkt)

Z definicji, dla rozkładu ciągłego:
$$M_T(t) = E\left(e^{tT}\right) = \int_0^\infty e^{tx} \cdot \lambda e^{-\lambda x}\,dx = \lambda \int_0^\infty e^{-(\lambda - t)x}\,dx.$$
Dla $t < \lambda$ wykładnik jest ujemny i
$$\lambda \int_0^\infty e^{-(\lambda - t)x}\,dx = \lambda \left[-\frac{e^{-(\lambda - t)x}}{\lambda - t}\right]_0^\infty = \frac{\lambda}{\lambda - t}.$$
Dla $t \ge \lambda$ funkcja podcałkowa nie dąży do zera ($e^{(t-\lambda)x} \ge 1$), więc całka jest rozbieżna. Zatem, dla $\lambda = \frac15$,
$$M_T(t) = \frac{\lambda}{\lambda - t} = \frac{1/5}{1/5 - t} = \frac{1}{1 - 5t}, \qquad t < \frac{1}{5}.$$
Różniczkujemy:
$$M_T'(t) = \frac{\lambda}{(\lambda - t)^2}, \qquad E(T) = M_T'(0) = \frac{1}{\lambda} = 5.$$
