---
title: La molteplicità
source: content/A7-commutative-algebra/09-hilbert-samuel/08-hsam-multiplicity.md
source_hash: "a410f342"
translator: agent
reviewed_by: ""
---

Il grado del polinomio di Hilbert-Samuel è la dimensione. Il suo coefficiente direttore dice quanto è singolare il punto. Un fattoriale trasforma questo coefficiente in un intero.

::: definition def:hsam-multiplicity (Molteplicità)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano di dimensione $d$, $\mathfrak{q}$ un ideale di definizione e $M$ un $A$-modulo finitamente generato. La molteplicità $e(\mathfrak{q}, M)$ è $d!$ volte il coefficiente di $n^d$ in $\chi_{\mathfrak{q}, M}(n)$. Il numero $e(A) = e(\mathfrak{m}, A)$ è la **molteplicità di un anello locale** $A$.
:::

::: lean def:hsam-multiplicity
:::

Quindi $e(\mathfrak{q}, M) = \lim_{n \to \infty} d!\,\ell(M/\mathfrak{q}^nM)/n^d$, dove il limite esiste perché $d(M) \le d$ per il @cor:hsam-module-dimension. Nel fattoriale c'è $d = \dim A$ e non $d(M)$, e questo rende il numero additivo. Per il @cor:hsam-completion, $e(\hat{A}) = e(A)$.

::: proposition prop:hsam-multiplicity-rules (Regole della molteplicità)
Siano $A$, $\mathfrak{q}$, $M$ e $d$ come nella @def:hsam-multiplicity.

1. $e(\mathfrak{q}, M)$ è un intero ed è almeno $0$. È positivo se e solo se $d(M) = d$. In particolare $e(\mathfrak{q}, A) \ge 1$.
2. Se $0 \to N \to M \to L \to 0$ è una successione esattadi moduli finitamente generati, allora $e(\mathfrak{q}, M) = e(\mathfrak{q}, N) + e(\mathfrak{q}, L)$.
3. Se $\mathfrak{q} \subseteq \mathfrak{q}'$ sono ideali di definizione, allora $e(\mathfrak{q}, M) \ge e(\mathfrak{q}', M)$.
:::

::: proof
1. Se si prende la differenza $h(n + 1) - h(n)$ di un polinomio di grado al più $j \ge 1$ con il termine $bn^j$, si ottiene un polinomio di grado al più $j - 1$ con il termine $jbn^{j - 1}$. Dopo $d$ passi $\chi_{\mathfrak{q}, M}$ diventa la costante $e(\mathfrak{q}, M)$. Per $n$ sufficientemente grande tutti i valori sono interi, quindi la costante è un intero. Il polinomio non è negativo per $n$ grande, quindi il suo coefficiente di $n^d$ non è negativo, ed è non nullo esattamente quando il grado è $d$.
2. Se $N = 0$ non c'è nulla da dimostrare. Altrimenti, nel @lem:hsam-additive il polinomio $\rho$ ha grado minore di $d(N) \le d$, quindi non altera il coefficiente di $n^d$.
3. Qui $\mathfrak{q}^nM \subseteq \mathfrak{q}'^nM$, quindi $\ell(M/\mathfrak{q}^nM) \ge \ell(M/\mathfrak{q}'^nM)$. Dividiamo per $n^d$ e facciamo crescere $n$.
:::

::: lean prop:hsam-multiplicity-rules
:::

In dimensione $0$ il polinomio è la costante $\ell(M)$, poiché $\mathfrak{q}^n = 0$ per $n$ grande. Quindi $e(A) = \ell(A)$ per un anello locale artiniano. È il caso che A6 ha incontrato nel capitolo sulla lunghezza. L'anello locale di $k[x]/(f)$ in una radice $\alpha$ di $f$ è $k[x]/((x - \alpha)^m)$ dove $m$ è la molteplicità della radice, e la sua lunghezza è $m$.

## Ipersuperfici e curve piane

