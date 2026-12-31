---
title: Stime e degenerazione
source: content/D3-graph-theory/05-vertex-coloring/01-vcol-degeneracy.md
source_hash: "f1799e2c"
translator: agent
reviewed_by: ""
---

Richiamiamo le stime di D1. Per ogni grafo $G$ con $n$ vertici,
$$ \omega(G) \le \chi(G) \qquad \text{e} \qquad \frac{n}{\alpha(G)} \le \chi(G) \le \Delta(G) + 1 . $$ {#eq:vcol-bounds}
Le stime dal basso derivano dalla @prop:col-lower-bounds, mentre la stima dall'alto deriva dalla colorazione golosa in un ordine qualsiasi (@thm:greedy-bound). La stima dall'alto usa il grado massimo, per cui un solo vertice di grado elevato la rende debole. Una stella $K_{1,n}$ ha $\Delta = n$ e $\chi = 2$. Una stima migliore guarda l'ordine in cui la colorazione golosa assegna i colori ai vertici.

## Degenerazione

La colorazione golosa assegna a ogni vertice il colore più basso che i vicini che lo precedono non usano. Quindi un vertice con al più $d$ vicini precedenti riceve un colore al più $d + 1$. Vogliamo un ordine in cui ogni vertice abbia pochi vicini precedenti.

::: definition def:vcol-degenerate (Grafo degenere e numero di colorazione)
Sia $d \ge 0$. Un grafo $G$ è $d$-degenere, cioè un **grafo degenere** con stima $d$, se ogni sottografo di $G$ con almeno un vertice ha un vertice di grado al più $d$. La [degenerazione]{.idx} di $G$ è il più piccolo $d$ per cui $G$ è $d$-degenere. Il **numero di colorazione** $\operatorname{col}(G)$ è il più piccolo $k$ per cui i vertici di $G$ hanno un ordine in cui ogni vertice ha meno di $k$ vicini prima di sé.
:::

::: lean def:vcol-degenerate
:::

Una foresta è 1-degenere, poiché ogni foresta con un arco ha una foglia. Un grafo $d$-regolare non è $(d-1)$-degenere, poiché l'intero grafo ha grado minimo $d$. Nella definizione basta controllare i [[induced-subgraph|sottografi indotti]]: i gradi in un sottografo $H$ non superano quelli in $G[V(H)]$. Quindi la degenerazione è il valore massimo di $\delta(H)$ sui sottografi indotti $H$ di $G$.

L'ordine richiesto dal numero di colorazione si costruisce partendo dalla fine. Prendi un vertice di grado minimo e mettilo per ultimo. Toglilo, prendi un vertice di grado minimo in ciò che resta, e mettilo subito prima dell'ultimo. Continua finché non resta nessun vertice.

::: algorithm alg:vcol-smallest-last (Ordine con il più piccolo per ultimo)
1. sia $H = G$, e sia $i = n$
2. finché $H$ ha un vertice: scegli un vertice $v$ di grado minimo in $H$, poni $v_i = v$, togli $v$ da $H$ e decrementa $i$ di 1
3. restituisci l'ordine $v_1, \dots, v_n$, e il grado massimo che un vertice scelto aveva al momento della scelta
:::

Il programma `Degeneracy` in `examples/D3/coloring` segue questi passi. Mantiene i gradi dei vertici rimanenti e aggiorna i gradi dei vicini dopo ogni rimozione.

```go file=examples/D3/coloring/coloring.go region=degeneracy
n := g.N()
deg := g.Degrees()
gone := make([]bool, n)
order = make([]int, n)
for i := n - 1; i >= 0; i-- {
    v := -1 // a vertex of least degree among those left
    for u := 0; u < n; u++ {
        if !gone[u] && (v < 0 || deg[u] < deg[v]) {
            v = u
        }
    }
    d = max(d, deg[v])
    gone[v] = true
    order[i] = v
    for _, w := range g.Neighbors(v) {
        if !gone[w] {
            deg[w]--
        }
    }
}
return order, d
```

La ricerca di $v$ richiede $n$ passi, quindi il programma ha tempo $O(n^2 + m)$. Raccogliendo i vertici in gruppi secondo il grado si arriva a tempo $O(n + m)$.

::: theorem thm:vcol-szekeres-wilf (Szekeres e Wilf) {lean="none: the smallest-last order is an algorithm, and its link to induced subgraphs is a long proof"}
Sia $G$ un grafo con almeno un vertice e sia $d$ il grado massimo che un vertice ha al momento in cui l'@alg:vcol-smallest-last lo sceglie. Allora $d = \max_H \delta(H)$, sui sottografi indotti $H$ di $G$. Ogni vertice ha al più $d$ vicini prima di sé nell'ordine, e
$$ \chi(G) \le \operatorname{col}(G) = 1 + \max_{H} \delta(H) . $$ {#eq:vcol-szekeres-wilf}
:::

::: proof
Sia $d_v$ il grado di $v$ al momento in cui l'algoritmo sceglie $v$, e sia $d$ il massimo tra i $d_v$. In quel momento, i vertici rimasti sono $v$ e quelli che precedono $v$ nell'ordine. Quindi $d_v$ è il numero di vicini di $v$ che vengono prima di $v$. Ogni vertice ha al più $d$ vicini precedenti, quindi $\operatorname{col}(G) \le d + 1$.

L'insieme dei vertici rimasti al momento in cui viene scelto $v$ induce un sottografo $H$ con $\delta(H) = d_v$, poiché $v$ ha grado minimo in $H$. Quindi $d \le \max_H \delta(H)$.

Ora prendi un ordine qualsiasi e un sottografo indotto $H$ qualsiasi. Sia $u$ l'ultimo vertice di $H$ nell'ordine. Tutti i $\deg_H(u) \ge \delta(H)$ vicini di $u$ in $H$ vengono prima di $u$. Quindi ogni ordine ha un vertice con almeno $\max_H \delta(H)$ vicini precedenti, e $\operatorname{col}(G) \ge 1 + \max_H \delta(H) \ge d + 1$. I tre numeri sono uguali. Infine, la colorazione golosa in un ordine con meno di $k$ vicini precedenti per ogni vertice usa al più $k$ colori, quindi $\chi(G) \le \operatorname{col}(G)$.
:::

La @fig:vcol-degeneracy mostra l'ordine per un grafo piccolo. Il grafo ha un sottografo di grado minimo 2, un triangolo, e nessun sottografo di grado minimo 3. Quindi è 2-degenere, e la colorazione golosa nell'ordine usa tre colori.

::: figure fig:vcol-degeneracy {fig=d3-vcol-degeneracy width=1.0}
L'ordine con il più piccolo per ultimo di un grafo 2-degenere su sette vertici. (a) L'indice di ogni vertice dà la sua posizione nell'ordine, e i numeri nei dischi sono i colori della colorazione golosa. (b) I vertici nell'ordine, con ogni arco disegnato come una curva sopra la retta. Nessun vertice ha più di due archi verso i vertici che lo precedono.
:::

Questa stima non è mai peggiore di quella golosa, poiché $\delta(H) \le \Delta(G)$. Per una stella dà 2, il valore esatto. I grafi planari sono 5-degeneri, perché ogni grafo planare ha un vertice di grado al più 5, e quindi per essi $\chi \le 6$. Questa è la @prop:col-six-colors.

::: example ex:vcol-degeneracy-values (Alcune degenerazioni)
1. Un albero con almeno due vertici ha degenerazione 1, quindi $\operatorname{col} = 2 = \chi$.
2. Il cubo $Q_3$ è 3-regolare, quindi la sua degenerazione è 3 e $\operatorname{col}(Q_3) = 4$, mentre $\chi(Q_3) = 2$.
3. Il grafo bipartito completo $K_{m,n}$ con $m \le n$ ha degenerazione $m$. Un sottografo con $a$ vertici nel lato piccolo e $b$ nel lato grande ha grado minimo al più $\min(a, b) \le m$.
:::

Quindi $\operatorname{col}(G)$ può essere molto maggiore di $\chi(G)$, ma è facile da calcolare.

## Grafi di intervalli

Per alcuni grafi un buon ordine dà il numero cromatico esatto. Il primo esempio viene dalla preparazione degli orari.

::: definition def:vcol-interval (Grafo di intervalli)
Un **grafo di intervalli** è un grafo i cui vertici sono intervalli chiusi $[a_v, b_v]$ della retta reale; due di essi sono adiacenti quando si intersecano.
:::

::: lean def:vcol-interval
:::

Due lezioni che si sovrappongono nel tempo hanno bisogno di aule diverse, quindi il numero minimo di aule è il numero cromatico del grafo di intervalli.

::: proposition prop:vcol-interval (I grafi di intervalli richiedono $\omega$ colori) {lean="none: Mathlib has no interval graphs and no greedy coloring in a given order"}
Ordina gli intervalli di un grafo di intervalli $G$ per i loro estremi sinistri. La colorazione golosa in questo ordine usa $\omega(G)$ colori, quindi $\chi(G) = \omega(G)$.
:::

::: proof
Sia $I = [a, b]$ un intervallo, e sia $J = [a', b']$ un vicino precedente. Allora $a' \le a$, e $J$ interseca $I$, quindi $b' \ge a$. Dunque $J$ contiene il punto $a$. Tutti i vicini precedenti di $I$ contengono $a$, e così anche $I$. Gli intervalli che condividono un punto sono adiacenti a due a due, quindi $I$ e i suoi vicini precedenti formano una clique. I vertici di questa clique sono al più $\omega(G)$, quindi $I$ ha al più $\omega(G) - 1$ vicini precedenti e riceve un colore al più $\omega(G)$. Con l'@eq:vcol-bounds, $\chi(G) = \omega(G)$.
:::

I sottografi indotti di un grafo di intervalli sono grafi di intervalli, quindi anch'essi richiedono esattamente $\omega$ colori. La Sezione 5.7 dà un nome a questa proprietà.

::: check chk:vcol-degeneracy
1. Quanto valgono la degenerazione e il numero di colorazione di $K_n$, della ruota $W_n$ e del grafo di Petersen?
2. Un grafo ha $n$ vertici ed è $d$-degenere. Perché ha al più $dn$ archi?
3. Cinque lezioni si svolgono negli intervalli $[1, 4]$, $[2, 6]$, $[3, 5]$, $[5, 8]$ e $[7, 9]$. Di quante aule hanno bisogno?
:::
