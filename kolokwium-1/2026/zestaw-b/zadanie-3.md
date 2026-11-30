---
tytul: "Od dystrybuanty do gęstości (rozkład log-jednostajny)"
punkty: 25
rozdzialy: [rv/real/distributions, rv/real/moments]
---

Zmienna losowa $X$ ma dystrybuantę
$$F(x) = \begin{cases} 0, & x < 1,\\ c \ln x, & 1 \le x \le \theta,\\ 1, & x > \theta, \end{cases}$$
gdzie $c > 0$ i $\theta > 1$ są parametrami.

a)  (5 pkt) Wymień warunki, które musi spełniać dystrybuanta. Dla jakich wartości $c$ (przy ustalonym $\theta$) funkcja $F$ jest dystrybuantą rozkładu ciągłego?

b)  (5 pkt) Niech $c$ spełnia warunek z a). Wiadomo, że mediana zmiennej $X$ wynosi $\sqrt{10}$. Wyznacz $\theta$.

c)  (5 pkt) Wyznacz gęstość zmiennej $X$.

d)  (5 pkt) Oblicz $E(X^k)$ dla $k > 0$.

e)  (5 pkt) Oblicz $P(a \le X \le 2a)$ w zależności od $a \in [1, \theta/2]$.

## Rozwiązanie

### a) (5 pkt)

$F$ jest niemalejąca ($c > 0$), ma granice $0$ i $1$, jest ciągła w $1$ ($c \ln 1 = 0$). Ciągłość w $\theta$ wymaga $c \ln\theta = 1$, czyli
$$c = \frac{1}{\ln\theta}.$$
(Dla $0 < c < 1/\ln\theta$ mamy $F(\theta) = c\ln\theta < 1 = F(\theta+)$, więc $F$ nie jest prawostronnie ciągła w $\theta$ i w ogóle nie jest dystrybuantą; dla $c > 1/\ln\theta$ $F$ przekracza $1$ i nie jest niemalejąca w $\theta$.)

### b) (5 pkt)

$F(m) = \frac{\ln m}{\ln\theta} = \frac12 \iff m = \sqrt{\theta}$. Z $\sqrt\theta = \sqrt{10}$ mamy $\theta = 10$ i $F(x) = \log_{10} x$ na $[1, 10]$.

### c) (5 pkt)

$$f(x) = \frac{1}{x \ln 10} \quad \text{dla } 1 \le x \le 10, \qquad f(x) = 0 \text{ poza tym przedziałem}.$$

### d) (5 pkt)

$$E(X^k) = \int_1^{10} x^k \cdot \frac{1}{x\ln 10}\,dx = \frac{1}{\ln 10}\int_1^{10} x^{k-1}\,dx = \frac{10^k - 1}{k \ln 10}.$$
(Np. dla $k = 1$: $E(X) = \frac{9}{\ln 10} \approx 3.91$, a mediana $\sqrt{10} \approx 3.16$, więc $E(X)$ jest większa od mediany (rozkład jest prawoskośny – długi ogon w stronę dużych wartości).)

### e) (5 pkt)

Dla $a \in [1, \theta/2]$ oba końce przedziału leżą w $[1, \theta]$ ($2a \le \theta$), więc z $P(a \le X \le b) = F(b) - F(a)$ (rozkład jest ciągły, więc to, czy końce należą do przedziału, nie ma znaczenia):
$$P(a \le X \le 2a) = F(2a) - F(a) = \frac{\ln(2a) - \ln a}{\ln \theta} = \frac{\ln 2}{\ln \theta},$$
a dla $\theta = 10$ z b): $\log_{10} 2 \approx 0.30$.
Wynik nie zależy od $a$: przedział od $a$ do $2a$ ma tę samą szansę, gdziekolwiek leży (niezmienniczość skali – gęstość $\frac{1}{x \ln \theta}$ maleje dokładnie tak szybko, jak przedział się wydłuża).

Uwaga (poza kolokwium): to rozkład z prawa Benforda – przy $a = 1$ wynik $\log_{10} 2 \approx 0.30$ to prawdopodobieństwo, że pierwszą cyfrą „typowej” liczby z danych rzeczywistych jest $1$.
