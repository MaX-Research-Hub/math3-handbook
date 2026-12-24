---
title: Disequazioni polinomiali
source: content/S17-functions-and-graphs/12-sign-charts/02-sgn-polynomial.md
source_hash: "59d2d7c5"
translator: agent
reviewed_by: ""
---

Risolvi $x^3 + 2x^2 \ge 5x + 6$. Nessuno dei due membri è un prodotto e il membro di destra non è 0. Quindi i primi due passi sono portare tutti i termini da una parte e scomporre. Poi uno schema dei segni della Sezione 1 conclude il lavoro. In questa sezione incontriamo anche fattori che si ripetono più volte e fattori di secondo grado che non hanno radici.

## Disequazioni polinomiali

::: definition def:sgn-poly-ineq (Disequazione polinomiale)
Una **disequazione polinomiale** è una disequazione di una delle forme
$$ f(x) > 0, \qquad f(x) \ge 0, \qquad f(x) < 0, \qquad f(x) \le 0, $$
dove $f$ è un polinomio, oppure una disequazione che diventa una di queste forme quando si sottrae lo stesso polinomio da entrambi i membri. Il suo insieme delle soluzioni è l'insieme di tutti i numeri reali $x$ che la rendono vera.
:::

Per esempio, $x^2 > 4$ è una disequazione polinomiale, perché diventa $x^2 - 4 > 0$. Lo è anche $x^3 + 2x^2 \ge 5x + 6$, così come $x^4 + x^3 < x + 1$. Per la @prop:ine-moves, sottrarre lo stesso numero da entrambi i membri non cambia le soluzioni. Quindi possiamo sempre portare tutti i termini al membro di sinistra.

Per risolvere una disequazione polinomiale usiamo quattro passi.

1. Porta tutti i termini al membro di sinistra, così che il membro di destra sia 0.
2. Scomponi completamente il membro di sinistra. Il teorema di Ruffini (@thm:rft-factor) e il teorema delle radici razionali (@thm:rrt-rational-root) individuano i fattori di primo grado. Alcuni fattori di secondo grado non hanno radici; li trattiamo più avanti.
3. Costruisci uno schema dei segni dei fattori.
4. Leggi l'insieme delle soluzioni dall'ultima riga. Per $>$ e $<$, prendi gli intervalli aperti con il segno giusto. Per $\ge$ e $\le$, aggiungi gli zeri.

::: example ex:sgn-poly-cubic (Una disequazione di terzo grado)
Risolvi $x^3 + 2x^2 \ge 5x + 6$.

Il passo 1 dà $f(x) = x^3 + 2x^2 - 5x - 6 \ge 0$. Il polinomio è monico a coefficienti interi, quindi per il @cor:rrt-monic una radice razionale divide $-6$. Proviamo i divisori e troviamo $f(-1) = -1 + 2 + 5 - 6 = 0$. La regola di Ruffini applicata a $1, 2, -5, -6$ con il divisore $x + 1$ dà $1, 1, -6, 0$, quindi
$$ f(x) = (x + 1)(x^2 + x - 6) = (x + 3)(x + 1)(x - 2). $$
Le radici $-3$, $-1$ e 2 sono distinte, e $c = 1$. Per il @cor:sgn-alternate, i segni da destra a sinistra sono $+$, $-$, $+$, $-$. L'insieme delle soluzioni è $[-3, -1] \cup [2, \infty)$.
:::

## Fattori ripetuti

Quando un fattore si ripete, lo raccogliamo in una potenza. Allora
$$ f(x) = c(x - r_1)^{k_1}(x - r_2)^{k_2}\cdots(x - r_m)^{k_m}, $$
con radici distinte $r_1 < r_2 < \cdots < r_m$ e numeri interi $k_i \ge 1$. L'esponente $k_i$ è la [[root-multiplicity|molteplicità]] della radice $r_i$ (@def:pgr-multiplicity). Il Capitolo 10 studia la molteplicità con i grafici. Qui ci serve solo il segno di una potenza.

::: proposition prop:sgn-power (Potenze dispari e pari)
Sia $r$ un numero e sia $k \ge 1$ un numero intero.

1. Se $k$ è dispari, allora $(x - r)^k$ è negativo per $x < r$ e positivo per $x > r$.
2. Se $k$ è pari, allora $(x - r)^k > 0$ per ogni $x \ne r$.
:::

