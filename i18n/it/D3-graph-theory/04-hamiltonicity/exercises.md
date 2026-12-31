---
title: Esercizi
source: content/D3-graph-theory/04-hamiltonicity/exercises.md
source_hash: "e5afe522"
translator: agent
reviewed_by: ""
---

::: exercise exr:ham-small {level=1}
Quali di questi grafi sono hamiltoniani e quali sono tracciabili: la stella $K_{1,3}$, il grafo bipartito completo $K_{2,3}$, la ruota $W_n$ per $n \ge 3$, il cubo $Q_3$ e il prisma pentagonale?
:::

::: exercise exr:ham-closure-small {level=1 compute=true}
Usa `examples/D3/hamilton`.

1. Costruisci il grafo della @fig:ham-closure, con la lista di archi del suo programma, e verifica che `Closure` restituisce $K_7$ e `Chvatal` restituisce false.
2. Esegui `HeldKarp` su questo grafo e sul grafo di Petersen.
3. Esegui `Toughness` sul ciclo $C_8$ e su $K_{3,5}$, e confronta con il @chk:ham-toughness e l'@exr:ham-tough-kmn.
:::

::: exercise exr:ham-tough-kmn {level=1}
Sia $1 \le m \le n$ e $n \ge 2$. Dimostra che $t(K_{m,n}) = m/n$. Per quali $m$ e $n$ il grafo $K_{m,n}$ è 1-tenace?
:::

::: exercise exr:ham-ore-edges {level=2}
Sia $G$ un grafo con $n \ge 3$ vertici e almeno $\binom{n-1}{2} + 2$ archi. Dimostra che $G$ soddisfa la condizione di Ore, quindi è hamiltoniano. Trova un grafo con $\binom{n-1}{2} + 1$ archi che non è hamiltoniano.
:::

::: exercise exr:ham-kmn {level=2}
Dimostra che $K_{m,n}$ è hamiltoniano se e solo se $m = n \ge 2$, e tracciabile se e solo se $\lvert m - n \rvert \le 1$.
:::

::: exercise exr:ham-petersen-path {level=2}
Trova un cammino hamiltoniano nel grafo di Petersen. Dimostra che nessun cammino hamiltoniano del grafo di Petersen ha estremi adiacenti.
:::

::: exercise exr:ham-herschel {level=2}
Sia $G$ il grafo di Herschel della @fig:ham-opening, con lati di 5 e 6 vertici.

1. Dimostra che $t(G) \le 5/6$.
2. Dimostra che entrambi gli estremi di un cammino hamiltoniano di $G$ stanno sul lato con 6 vertici.
3. Il grafo è 3-connesso con $\alpha(G) = 6$. Il @cor:ham-path-chvatal-erdos si applica?
:::

::: exercise exr:ham-degree-sequences {level=2 compute=true}
Scrivi una versione di `Chvatal` che accetta una lista ordinata di gradi. Applicala alle successioni $2, 2, 2, 2, 2$ e $2, 3, 3, 3, 3, 4$ e $1, 3, 3, 3, 4, 4$ e $2, 2, 3, 4, 4, 5, 5, 5$. Per ogni successione che supera il test, costruisci un grafo con questi gradi e trova un ciclo hamiltoniano con `HeldKarp`. Che cosa ti dice il fallimento della prima successione riguardo a $C_5$?
:::

::: exercise exr:ham-closure-traceable {level=3}
Sia $G$ un grafo con $n \ge 2$ vertici, e siano $u, v$ due vertici non adiacenti con $\deg(u) + \deg(v) \ge n - 1$. Dimostra che $G$ è tracciabile se e solo se $G + uv$ è tracciabile. Usa la @prop:ham-traceable. Deduci che $G$ è tracciabile quando ogni coppia di vertici non adiacenti ha somma dei gradi almeno $n - 1$.
:::

::: exercise exr:ham-posa {level=3}
Deduci il @cor:ham-posa dal @thm:ham-chvatal-degree.
:::

::: exercise exr:ham-grinberg-mod3 {level=3}
Sia $G$ un grafo piano in cui ogni faccia ha lunghezza 5 oppure 8, tranne una faccia di lunghezza 9. Dimostra che $G$ non è hamiltoniano. Grinberg costruì un grafo planare 3-regolare e 3-connesso di questo tipo con 44 vertici [@grinberg1968].
:::

::: exercise exr:ham-petersen-minus {level=3}
Un grafo $G$ con $n \ge 4$ vertici è *ipohamiltoniano* se non è hamiltoniano ma $G - v$ è hamiltoniano per ogni vertice $v$.

1. Trova un ciclo hamiltoniano del grafo di Petersen privato di $u_0$. Il grafo di Petersen ha un automorfismo che manda $u_0$ in qualsiasi altro vertice. Concludi che è ipohamiltoniano.
2. Dimostra che ogni grafo ipohamiltoniano è 3-connesso.
:::

::: exercise exr:ham-line-graph {level=3}
Sia $G$ un grafo con almeno tre archi. Un percorso chiuso $T$ di $G$ è *dominante* se ogni arco di $G$ ha un estremo su $T$. Dimostra che se $G$ ha un percorso chiuso dominante, allora il grafo delle linee $L(G)$ del Capitolo 3 è hamiltoniano.
:::

::: exercise exr:ham-tough-bounds {level=3}
Sia $G$ connesso e non completo. Dimostra che $\kappa(G)/\alpha(G) \le t(G) \le \kappa(G)/2$. Verifica entrambe le stime sul grafo di Petersen.
:::

::: exercise exr:ham-bondy-paper {level=4}
Un grafo è *hamiltoniano-connesso* se ogni coppia di vertici è formata dagli estremi di un cammino hamiltoniano. Sia $G$ un grafo con $n \ge 3$ vertici, e siano $u, v$ due vertici non adiacenti con $\deg(u) + \deg(v) \ge n + 1$. Dimostra che $G$ è hamiltoniano-connesso se e solo se $G + uv$ lo è [@bondy1976]. Per due vertici $x, y$, aggiungi un nuovo vertice $z$ adiacente a $x$ e $y$, e applica il @thm:ham-closure.
:::

::: exercise exr:ham-chvatal-erdos-paper {level=4}
Dimostra che un grafo $G$ con $\kappa(G) \ge \alpha(G) + 1$ è hamiltoniano-connesso [@chvatal1972]. Per due vertici $x, y$, prendi un cammino $P$ di lunghezza massima da $x$ a $y$ e un vertice $w$ esterno a esso, e segui la dimostrazione del @thm:ham-chvatal-erdos con un ventaglio da $w$ a $P$.
:::

::: exercise exr:ham-posa-lemma {level=4}
Sia $P = x_0 x_1 \dots x_k$ un cammino di lunghezza massima di $G$. Una rotazione su un arco $x_k x_i$ con $i < k - 1$ mantiene fisso $x_0$ e produce il nuovo estremo $x_{i+1}$. Sia $R$ l'insieme degli estremi dei cammini che si ottengono da $P$ con una successione di rotazioni. Sia $N(R)$ l'insieme dei vertici esterni a $R$ che hanno un vicino in $R$. Sia $R^-$ l'insieme dei vertici che vengono subito prima di un vertice di $R$ su $P$, e $R^+$ l'insieme di quelli che vengono subito dopo. Dimostra il lemma di Pósa: $N(R) \subseteq R^- \cup R^+$, e quindi $\lvert N(R) \rvert \le 2 \lvert R \rvert - 1$.
:::
