---
title: Intorni e successioni
source: content/G1-topology/01-spaces-and-bases/03-tsp-neighbourhoods.md
source_hash: "19c744b4"
translator: agent
reviewed_by: ""
---

In questa sezione $X$ è uno spazio topologico.

::: definition def:tsp-neighbourhood (Intorno)
Un insieme $N \subseteq X$ è un **intorno** di un punto $x$ quando esiste un insieme aperto $U$ con $x \in U \subseteq N$.
:::

::: lean def:tsp-neighbourhood
:::

Un intorno può non essere aperto, come nella @fig:tsp-neighbourhoods. In uno spazio metrico, $N$ è un intorno di $x$ esattamente quando contiene una palla $B(x, r)$.

::: figure fig:tsp-neighbourhoods {fig=g1-tsp-neighbourhoods width=0.9}
A sinistra: un insieme aperto $U$ con $x \in U \subseteq N$, quindi $N$ è un intorno di $x$. A destra: il quadrato chiuso $S$ non è un intorno di un punto $x$ del suo bordo, poiché ogni disco centrato in $x$ esce da $S$.
:::

Un insieme $U$ è aperto esattamente quando è un intorno di ognuno dei suoi punti. Se $U$ è aperto, prendi $U$ stesso. Viceversa, scegli per ogni $x \in U$ un aperto $U_x$ con $x \in U_x \subseteq U$. Allora $U$ è l'unione degli insiemi $U_x$, quindi è aperto.

Sia $\mathcal{N}(x)$ la famiglia degli intorni di $x$. Ha quattro proprietà.

1. $X \in \mathcal{N}(x)$, e $x \in N$ per ogni $N \in \mathcal{N}(x)$.
2. Se $N \in \mathcal{N}(x)$ e $N \subseteq M$, allora $M \in \mathcal{N}(x)$.
3. Se $N, M \in \mathcal{N}(x)$, allora $N \cap M \in \mathcal{N}(x)$.
4. Ogni $N \in \mathcal{N}(x)$ contiene un $M \in \mathcal{N}(x)$ che è un intorno di ognuno dei suoi punti.

Per la proprietà 3, interseca i due insiemi aperti; per la proprietà 4, come $M$ prendi l'insieme aperto $U$ della definizione. Viceversa, le famiglie con queste quattro proprietà determinano esattamente una topologia, quindi una topologia si può dare anche con i suoi intorni. Hausdorff partì in questo modo dagli intorni (@exr:tsp-hausdorff-axioms).

## Successioni convergenti

::: definition def:tsp-convergence (Successione convergente)
Una successione $(x_n)$ in $X$ **converge** a un punto $x$ quando per ogni intorno $N$ di $x$ esiste un $n_0$ tale che $x_n \in N$ per ogni $n \ge n_0$. Allora $x$ è un **limite** della successione, e scriviamo $x_n \to x$.
:::

::: lean def:tsp-convergence
:::

In uno spazio metrico ogni palla centrata in $x$ è un intorno, e ogni intorno contiene una palla, quindi questa è la @def:mtop-limit. In uno spazio qualsiasi il limite può non essere unico. Nella topologia indiscreta l'unico intorno di ogni punto è $X$, quindi ogni successione converge a ogni punto. Nello spazio di Sierpiński la successione costante $1, 1, 1, \dots$ converge a $1$ e a $0$.

Metà del @thm:mtop-closed-sequential vale in ogni spazio. Sia $F$ chiuso, $x_n \in F$ per ogni $n$ e $x_n \to x$. Se $x \notin F$, allora $X \setminus F$ è un intorno di $x$ che non contiene nessun $x_n$. Quindi $x \in F$. L'altra metà non vale.

::: proposition prop:tsp-cocountable-sequences (Successioni nella topologia conumerabile)
Dai a $\mathbb{R}$ la topologia conumerabile. Una successione converge a $x$ esattamente quando $x_n = x$ per ogni $n$ abbastanza grande.
:::

::: proof
Una successione che è costante a partire da un certo indice converge. Viceversa, sia $x_n \to x$. L'insieme $C = \{ x_n : x_n \ne x \}$ è numerabile, quindi $U = \mathbb{R} \setminus C$ è aperto, e $x \in U$. Allora $x_n \in U$ per ogni $n$ abbastanza grande, e quindi $x_n = x$.
:::

Quindi in questo spazio ogni insieme $A$ contiene i limiti delle successioni in $A$. Gli insiemi chiusi però sono $\mathbb{R}$ e gli insiemi numerabili, e $[0, 1]$ non è chiuso. La sua chiusura è $\mathbb{R}$, poiché ogni insieme aperto non vuoto ha complementare numerabile e incontra $[0, 1]$. Le successioni qui non determinano la chiusura. Il Capitolo 8 le sostituisce con reti e filtri, che invece la determinano.

::: check chk:tsp-neighbourhoods
1. In $\mathbb{R}$, è $[0, 1]$ un intorno di $1/2$? Di $1$? È $\mathbb{Q}$ un intorno di $0$?
2. Trova tutti i limiti della successione $0, 1, 0, 1, \dots$ nello spazio di Sierpiński.
3. Nella topologia discreta, quali successioni convergono?
:::
