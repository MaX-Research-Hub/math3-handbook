---
title: Foglie e induzione sugli alberi
source: content/D1-discrete-mathematics/11-trees/02-leaves.md
source_hash: "77876a12"
translator: agent
reviewed_by: ""
---

Un albero con molti vertici ha dei vertici alle sue estremità, dove non prosegue nulla. Queste foglie sono l'appiglio per le dimostrazioni per induzione: togli una foglia e ciò che resta è un albero più piccolo.

## Foglie

::: definition def:leaf (Foglia)
Una **foglia** di un grafo è un vertice di grado 1. Un vertice di un albero che non è una foglia è un [vertice interno]{.idx}.
:::

::: lean def:leaf
:::

::: proposition prop:tree-two-leaves (Due foglie)
Ogni albero con $n \ge 2$ vertici ha almeno due foglie.
:::

::: proof
Sia $(v_0, v_1, \dots, v_k)$ un cammino di lunghezza massima nell'albero $T$. Poiché $T$ è connesso e ha un arco, $k \ge 1$. Supponi che $v_k$ abbia un vicino $w \ne v_{k-1}$. Se $w$ sta sul cammino, diciamo $w = v_i$ con $i < k - 1$, allora $(v_i, v_{i+1}, \dots, v_k, v_i)$ è un ciclo, che un albero non ha. Se $w$ non sta sul cammino, allora $(v_0, \dots, v_k, w)$ è un cammino più lungo. Entrambi sono impossibili, quindi $\deg v_k = 1$. Allo stesso modo $\deg v_0 = 1$, e $v_0 \ne v_k$.
:::

::: lean prop:tree-two-leaves
:::

Una seconda dimostrazione è un conteggio. Per il @thm:handshake e con $m = n - 1$, i gradi hanno somma $2n - 2$. Ogni grado è almeno 1, poiché $T$ è connesso e $n \ge 2$. Se al più un grado fosse 1, la somma sarebbe almeno $1 + 2(n - 1) = 2n - 1$. Lo stesso conteggio dà di più: con $\ell$ foglie,
$$ \sum_{v} (\deg v - 2) = 2(n - 1) - 2n = -2 , $$ {#eq:tree-leaf-sum}
e ogni foglia contribuisce con $-1$ alla somma. Quindi il numero di foglie è
$$ \ell = 2 + \sum_{\deg v \ge 3} (\deg v - 2) . $$
Un albero ha esattamente due foglie quando non ha alcun vertice di grado 3 o più, cioè quando è un cammino. La @fig:tree-leaves mostra un albero con 7 foglie e un cammino di lunghezza massima.

::: figure fig:tree-leaves {fig=d1-tree-leaves width=0.6}
Un albero con 12 vertici. Le 7 foglie sono vuote. I gradi 3, 3, 4 e 3 dei quattro vertici di grado almeno 3 danno $2 + 1 + 1 + 2 + 1 = 7$. Un cammino di lunghezza massima, 5, è colorato, e i suoi due estremi sono foglie.
:::

## Induzione sugli alberi

::: proposition prop:tree-remove-leaf (Togliere una foglia)
Sia $T$ un albero con $n \ge 2$ vertici e sia $v$ una foglia. Allora $T - v$ è un albero con $n - 1$ vertici. Viceversa, se $T'$ è un albero e $w$ è un nuovo vertice unito a un vertice di $T'$, il risultato è un albero.
:::

::: proof
$T - v$ non ha cicli, poiché $T$ non ne ha. Siano $x$, $y$ vertici di $T - v$. Il cammino da $x$ a $y$ in $T$ non passa per $v$, poiché un vertice interno di un cammino ha due vicini su di esso e $v$ ne ha solo uno. Quindi il cammino sta in $T - v$, e $T - v$ è connesso. Per il viceversa, il nuovo grafo è connesso, e ha $n' + 1$ vertici e $n'$ archi quando $T'$ ha $n'$ vertici, quindi è un albero per il @thm:tree-characterizations.
:::

::: lean prop:tree-remove-leaf
:::

Quindi ogni albero si costruisce a partire da un vertice aggiungendo foglie una alla volta, e un enunciato su tutti gli alberi si può dimostrare per induzione su $n$. Il passo prende un albero $T$ con $n + 1$ vertici, toglie una foglia $v$, applica l'ipotesi induttiva all'albero $T - v$ e rimette $v$.

::: example ex:tree-two-colours (Un albero è bipartito)
Dimostriamo per induzione su $n$ che i vertici di un albero $T$ si possono colorare di bianco e di nero in modo che ogni arco unisca due colori. Per $n = 1$ non c'è nulla da fare. Per $n \ge 2$ sia $v$ una foglia con il vicino $u$. Colora $T - v$ per ipotesi induttiva, e da' a $v$ il colore che $u$ non ha. L'unico arco nuovo è $uv$, e unisce due colori.
:::

::: pitfall pit:tree-build-up (Togliere, non aggiungere)
Un passo induttivo che parte da un albero con $n$ vertici e aggiunge una foglia dimostra l'enunciato solo per gli alberi che questo passo costruisce. In questo caso sono tutti gli alberi, per la @prop:tree-remove-leaf, ma per altre classi di grafi lo stesso schema non funziona. Un passo sicuro parte da un oggetto arbitrario di dimensione $n + 1$ e lo rende più piccolo.
:::

::: check chk:tree-leaves
1. Un albero ha 3 vertici di grado 3, 2 vertici di grado 4, e tutti gli altri vertici sono foglie. Quante foglie ha, e quanti vertici?
2. Qual è il numero massimo di foglie di un albero con $n \ge 3$ vertici? Quali alberi lo raggiungono?
3. Dimostra che il centro della stella $K_{1,n-1}$ per $n \ge 3$ è l'unico vertice che non è una foglia.
:::
