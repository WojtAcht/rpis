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

Niech $L$ oznacza miejsce, w którym leży teczka ($D$ – pokój doktorantów, $W$ – sala wykładowa), $S_i$ miejsce przeszukiwane w dniu $i$, a $T$ dzień znalezienia teczki. Mamy $P(L=D)=0.4$ i $P(L=W)=0.6$. W c) wybór $S_1$ wyznacza niezależny rzut monetą.

Jeśli na początku dnia $i$ teczka wciąż leży na swoim miejscu, to przy znanym $L$ szansa znalezienia jej tego dnia wynosi $0.25$ dla $S_i=L=D$, $0.15$ dla $S_i=L=W$ i zero dla $S_i\ne L$. Z założenia o niezależności przy ustalonym $L$ wcześniejsze niepowodzenia nie zmieniają tych szans.

### a) (6 pkt)

Przy wyborze $S_1=D$ mamy $P(T=1)=0.4\cdot0.25=0.10$. Przy wyborze $S_1=W$ mamy $P(T=1)=0.6\cdot0.15=0.09$. Prowadzący powinien szukać w pokoju doktorantów.

### b) (8 pkt)

Prowadzący szuka w pokoju ($S_1=D$). Zdarzenie $T>1$ oznacza, że nie znalazł teczki pierwszego dnia. Z treści:
$$P(T>1\mid L=D)=1-0.25=0.75, \qquad P(T>1\mid L=W)=1,$$
bo jeśli teczka leży w sali, a prowadzący szuka w pokoju, to na pewno jej nie znajdzie.

Zdarzenia $\{L=D\}$, $\{L=W\}$ tworzą układ zupełny, więc z twierdzenia o prawdopodobieństwie całkowitym:
$$P(T>1)=P(T>1\mid L=D)\,P(L=D)+P(T>1\mid L=W)\,P(L=W)=0.75\cdot0.4+1\cdot0.6=0.9.$$
Ze wzoru Bayesa:
$$P(L=D\mid T>1)=\frac{P(T>1\mid L=D)\,P(L=D)}{P(T>1)}=\frac{0.75\cdot0.4}{0.9}=\frac{0.3}{0.9}=\frac13.$$

### c) (8 pkt)

Teraz $S_1$ jest losowe: $P(S_1=D)=P(S_1=W)=\frac12$. Z a) znamy szanse sukcesu przy każdym wyborze:
$$P(T=1\mid S_1=D)=0.10, \qquad P(T=1\mid S_1=W)=0.09.$$
Zdarzenia $\{S_1=D\}$, $\{S_1=W\}$ tworzą układ zupełny, więc z twierdzenia o prawdopodobieństwie całkowitym:
$$P(T=1)=P(T=1\mid S_1=D)\,P(S_1=D)+P(T=1\mid S_1=W)\,P(S_1=W)=0.10\cdot\tfrac12+0.09\cdot\tfrac12=0.095.$$
Ze wzoru Bayesa:
$$P(S_1=D\mid T=1)=\frac{P(T=1\mid S_1=D)\,P(S_1=D)}{P(T=1)}=\frac{0.05}{0.095}=\frac{10}{19}\approx0.53.$$

### d) (8 pkt)

Przy planie $S_1=S_2=D$ teczka musi leżeć w pokoju doktorantów, prowadzący nie może jej znaleźć pierwszego dnia, sprzątaczka nie może jej wyrzucić pierwszego wieczoru (prawdopodobieństwo $1-\frac13=\frac23$), a drugiego dnia prowadzący musi ją znaleźć. Z reguły łańcuchowej i założeń o niezależności:
$$P(T=2)=0.4\cdot0.75\cdot\frac23\cdot0.25=0.05.$$

Źródło: adaptacja zadania 4 z MIT OpenCourseWare, 6.041/6.431, *Probabilistic Systems Analysis*, Fall 2010, Problem Set 2 (pies zagubiony w lesie) – zmieniony kontekst, te same liczby, dopisane założenie o niezależności, punktacja własna.
