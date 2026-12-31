---
title: Il teorema di Vizing
source: content/D3-graph-theory/06-edge-coloring/03-ecol-vizing.md
source_hash: "37751b99"
translator: agent
reviewed_by: ""
---

V. G. Vizing dimostrò nel 1964 che ogni grafo semplice soddisfa $\chi'(G) \le \Delta(G) + 1$ [@vizing1964]. Il teorema è enunciato in D1 (@thm:col-vizing). Lo dimostriamo con il ragionamento di J. Misra e D. Gries del 1992 [@misra1992], che è anche un algoritmo. Come nella @sec:ecol-konig, coloriamo gli archi uno alla volta, ora con i $\Delta + 1$ colori $1, \dots, \Delta + 1$. Ogni vertice ha al più $\Delta$ archi, quindi in ogni momento ogni vertice ha un colore libero. La difficoltà è che un colore libero in $u$ e un colore libero in $v$ possono non coincidere, e il ragionamento sul cammino di Kőnig non funziona senza i due lati.

## Ventagli

::: definition def:ecol-fan (Ventaglio di Vizing)
Sia $c$ una colorazione parziale degli archi di $G$ e sia $uv_0$ un arco senza colore. Un **ventaglio di Vizing** in $u$ è una successione $v_0, v_1, \dots, v_k$ di vicini distinti di $u$ tale che per $1 \le i \le k$ l'arco $uv_i$ ha un colore e questo colore è libero in $v_{i-1}$. Il ventaglio è *massimale* se nessun altro vicino di $u$ può essere aggiunto in coda.
:::

::: lean def:ecol-fan
:::

La @fig:ecol-fan mostra un ventaglio con $k = 2$. Un ventaglio massimale è facile da trovare. Si parte da $v_0$. Finché qualche arco $uw$ con $w$ non ancora nel ventaglio ha un colore libero nell'ultimo vertice, si aggiunge $w$.

::: figure fig:ecol-fan {fig=d3-ecol-fan width=0.5}
Un ventaglio $v_0, v_1, v_2$ in $u$, con quattro colori e $\Delta = 3$. L'arco $uv_0$ è tratteggiato: non ha ancora un colore. I numeri tra graffe sono i colori liberi. Il colore 1 di $uv_1$ è libero in $v_0$ e il colore 2 di $uv_2$ è libero in $v_1$. Il ventaglio è massimale, perché l'unico colore libero in $v_2$ è 1 e $uv_1$ è già nel ventaglio.
:::

Il ventaglio ci permette di spostare il colore mancante lungo la successione. Ogni arco del ventaglio prende il colore del successivo.

::: lemma lem:ecol-fan-rotation (Rotazione di un ventaglio) {lean="none: Mathlib has no partial edge colorings and no fans; the proof is long"}
Siano $v_0, \dots, v_k$ un ventaglio in $u$ e sia $d$ un colore libero in $u$ e in $v_k$. Assegna a $uv_{i-1}$ il vecchio colore di $uv_i$ per $1 \le i \le k$ e assegna a $uv_k$ il colore $d$. Il risultato è una colorazione parziale degli archi in cui $uv_0$ ha un colore e nessun altro arco guadagna o perde un colore.
:::

La @fig:ecol-rotation mostra una rotazione. L'@exr:ecol-rotation chiede di dimostrare il lemma: controlla i colori in $u$, in $v_0, \dots, v_{k-1}$ e in $v_k$.

::: figure fig:ecol-rotation {fig=d3-ecol-rotation width=0.85}
Una rotazione. Prima, il colore 4 è libero in $u$ e in $v_2$. Dopo, $uv_0$ ha il vecchio colore 1 di $uv_1$, $uv_1$ ha il vecchio colore 2 di $uv_2$ e $uv_2$ ha il colore 4.
:::

## Il teorema

Se un colore è libero in $u$ e nell'ultimo vertice di un ventaglio massimale, il lemma colora $uv_0$. Altrimenti uno scambio lungo un cammino rende prima libero un colore così.

