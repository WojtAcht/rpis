---
tytul: "TEORIA"
punkty: 20
rozdzialy: [calculus/probability, rv/real/moments]
---

a)  (10 pkt) Podaj definicję miary probabilistycznej oraz trzy jej własności, które nie są zawarte wprost w definicji.

b)  (10 pkt) Podaj definicję wariancji zmiennej losowej $X$ o skończonym drugim momencie. Wyprowadź wzór
    $$\operatorname{Var}(X) = E(X^2) - \big(E(X)\big)^2.$$

## Rozwiązanie

### a) (10 pkt)

Niech $\Omega$ będzie przestrzenią zdarzeń elementarnych, a $\Sigma$ $\sigma$-algebrą jej podzbiorów. Miarą probabilistyczną nazywamy funkcję $P : \Sigma \to [0, 1]$ taką, że

-   $P(\Omega) = 1$,

-   dla każdego ciągu **parami rozłącznych** zdarzeń $A_1, A_2, \ldots \in \Sigma$ zachodzi $P\left(\bigcup_{i=1}^\infty A_i\right) = \sum_{i=1}^\infty P(A_i)$ ($\sigma$-addytywność).

Przykładowe własności (Tw. 2.3): $P(\emptyset) = 0$; addytywność dla skończonej liczby zdarzeń parami rozłącznych; $P(A') = 1 - P(A)$; $P(A \cup B) = P(A) + P(B) - P(A \cap B)$; $A \subset B \Rightarrow P(A) \le P(B)$; ciągłość względem ciągów wstępujących i zstępujących.

### b) (10 pkt)

$\operatorname{Var}(X) = E\big[(X - E(X))^2\big]$. Oznaczmy $\mu = E(X)$ (stała). Z liniowości wartości oczekiwanej:
$$\operatorname{Var}(X) = E\big[X^2 - 2\mu X + \mu^2\big] = E(X^2) - 2\mu E(X) + \mu^2 = E(X^2) - 2\mu^2 + \mu^2 = E(X^2) - \mu^2.$$
