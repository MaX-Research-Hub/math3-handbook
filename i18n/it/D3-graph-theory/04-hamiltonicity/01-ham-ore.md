---
title: Dirac e Ore
source: content/D3-graph-theory/04-hamiltonicity/01-ham-ore.md
source_hash: "20d97bee"
translator: agent
reviewed_by: ""
---

In D1 abbiamo definito un ciclo hamiltoniano come un ciclo che passa per tutti i vertici (@def:hamiltonian-cycle). Diamo un nome ai grafi che ne hanno uno, e ai cammini che fanno la stessa cosa senza il ritorno.

::: definition def:ham-hamiltonian-path (Cammini e grafi hamiltoniani)
Un **cammino hamiltoniano** di un grafo $G$ è un cammino che contiene ogni vertice di $G$. Un **grafo hamiltoniano** è un grafo dotato di un ciclo hamiltoniano. Un **grafo tracciabile** è un grafo dotato di un cammino hamiltoniano.
:::

::: lean def:ham-hamiltonian-path
:::

Un grafo hamiltoniano è tracciabile: basta togliere un arco del ciclo. Il viceversa non vale. Il cammino $P_n$ è tracciabile e per $n \ge 3$ non ha alcun ciclo. Le due domande sono vicine, e un trucco trasforma la seconda nella prima. Il *join* $G \vee K_1$ è il grafo $G$ con un nuovo vertice $y$ adiacente a ogni vertice di $G$.

::: proposition prop:ham-traceable (Cammini da cicli)
Un grafo $G$ con almeno due vertici è tracciabile se e solo se $G \vee K_1$ è hamiltoniano.
:::

::: proof
Sia $v_1, \dots, v_n$ un cammino hamiltoniano di $G$. Allora $y, v_1, \dots, v_n, y$ è un ciclo hamiltoniano di $G \vee K_1$. Viceversa, togli $y$ da un ciclo hamiltoniano di $G \vee K_1$. Ciò che resta è un cammino che passa per tutti i vertici di $G$.
:::

::: lean prop:ham-traceable
:::

## L'argomento dell'incrocio

La dimostrazione del teorema di Dirac in D1 ha un passaggio che fa il lavoro principale. Un cammino per certi vertici si chiude in un ciclo sugli stessi vertici quando i suoi due estremi hanno molti vicini. Isoliamo questo passaggio.