::: proposition prop:hsam-plane-curve (La molteplicità di un'ipersuperficie)
Sia $R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ con $r \ge 1$, e sia $f \in k[x_1, \dots, x_r]$ non nullo di ordine $s \ge 1$. Allora $e(R) = 1$, e $A = R/(f)$ ha dimensione $r - 1$ e molteplicità $e(A) = s$.
:::

::: proof
Per la @prop:hsam-hypersurface-lengths il polinomio di $R$ è $\binom{n + r - 1}{r}$, con termine direttore $n^r/r!$. Poiché $\dim R = r$, si ha $e(R) = 1$. Per la regola di Pascal, applicata $s$ volte, il polinomio di $A$ è
$$ \binom{n + r - 1}{r} - \binom{n - s + r - 1}{r} = \sum_{j = 1}^{s} \binom{n - j + r - 1}{r - 1} . $$
Ciascuno degli $s$ termini ha termine direttore $n^{r - 1}/(r - 1)!$. Quindi $\dim A = d(A) = r - 1$, e $e(A) = s$.
:::

::: lean prop:hsam-plane-curve
:::

Quindi una curva piana $f = 0$ ha molteplicità $1$ nell'origine esattamente quando $f$ ha un termine lineare non nullo, cioè quando l'origine è un punto liscio. Il nodo $y^2 = x^2 + x^3$ e la cuspide $y^2 = x^3$ hanno molteplicità $2$, e così il vertice del cono $xz = y^2$. Il numero non distingue un nodo da una cuspide. I loro coni tangenti invece sì.

La molteplicità di un cono si legge allo stesso modo dal suo polinomio di Hilbert. Siano $S$ e $A$ come nell'@eq:hsam-vertex-dimension, con $P_S \ne 0$ e $\operatorname{HS}_S(t) = g(t)/(1 - t)^c$ come nel @thm:hsam-hilbert. Il termine direttore di $P_S$ è $g(1)n^{c - 1}/(c - 1)!$. Sommando, come nella dimostrazione del @lem:hsam-difference, si ottiene il termine direttore $g(1)n^c/c!$ per $\chi_{\mathfrak{m}, A}$. Quindi $e(A) = g(1)$. Il cono $xz = y^2$ ha $g = 1 + t$ e molteplicità $2$. Per la cubica gobba $\sum_n (3n + 1)t^n = (1 + 2t)/(1 - t)^2$, quindi il vertice del suo cono ha molteplicità $3$.

## Le rette per il punto

La molteplicità conta le intersezioni con una retta generica. Sia $A$ l'anello locale nell'origine di una curva piana $f = 0$ di ordine $s$, e sia $u = y - ax$ con $a \in k$. Il quoziente $A/(u)$ è l'anello locale di $k[x]/(f(x, ax))$ in $x = 0$, e
$$ f(x, ax) = x^s f_s(1, a) + (\text{termini di grado superiore}) . $$
Quindi $\ell(A/(u)) \ge s$, con uguaglianza esattamente quando $f_s(1, a) \ne 0$, cioè quando la retta $y = ax$ non appartiene al cono tangente. Se $f(x, ax) = 0$, la retta appartiene alla curva e la lunghezza è infinita. Per il nodo $f(x, ax) = x^2(a^2 - 1 - x)$. La retta interseca la curva due volte nell'origine se $a \ne \pm 1$, e tre volte se $a = \pm 1$. La retta $y = ax$ con $a$ diverso da $1$ e $-1$ incontra il nodo in un altro punto, in $x = a^2 - 1$ (@fig:hsam-multiplicity). La retta $x = 0$ interseca il nodo solo nell'origine, due volte. Se la forma iniziale è divisibile per ogni forma lineare su $k$, nessuna retta su $k$ è generica. La curva $xy(x + y) = x^4$ sul campo con due elementi è un esempio. Su un campo infinito tutte le rette per l'origine tranne un numero finito sono generiche.

::: figure fig:hsam-multiplicity {fig=a7-hsam-multiplicity width=0.6}
Una retta $y = ax$ per il nodo di $y^2 = x^2 + x^3$. Interseca la curva due volte nell'origine, una per ogni ramo, e una volta in più in $x = a^2 - 1$.
:::

Questo spiega le lunghezze con i parametri. Sia $\dim A = 1$ e sia $u \in \mathfrak{m}$ un elemento che non è divisore dello zero. Per il punto 3 della @prop:hsam-hypersurface, $\dim A/(u) = 0$, quindi $(u)$ è un ideale di definizione. La moltiplicazione per $u^i$ dà $A/(u) \cong u^iA/u^{i + 1}A$, quindi
$$ \ell(A/u^nA) = n\,\ell(A/(u)) , \qquad e((u), A) = \ell(A/(u)) \ge e(A) . $$ {#eq:hsam-one-parameter}
Sul nodo il parametro $x$ dà $2 = e(A)$, e la tangente $y - x$ dà $3$.

*Che cosa la molteplicità non vede.* L'anello locale di $k[x, y]/(x^2, xy)$ nell'origine ha gli strati $1, 2, 1, 1, \dots$, quindi $\ell(A/\mathfrak{m}^n) = n + 1$ per $n \ge 2$. La sua dimensione è $1$ e $e(A) = 1$, benché l'anello non sia un dominio. L'elemento aggiuntivo $x$ cambia solo il termine noto.

*Un piano e una retta.* Sia $A$ l'anello locale di $k[x, y, z]/(xy, xz)$ nell'origine, un piano e una retta che si incontrano in un punto. I monomi di grado $n \ge 1$ fuori da $(xy, xz)$ sono $x^n$ e gli $n + 1$ monomi in $y, z$. Per il @lem:hsam-vertex gli strati sono $1, 3, 4, 5, \dots$, e $\ell(A/\mathfrak{m}^n) = \binom{n + 1}{2} + n - 1$ per $n \ge 1$. La dimensione è $2$ e $e(A) = 1$. La retta cambia solo i termini di grado inferiore.

La @fig:hsam-map mostra come i risultati del capitolo dipendono l'uno dall'altro. I sistemi di parametri tornano per gli anelli regolari nel Capitolo 11, e la loro molteplicità torna in A16 per gli anelli di Cohen-Macaulay.

::: figure fig:hsam-map {fig=a7-hsam-map width=0.85}
Il capitolo in un solo diagramma. Il conteggio porta dagli anelli graduati al polinomio di Hilbert-Samuel. Il suo grado è la dimensione, e il suo coefficiente direttore è la molteplicità.
:::

::: check chk:hsam-multiplicity
1. Calcola la molteplicità nell'origine di $x^3 + y^3 = xy$, di $x^3 = y^4$, e di $x + y^5 = 0$.
2. Sulla cuspide calcola $e((x), A)$ e $e((y), A)$. Quale retta è generica?
3. Per il vertice del cono sulla cubica gobba trova $\ell(A/\mathfrak{m}^n)$ per ogni $n$, e ricava di nuovo $e(A)$.
:::