::: proof
La potenza $(x - r)^k$ è un prodotto di $k$ fattori, tutti uguali a $x - r$. Se $x > r$, nessun fattore è negativo, quindi la potenza è positiva. Se $x < r$, tutti e $k$ i fattori sono negativi, e per la @prop:sgn-product la potenza è negativa se $k$ è dispari e positiva se $k$ è pari.
:::

::: theorem thm:sgn-multiplicity (Il segno cambia con le potenze dispari)
Sia
$$ f(x) = c(x - r_1)^{k_1}(x - r_2)^{k_2}\cdots(x - r_m)^{k_m}, $$
con $c \ne 0$, radici distinte $r_1 < r_2 < \cdots < r_m$ e numeri interi $k_i \ge 1$. Allora $f(x)$ ha segno costante su ogni intervallo tra due radici consecutive, e il segno di $c$ su $(r_m, \infty)$. Alla radice $r_i$ il segno cambia quando $k_i$ è dispari e resta lo stesso quando $k_i$ è pari.
:::

::: proof
Scrivendo ogni potenza come prodotto di fattori uguali, $f$ ha la forma del @thm:sgn-constant. Quindi $f$ ha segno costante su ogni intervallo, e il segno di $c$ su $(r_m, \infty)$. Ora sia $x$ nell'intervallo a sinistra di $r_i$ e $y$ nell'intervallo a destra di $r_i$. Per $j \ne i$, la radice $r_j$ non sta tra $x$ e $y$, quindi $x - r_j$ e $y - r_j$ hanno lo stesso segno. Allora per la @prop:sgn-power anche le potenze $(x - r_j)^{k_j}$ e $(y - r_j)^{k_j}$ hanno lo stesso segno. Per $j = i$ si ha $x - r_i < 0 < y - r_i$. Per la @prop:sgn-power, $(x - r_i)^{k_i}$ e $(y - r_i)^{k_i}$ hanno segni opposti se $k_i$ è dispari, ed entrambi sono positivi se $k_i$ è pari. Quindi $f(x)$ e $f(y)$ hanno segni opposti esattamente quando $k_i$ è dispari.
:::

Il Capitolo 10 mostra lo stesso fatto con i grafici nel @thm:pgr-cross-touch: il grafico attraversa l'asse $x$ in una radice di molteplicità dispari, e tocca l'asse senza attraversarlo in una radice di molteplicità pari. La @fig:sgn-multiplicity mostra entrambi i casi.

::: example ex:sgn-poly-repeated (Una radice ripetuta)
Risolvi $x^3 - 3x - 2 > 0$ e $x^3 - 3x - 2 \le 0$.

Nel @pit:rrt-repeated del Capitolo 9 abbiamo trovato $x^3 - 3x - 2 = (x + 1)^2(x - 2)$. La radice 2 ha esponente 1, dispari, e la radice $-1$ ha esponente 2, pari. Su $(2, \infty)$ il segno è $+$. Cambia in 2, quindi è $-$ su $(-1, 2)$. Non cambia in $-1$, quindi è $-$ anche su $(-\infty, -1)$.

| | $(-\infty, -1)$ | $-1$ | $(-1, 2)$ | $2$ | $(2, \infty)$ |
|---|---|---|---|---|---|
| $(x + 1)^2$ | $+$ | $0$ | $+$ | $+$ | $+$ |
| $x - 2$ | $-$ | $-$ | $-$ | $0$ | $+$ |
| prodotto | $-$ | $0$ | $-$ | $0$ | $+$ |

L'insieme delle soluzioni di $x^3 - 3x - 2 > 0$ è $(2, \infty)$, e l'insieme delle soluzioni di $x^3 - 3x - 2 \le 0$ è $(-\infty, 2]$.
:::

::: figure fig:sgn-multiplicity {fig=s17-sgn-multiplicity width=0.95}
A sinistra: il grafico di $y = (x + 1)^2(x - 2)$. Il segno non cambia nella radice $-1$, di esponente 2, e il grafico tocca l'asse in quel punto. A destra: il grafico di $y = (x + 1)^3(x - 2)$. Il segno cambia in $-1$, e il grafico attraversa l'asse in quel punto.
:::