::: lemma lem:ham-crossing (Lemma dell'incrocio) {lean="none: the crossing argument on a Hamiltonian path is long; the D1 proof of Dirac's theorem has about 200 lines"}
Sia $G$ un grafo con $n \ge 3$ vertici e sia $v_1, \dots, v_n$ un cammino hamiltoniano di $G$. Se $v_1$ e $v_n$ non sono adiacenti e $\deg(v_1) + \deg(v_n) \ge n$, allora $G$ è hamiltoniano.
:::

::: proof
Sia $A$ l'insieme degli indici $i$ tali che $v_1 v_{i+1} \in E(G)$ e sia $B$ l'insieme degli indici $i$ tali che $v_i v_n \in E(G)$. Ogni vicino di $v_1$ è un $v_{i+1}$ con $1 \le i \le n - 2$, poiché $v_1 v_n$ non è un arco. Allo stesso modo, ogni vicino di $v_n$ è un $v_i$ con $2 \le i \le n - 1$. Quindi $A$ e $B$ sono sottoinsiemi di $\{1, \dots, n - 1\}$, con
$$ \lvert A \rvert + \lvert B \rvert = \deg(v_1) + \deg(v_n) \ge n > n - 1 . $$
Allora qualche indice $i$ appartiene a entrambi gli insiemi. Dunque $v_1 v_{i+1}$ e $v_i v_n$ sono archi, e
$$ v_1, v_2, \dots, v_i, v_n, v_{n-1}, \dots, v_{i+1}, v_1 $$
è un ciclo hamiltoniano.
:::

La @fig:ham-crossing mostra il conteggio. Gli archi uscenti da $v_1$ vanno sopra la retta e quelli uscenti da $v_n$ vanno sotto. Due di essi si incrociano sopra lo stesso intervallo $v_i v_{i+1}$, e il ciclo salta quell'intervallo.

::: figure fig:ham-crossing {fig=d3-ham-crossing width=0.8}
Il lemma dell'incrocio per $n = 9$. Il vertice $v_1$ ha come vicini $v_2, v_3, v_5, v_7, v_8$, quindi $A = \{1, 2, 4, 6, 7\}$. Il vertice $v_9$ ha come vicini $v_3, v_4, v_6, v_8$, quindi $B = \{3, 4, 6, 8\}$. L'indice $4$ appartiene a entrambi gli insiemi, e il ciclo usa $v_1 v_5$ e $v_4 v_9$ al posto dell'arco tratteggiato $v_4 v_5$.
:::

## Teorema di Ore

Dirac richiede un grado elevato in ogni vertice. Ore si accorse che alla dimostrazione servono gradi elevati solo ai due estremi del cammino, e questi estremi non sono adiacenti [@ore1960].

::: theorem thm:ham-ore (Teorema di Ore) {lean="none: rests on the crossing lemma"}
Sia $G$ un grafo con $n \ge 3$ vertici, e supponiamo che $\deg(u) + \deg(v) \ge n$ per ogni coppia di vertici $u$ e $v$ non adiacenti. Allora $G$ è hamiltoniano.
:::

::: proof
Supponiamo che $G$ non sia hamiltoniano. Aggiungi archi a $G$ uno alla volta finché il grafo resta non hamiltoniano, e sia $H$ il grafo finale. L'aggiunta di archi non abbassa alcun grado, quindi $H$ soddisfa anch'esso la condizione. Il grafo completo $K_n$ è hamiltoniano, quindi $H \ne K_n$. Siano $u$ e $v$ due vertici non adiacenti in $H$. Per la scelta di $H$, il grafo $H + uv$ ha un ciclo hamiltoniano, e tale ciclo usa l'arco $uv$. Togli da esso l'arco $uv$. Il risultato è un cammino hamiltoniano di $H$ da $u$ a $v$. Poiché $\deg_H(u) + \deg_H(v) \ge n$, il @lem:ham-crossing mostra che $H$ è hamiltoniano, una contraddizione.
:::

Il teorema di Dirac ne segue: se ogni grado è almeno $n/2$, allora ogni coppia ha somma dei gradi almeno $n$. La condizione di Ore è più debole. Prendi $K_{n-1}$ con $n \ge 5$ e aggiungi un vertice $x$ adiacente a due dei suoi vertici. Un vertice $w$ non adiacente a $x$ ha grado $n - 2$, quindi $\deg(x) + \deg(w) = n$. Il teorema di Ore si applica, mentre quello di Dirac no, poiché $\deg(x) = 2 < n/2$.

La soglia $n$ non può essere abbassata a $n - 1$. Prendi due grafi completi $K_{k+1}$ che condividono un vertice $w$. Il grafo ha $n = 2k + 1$ vertici. Due vertici non adiacenti appartengono a blocchi diversi e hanno ciascuno grado $k$, quindi la somma dei gradi è $2k = n - 1$. Il grafo ha un vertice di taglio $w$ e $G - w$ ha due componenti, quindi $G$ non ha un ciclo hamiltoniano per la @prop:conn-hamilton-components. L'@exr:ham-ore-edges usa il teorema di Ore per determinare il numero massimo di archi di un grafo senza cicli hamiltoniani.

Lo stesso metodo fornisce cammini hamiltoniani. Se $\deg(u) + \deg(v) \ge n - 1$ per ogni coppia di vertici non adiacenti, allora $G \vee K_1$ ha $n + 1$ vertici e le somme dei gradi in esso sono almeno $n + 1$. Il teorema di Ore e la @prop:ham-traceable mostrano che $G$ è tracciabile.

::: check chk:ham-ore
1. Il teorema di Ore si applica a $K_{3,3}$? A $K_{3,4}$?
2. Nella dimostrazione del @lem:ham-crossing, perché l'indice $i = n - 1$ non può appartenere ad $A$?
3. Aggiungi due vertici $x$ e $y$ a $K_5$, ciascuno adiacente agli stessi due vertici $a$ e $b$ di $K_5$. Il teorema di Ore si applica? Il grafo è hamiltoniano?
:::