::: theorem thm:ecol-misra-gries (Il passo di Misra-Gries) {lean="none: rests on the rotation of fans and the swap along alternating paths; the proof is long"}
Sia $G$ un grafo di grado massimo $\Delta$, sia $c$ una colorazione parziale degli archi di $G$ con $\Delta + 1$ colori e sia $uv_0$ un arco senza colore. Esiste allora una colorazione parziale degli archi con $\Delta + 1$ colori in cui gli archi colorati sono quelli di $c$ e l'arco $uv_0$.
:::

::: proof
Sia $F = v_0, \dots, v_k$ un ventaglio massimale in $u$. Sia $c_0$ un colore libero in $u$ e $d$ un colore libero in $v_k$. Se $d$ è libero in $u$, ruota $F$ con il @lem:ecol-fan-rotation.

Supponi ora che $d$ non sia libero in $u$ e sia $uw$ l'arco di colore $d$. Se $w$ non fosse in $F$, potrebbe essere aggiunto in coda, perché $d$ è libero in $v_k$. Quindi $w = v_{j+1}$ per un certo $j$ con $0 \le j < k$, e $d$ è libero in $v_j$ per la definizione di ventaglio. Sia $P$ il cammino $c_0 d$ da $u$. Inizia con l'arco $uv_{j+1}$. Scambia $c_0$ e $d$ lungo $P$. Ora $d$ è libero in $u$.

Lo scambio modifica solo gli archi di $P$ e solo i colori $c_0$ e $d$. Nessun arco del ventaglio ha il colore $c_0$, che è libero in $u$. Quindi l'unico arco del ventaglio che cambia è $uv_{j+1}$, che ora ha il colore $c_0$. Per i colori diversi da $c_0$ e $d$, i vertici in cui sono liberi non cambiano. Un vertice in cui $d$ era libero ha al più un arco di $P$, quindi è un estremo di $P$ oppure non sta su $P$. I due estremi di $P$ sono $u$ e un altro vertice. Ci sono due casi.

1. L'altro estremo di $P$ non è $v_j$. Allora $d$ è ancora libero in $v_j$ e $v_0, \dots, v_j$ è ancora un ventaglio, perché i suoi archi hanno mantenuto i loro colori. Ruotalo con il @lem:ecol-fan-rotation, con il colore $d$.
2. L'altro estremo di $P$ è $v_j$. Allora $v_k$ non è un estremo di $P$, perché $k \ne j$, quindi $d$ è ancora libero in $v_k$. Il cammino raggiunge $v_j$ con un arco di colore $c_0$, perché $d$ era libero in $v_j$. Dopo lo scambio questo arco ha colore $d$, quindi $c_0$ è libero in $v_j$. Così il nuovo colore $c_0$ di $uv_{j+1}$ è libero in $v_j$ e $v_0, \dots, v_k$ è ancora un ventaglio. Ruotalo con il colore $d$.
:::

La @fig:ecol-path-swap mostra il caso 1 con $j = 0$: il cammino da $u$ termina in $z$, il ventaglio si riduce a $v_0$ e la rotazione colora $uv_0$ con $d$.

::: figure fig:ecol-path-swap {fig=d3-ecol-path-swap width=0.85}
Lo scambio lungo il cammino per il ventaglio della @fig:ecol-fan. Il colore $c_0 = 3$ è libero in $u$ e $d = 1$ in $v_2$, ma $d$ non è libero in $u$. Lo scambio lungo il cammino $u v_1 y z$ rende libero $d$ in $u$. Ora $d$ è libero in $v_0$ e $uv_0$ prende il colore 1.
:::

::: theorem thm:ecol-vizing (Teorema di Vizing)
Ogni grafo semplice $G$ soddisfa $\Delta(G) \le \chi'(G) \le \Delta(G) + 1$.
:::

