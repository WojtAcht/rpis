---
tytul: "TEORIA"
punkty: 20
rozdzialy: [calculus/bayes, rv/real/moments]
---

a)  (10 pkt) Sformułuj i udowodnij twierdzenie o prawdopodobieństwie całkowitym.

b)  (10 pkt) Podaj definicję wariancji zmiennej losowej $X$ o skończonym drugim momencie. Wyprowadź wzór na $\operatorname{Var}(aX + b)$, gdzie $a, b \in \mathbb{R}$ są stałymi.

## Rozwiązanie

### a) (10 pkt)

Ciąg (skończony lub nieskończony) zdarzeń $A_1, A_2, \ldots$ nazywamy układem zupełnym, jeśli zdarzenia te parami się wykluczają ($A_i \cap A_j = \emptyset$ dla $i \neq j$) oraz $\bigcup_i A_i = \Omega$.

**Twierdzenie.** Jeśli $A_1, A_2, \ldots$ tworzą układ zupełny i $P(A_i) > 0$ dla każdego $i$, to dla dowolnego zdarzenia $B$
$$P(B) = \sum_i P(B \mid A_i)\,P(A_i).$$

**Dowód.** $B = B \cap \Omega = \bigcup_i (B \cap A_i)$, a zdarzenia $B \cap A_i$ są parami rozłączne, bo $(B \cap A_i) \cap (B \cap A_j) = B \cap A_i \cap A_j = \emptyset$ dla $i \neq j$. Z ($\sigma$-)addytywności miary i definicji prawdopodobieństwa warunkowego
$$P(B) = \sum_i P(B \cap A_i) = \sum_i P(B \mid A_i)\,P(A_i).$$

### b) (10 pkt)

$\operatorname{Var}(X) = E\big[(X - E(X))^2\big]$. Z liniowości $E(aX + b) = aE(X) + b$, więc
$$aX + b - E(aX + b) = a\big(X - E(X)\big),$$
$$\operatorname{Var}(aX + b) = E\big[a^2 (X - E(X))^2\big] = a^2 E\big[(X - E(X))^2\big] = a^2\, \operatorname{Var}(X).$$