::: pitfall pit:sgn-lost-point (Una soluzione isolata persa)
Risolviamo $(x - 1)^2(x + 2) \le 0$. Il segno è $-$ su $(-\infty, -2)$, e $+$ su $(-2, 1)$ e su $(1, \infty)$. Una risposta comune è $(-\infty, -2]$. Ma in $x = 1$ il valore è 0, e $0 \le 0$ è vero. L'insieme delle soluzioni corretto è
$$ (-\infty, -2] \cup \{1\}. $$
Con $\le$ e $\ge$, controlla ogni zero, anche gli zeri in cui il segno non cambia.
:::

## Fattori di secondo grado senza radici

Alcuni polinomi hanno fattori di grado 2 che non possiamo scomporre, perché non hanno radici. Questi fattori non cambiano il segno.

::: proposition prop:sgn-no-root (Un fattore di secondo grado senza radici)
Sia $q(x) = ax^2 + bx + d$ con $a > 0$ e $b^2 - 4ad < 0$. Allora $q(x) > 0$ per ogni $x$. Quindi per ogni polinomio $g$, le disequazioni $g(x)q(x) > 0$ e $g(x) > 0$ hanno le stesse soluzioni. Lo stesso vale con $<$, $\ge$ o $\le$ al posto di $>$.
:::

::: proof
Per la @prop:par-sign di S15, $q(x)$ ha il segno di $a$ per ogni $x$, quindi $q(x) > 0$. Fissiamo ora un numero $x$. Se $g(x) = 0$, allora $g(x)q(x) = 0$. Se $g(x) \ne 0$, allora $g(x)q(x)$ ha il segno di $g(x)$ per la @prop:sgn-product. Quindi $g(x)q(x)$ e $g(x)$ hanno sempre lo stesso segno, e ciascuna delle quattro disuguaglianze vale per $g(x)q(x)$ esattamente quando vale per $g(x)$.
:::

Se $a < 0$ e $b^2 - 4ad < 0$, allora $q(x) < 0$ per ogni $x$. In questo caso scriviamo $q = -(-q)$ e portiamo il segno meno nella costante $c$, come nel @pit:sgn-reversed-factor.

::: example ex:sgn-poly-quartic (Un fattore senza radici)
Risolvi $x^4 + x^3 < x + 1$.

Il passo 1 dà $x^4 + x^3 - x - 1 < 0$. Raccogliamo a gruppi:
$$ x^4 + x^3 - x - 1 = x^3(x + 1) - (x + 1) = (x + 1)(x^3 - 1) = (x + 1)(x - 1)(x^2 + x + 1). $$
Il fattore $x^2 + x + 1$ ha discriminante $1 - 4 = -3 < 0$ e coefficiente direttore 1. Per la @prop:sgn-no-root possiamo eliminarlo. Quindi la disequazione ha le stesse soluzioni di $(x + 1)(x - 1) < 0$, e per la @prop:dom-two-factors l'insieme delle soluzioni è $(-1, 1)$. La @fig:sgn-quartic mostra il grafico.
:::

::: figure fig:sgn-quartic {fig=s17-sgn-quartic width=0.8}
Il grafico di $y = x^4 + x^3 - x - 1$ sta sotto l'asse $x$ esattamente su $(-1, 1)$. Il grafico tratteggiato di $y = x^2 + x + 1$ resta sopra l'asse, quindi questo fattore non cambia il segno.
:::

::: example ex:sgn-not-polynomial (Controesempio: una frazione)
La disequazione $\frac{6}{x} > x - 1$ non è una disequazione polinomiale. Quando portiamo i termini al membro di sinistra, otteniamo $\frac{6}{x} - x + 1 > 0$, e il membro di sinistra non è un polinomio. Per eliminare la frazione verrebbe da moltiplicare per $x$. Ma il risultato dipende dal segno di $x$: per $x < 0$ il verso si inverte (@prop:ine-moves). La Sezione 3 dà un metodo sicuro per questa disequazione.
:::

::: check chk:sgn-polynomial
1. Risolvi $x^3 - 4x \le 0$.
2. Risolvi $(x - 2)^2(x + 1)^3(x - 5) > 0$.
3. Risolvi $(x^2 + 2x + 5)(x - 3) \ge 0$.
:::
