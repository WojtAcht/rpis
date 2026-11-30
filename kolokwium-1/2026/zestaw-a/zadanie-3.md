---
tytul: "Od dystrybuanty do gęstości (rozkład potęgowy)"
punkty: 25
rozdzialy: [rv/real/distributions, rv/real/moments]
---

Zmienna losowa $X$ ma dystrybuantę
$$F(x) = \begin{cases} 0, & x \le 0,\\ x^a, & 0 < x \le 1,\\ 1, & x > 1, \end{cases}$$
gdzie $a \in \mathbb{R}$ jest parametrem.

a)  (5 pkt) Wymień warunki, które musi spełniać dystrybuanta. Dla jakich wartości $a$ funkcja $F$ jest dystrybuantą rozkładu ciągłego?

b)  (5 pkt) Wiadomo, że mediana zmiennej $X$ wynosi $\frac14$. Wyznacz $a$.

c)  (5 pkt) Wyznacz gęstość zmiennej $X$.

d)  (5 pkt) Oblicz $E(X^k)$ dla $k > 0$.

e)  (5 pkt) Wiadomo, że $X \le \frac12$. Oblicz prawdopodobieństwo, że $X \le \frac14$.

## Rozwiązanie

### a) (5 pkt)

Dystrybuanta musi być niemalejąca, prawostronnie ciągła, a jej granice w $-\infty$ i $+\infty$ to $0$ i $1$. Dystrybuanta rozkładu ciągłego musi być ponadto ciągła.

- $a > 0$: $x^a$ rośnie od $0$ (przy $x \to 0^+$) do $1$ (w $x = 1$), więc $F$ jest ciągła i niemalejąca – to dystrybuanta rozkładu ciągłego.
- $a = 0$: $F(0) = 0$, a $F(x) = 1$ dla $0 < x \le 1$, więc $F$ nie jest prawostronnie ciągła w $0$.
- $a < 0$: $x^a > 1$ dla $0 < x < 1$, więc $F$ przyjmuje wartości większe od $1$.

Odpowiedź: $a > 0$.

### b) (5 pkt)

Mediana $m$ spełnia $F(m) = \frac12$: $\left(\frac14\right)^a = \frac12$, czyli $2^{-2a} = 2^{-1}$, skąd $a = \frac12$ i $F(x) = \sqrt{x}$ na $[0,1]$.

### c) (5 pkt)

$$f(x) = F'(x) = \frac{1}{2\sqrt{x}} \quad \text{dla } 0 < x \le 1, \qquad f(x) = 0 \text{ poza tym przedziałem}.$$

### d) (5 pkt)

$$E(X^k) = \int_0^1 x^k \cdot \frac12 x^{-1/2}\,dx = \frac12 \cdot \frac{1}{k + \frac12} = \frac{1}{2k + 1}.$$
(Np. $E(X) = \frac13$, $E(X^2) = \frac15$.)

### e) (5 pkt)

Zdarzenie $\{X \le \frac14\}$ zawiera się w $\{X \le \frac12\}$, więc ich część wspólna to $\{X \le \frac14\}$. Z definicji prawdopodobieństwa warunkowego i z b) ($F(x) = \sqrt{x}$ na $[0,1]$):
$$P\Big(X \le \tfrac14 \,\Big|\, X \le \tfrac12\Big) = \frac{P(X \le \frac14)}{P(X \le \frac12)} = \frac{F(\frac14)}{F(\frac12)} = \frac{1/2}{1/\sqrt2} = \frac{\sqrt2}{2} \approx 0.71.$$
