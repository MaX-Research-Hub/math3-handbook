---
title: Due coniche
source: content/G7-algebraic-varieties/07-bezout-theorem/01-bzt-opening.md
source_hash: "1bfc3341"
translator: agent
reviewed_by: ""
---

## Sostituzione

Perché la sostituzione funziona così bene per la parabola? La conica proiettiva $yz = x^2$ è l'insieme dei punti $[st : t^2 : s^2]$ con $[s : t] \in \mathbb{P}^1$. Sia $G$ una forma di grado $e$ che non si annulla su tutta la conica. Allora $G(st, t^2, s^2)$ è una forma non nulla di grado $2e$ in $s$ e $t$. Ha esattamente $2e$ zeri, se si conta ogni fattore lineare (@prop:pvar-line-hypersurface). Quindi la conica incontra una curva di grado $e$ in $2e$ punti, contati in questo modo.

Una retta funziona allo stesso modo, e il conteggio è $1 \cdot e$. Questo suggerisce che due curve di gradi $d$ ed $e$ si incontrino in $de$ punti. Ma quasi tutte le curve non hanno una parametrizzazione. La cubica $y^2 = x^3 - x$ non ne ha se $\operatorname{char} k \ne 2$ (@prop:mrat-cubic-not-rational). Quindi ci serve un numero per ogni punto comune che non usi una parametrizzazione.

## Quattro correzioni

Il conteggio $de$ è falso se si conta in modo ingenuo. Quattro cose non vanno.

*Componenti comuni.* Le curve $xy = 0$ e $xz = 0$ condividono una retta. Dobbiamo escludere queste coppie.

*Punti fuori dal piano reale.* La retta $y = -1$ e la parabola $y = x^2$ hanno i punti comuni $(\pm i, -1)$. Quindi il campo deve essere algebricamente chiuso.

*Punti all'infinito.* Due circonferenze $x^2 + y^2 + ax + by + c = 0$ si incontrano al massimo in due punti del piano affine, perché la differenza delle due equazioni è lineare. Gli altri due punti sono $[1 : i : 0]$ e $[1 : -i : 0]$, e appartengono a tutte le circonferenze. Quindi si conta in $\mathbb{P}^2$.

*Tangenza.* Una retta che tende a una tangente ha due punti comuni con la curva che si fondono (@fig:bzt-move). Il punto di tangenza deve contare due volte.

::: figure fig:bzt-move {fig=g7-bzt-move width=0.62}
La parabola $y = x^2$ e quattro rette parallele $y = x + c$. I due punti comuni si fondono quando $c$ scende a $-\frac{1}{4}$, dove la retta è tangente. Per $c$ minore i punti non sono reali.
:::

Le prime tre correzioni scelgono il contesto giusto: forme senza fattori comuni su un campo algebricamente chiuso, in $\mathbb{P}^2$. L'ultima richiede una definizione. Per una retta e una curva, il Capitolo 6 ha l'ordine di uno zero sulla retta (@prop:pcrv-lines). Ma tutte e due le curve possono essere singolari nel punto, come la cuspide $y^2 = x^3$ e il nodo $y^2 = x^3 + x^2$ nell'origine. Vogliamo una definizione per tutti i casi, e l'algebra la dà.

::: check chk:bzt-opening
1. Trova i quattro punti comuni delle circonferenze $x^2 + y^2 = 1$ e $(x - 1)^2 + y^2 = 1$ su $\mathbb{C}$.
2. Sostituisci la parametrizzazione della conica $yz = x^2$ in $y^2 = z^2$, e conta gli zeri. Quali punti comuni non sono reali?
3. Quante volte la retta $y = 0$ incontra la curva $y = x^3 - x^2$ nell'origine?
:::
