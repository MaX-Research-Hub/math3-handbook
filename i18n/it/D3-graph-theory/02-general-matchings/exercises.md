---
title: Esercizi
source: content/D3-graph-theory/02-general-matchings/exercises.md
source_hash: "a0dec2ea"
translator: agent
reviewed_by: ""
---

::: exercise exr:gmat-tutte-small {level=1 compute=true}
Trova $\nu$, il difetto e una barriera di ciascun grafo, e verifica le tue risposte con `Max`, `GallaiEdmonds` e `Odd` di `examples/D3/blossom`.

1. La stella $K_{1,4}$.
2. Il cammino $P_7$ con 7 vertici.
3. Due triangoli uniti da un arco.
4. Il grafo della @fig:gmat-opening.
5. Il grafo bipartito completo $K_{2,5}$.
:::

::: exercise exr:gmat-find-barrier {level=1}
L'albero $T$ è il cammino $a\,b\,c\,d\,e$ con una foglia aggiuntiva $f$ in $b$ e una foglia aggiuntiva $g$ in $d$. Trova $\nu(T)$ e una barriera di $T$. Poi dimostra che $\emptyset$, $\{a_1\}$ e $\{a_1, a_2\}$ sono tutte barriere del grafo della @fig:gmat-gallai-edmonds.
:::

::: exercise exr:gmat-ge-path-star {level=1}
Trova gli insiemi $D$, $A$ e $C$ del cammino $P_n$ per $n$ pari e per $n$ dispari, e della stella $K_{1,k}$ per $k \ge 2$.
:::

::: exercise exr:gmat-tree-unique {level=2}
Dimostra che un albero ha al più un accoppiamento perfetto.
:::

::: exercise exr:gmat-petersen-minus {level=2}
Sia $P$ il grafo di Petersen. Dimostra che $P - v$ ha un accoppiamento con 4 archi per ogni vertice $v$, e che $P - u - v$ ha un accoppiamento perfetto per ogni coppia di vertici $u$ e $v$.
:::

::: exercise exr:gmat-edge-through {level=2}
Sia $G$ 3-regolare senza ponti, e sia $xy$ un arco di $G$. Dimostra che un accoppiamento perfetto di $G$ contiene $xy$. Applica il @thm:gmat-tutte a $G - x - y$, e segui la dimostrazione del @cor:gmat-petersen-again.
:::

::: exercise exr:gmat-blossom-run {level=2}
Esegui a mano l'@alg:gmat-blossom sul grafo con vertici $1, \dots, 9$ e archi $12$, $23$, $34$, $37$, $45$, $56$, $67$, $48$ e $89$. Parti dall'accoppiamento $\{45, 67, 89\}$. Nella coda chi entra per primo esce per primo; fai esaminare a ogni vertice i suoi vicini in ordine crescente. Registra ogni nuovo vertice dispari, ogni riduzione e ogni scambio. Alla fine trova la barriera $A$ e verifica l'@eq:gmat-tutte-berge con essa.
:::

::: exercise exr:gmat-cube-gallai {level=2}
Trova $\alpha$, $\beta$, $\nu$ e $\beta'$ per il cubo $Q_3$ e per il grafo di Petersen, e verifica il @thm:gmat-gallai-identities.
:::

::: exercise exr:gmat-factor-critical-condition {level=2}
Dimostra che un grafo $G$ è fattor-critico se e solo se $\operatorname{odd}(G - S) \le \lvert S \rvert - 1$ per ogni insieme non vuoto $S$ di vertici.
:::

::: exercise exr:gmat-tutte-berge-from-tutte {level=3}
Completa la dimostrazione del @thm:gmat-tutte-berge. Sia $d = \operatorname{def}(G)$, e sia $G'$ il grafo $G$ con $d$ nuovi vertici, ciascuno adiacente a tutti gli altri vertici. Dimostra che $G'$ soddisfa la condizione del @thm:gmat-tutte.
:::

::: exercise exr:gmat-factor-critical-ears {level=3}
Sia $H$ fattor-critico, e sia $P$ un'orecchia o un'orecchia chiusa di $H$ con un numero dispari di archi. Dimostra che $H \cup P$ è fattor-critico. Ciò completa la dimostrazione del @thm:gmat-factor-critical-ears.
:::

::: exercise exr:gmat-stability {level=3}
Dimostra il @lem:gmat-stability. Per $D(G - a) \subseteq D(G)$, prendi $v \in D(G - a)$, un accoppiamento massimo $M'$ di $G - a$ che non copre $v$, un vertice $b \in D(G)$ adiacente ad $a$, e un accoppiamento massimo $N$ di $G$ che non copre $b$. Studia la componente di $M' \mathbin{\triangle} N$ che contiene $b$.
:::

::: exercise exr:gmat-dulmage-mendelsohn {level=3}
Sia $G$ bipartito con parti $X$ e $Y$, e con gli insiemi $D$, $A$ e $C$.

1. Dimostra che $D$ è un insieme indipendente.
2. Dimostra che $A \cup (C \cap X)$ è una copertura di vertici con $\nu(G)$ vertici. Deduci il teorema di Kőnig (@thm:konig).
:::

::: exercise exr:gmat-nested-blossoms {level=3}
Dimostra che i vertici che l'@alg:gmat-blossom contrae in un unico vertice inducono un sottografo fattor-critico di $G$, anche quando il fiore contiene altri fiori [@edmonds1965]. Confronta con la parte 1 del @thm:gmat-gallai-edmonds.
:::

::: exercise exr:gmat-tutte-matrix {level=4}
Sia $G$ con vertici $1, \dots, n$. La sua matrice di Tutte $T$ ha $T_{ij} = x_{ij}$ e $T_{ji} = -x_{ij}$ per ogni arco $ij$ con $i < j$, con una variabile $x_{ij}$ per ogni arco, e $T_{ij} = 0$ altrimenti. Dimostra che $\det T$ non è il polinomio nullo se e solo se $G$ ha un accoppiamento perfetto [@tutte1947]. Abbina ogni permutazione che ha un ciclo dispari a quella che percorre al contrario uno dei suoi cicli dispari.
:::

::: exercise exr:gmat-anderson {level=4}
Dimostra il @thm:gmat-tutte dal teorema di Hall, come fece Anderson [@anderson1971]. Sia $G$ un grafo che soddisfa la condizione di Tutte, e sia $S$ un insieme massimale con $\operatorname{odd}(G - S) = \lvert S \rvert$. Dimostra che $G - S$ non ha componenti pari, che ogni componente dispari è fattor-critica, e che la condizione di Hall vale tra $S$ e le componenti dispari.
:::

::: exercise exr:gmat-blocks {level=4}
Dimostra che un grafo è fattor-critico se e solo se è connesso e ciascun suo blocco è fattor-critico [@lovasz1986].
:::