::: proof
La stima dal basso è l'@eq:col-index-lower. Per quella dall'alto, si parte senza nessun arco colorato e si applica il @thm:ecol-misra-gries una volta per ogni arco.
:::

::: lean thm:ecol-vizing
:::

La dimostrazione richiede un grafo semplice: il ventaglio usa vicini distinti di $u$, un arco per ciascuno. La @sec:ecol-multigraphs mostra che i multigrafi possono richiedere più colori.

## L'algoritmo

::: algorithm alg:ecol-misra-gries (L'algoritmo di Misra-Gries)
1. per ogni arco $uv$, in ordine: costruisci un ventaglio massimale $v_0 = v, v_1, \dots, v_k$ in $u$
2. sia $c_0$ un colore libero in $u$ e $d$ un colore libero in $v_k$; se $d$ non è libero in $u$, scambia $c_0$ e $d$ lungo il cammino $c_0 d$ da $u$
3. sia $v_w$ il primo vertice del ventaglio in cui $d$ è libero e tale che $v_0, \dots, v_w$ sia ancora un ventaglio
4. ruota $v_0, \dots, v_w$ e assegna a $uv_w$ il colore $d$
:::

La dimostrazione mostra che il passo 3 trova sempre un vertice. In `examples/D3/edgecolor` il programma chiama $c_0$ e $d$ con i nomi `a` e `b`.

```go file=examples/D3/edgecolor/edgecolor.go region=misragries
u := e[0]
fan := []int{e[1]} // a maximal fan at u that starts with the uncolored edge uv
for grown := true; grown; {
    grown = false
    last := fan[len(fan)-1]
    for _, w := range g.Neighbors(u) {
        if x := c[u][w]; x != 0 && free(g, c, last, x) && !contains(fan, w) {
            fan, grown = append(fan, w), true
            break
        }
    }
}
a := freeColor(g, c, u, k)               // free at u
b := freeColor(g, c, fan[len(fan)-1], k) // free at the last vertex of the fan
if !free(g, c, u, b) {
    swapPath(g, c, u, b, a) // now b is free at u
}
w := -1 // the first fan vertex with b free that ends a fan
for i := range fan {
    if i > 0 && !free(g, c, fan[i-1], c[u][fan[i]]) {
        break // the edge colors of the fan were changed by the swap
    }
    if free(g, c, fan[i], b) {
        w = i
        break
    }
}
if w < 0 {
    panic("no fan vertex with the color free") // the proof of Vizing's theorem excludes this
}
for i := 0; i < w; i++ { // rotate: each fan edge takes the color of the next
    x := c[u][fan[i+1]]
    c[u][fan[i]], c[fan[i]][u] = x, x
}
c[u][fan[w]], c[fan[w]][u] = b, b
```

Un ventaglio ha al più $\Delta$ vertici e un cammino al più $n$. Misra e Gries mostrarono che un passo richiede tempo $O(n)$ con tabelle opportune, quindi l'algoritmo richiede tempo $O(mn)$. I test eseguono `MisraGries` su 60 grafi casuali con fino a 200 vertici, e sul grafo di Petersen, su $K_9$, $K_{10}$ e sull'ipercubo $Q_5$. Ogni volta `Proper` controlla che il risultato sia una colorazione propria degli archi con $\Delta + 1$ colori.

L'algoritmo non decide se $\Delta$ colori bastino. Su un grafo bipartito può usare $\Delta + 1$ colori, mentre l'@alg:ecol-bipartite usa $\Delta$. La @sec:ecol-classes mostra che decidere è difficile.

::: check chk:ecol-vizing
1. Nella @fig:ecol-fan, perché $v_2$ non può essere il primo vertice dopo $v_0$ in un ventaglio?
2. Nella dimostrazione del @thm:ecol-misra-gries, perché il cammino $c_0 d$ da $u$ inizia con un arco di colore $d$?
3. Esegui a mano l'@alg:ecol-misra-gries sul cammino $P_3$ con i suoi due archi e su $K_3$.
:::
