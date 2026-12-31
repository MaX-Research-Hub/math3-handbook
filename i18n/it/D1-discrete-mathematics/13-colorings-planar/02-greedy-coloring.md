---
title: L'algoritmo goloso e la stima Δ + 1
source: content/D1-discrete-mathematics/13-colorings-planar/02-greedy-coloring.md
source_hash: "82c5c29c"
translator: agent
reviewed_by: ""
---

Per una stima dall'alto basta una sola colorazione, e il modo più semplice per trovarla è colorare i vertici uno alla volta senza tornare indietro. Questa è la **colorazione golosa**: ogni vertice, quando arriva il suo turno, prende il più piccolo colore che nessuno dei suoi vicini già colorati ha.

## L'algoritmo

Indichiamo con $\Delta(G)$ il grado massimo di un vertice di $G$. I vertici vengono presi in un ordine $v_1, v_2, \dots, v_n$ fissato in anticipo, e i colori sono gli interi positivi.

::: algorithm alg:greedy-coloring (Colorazione golosa)
In ingresso: un grafo $G$ e un ordine $v_1, \dots, v_n$ dei suoi vertici.

1. per $i$ da 1 a $n$:
2. $\quad$ sia $U$ l'insieme dei colori dei vicini di $v_i$ tra $v_1, \dots, v_{i-1}$
3. $\quad$ $c(v_i) \gets$ il più piccolo intero positivo che non appartiene a $U$
4. restituisci $c$
:::

::: lean alg:greedy-coloring
:::

Nella versione Go che segue, i vertici e i colori sono numerati a partire da 0. Un vertice di grado $d$ ha al più $d$ vicini colorati, quindi uno dei colori $0, \dots, d$ è libero, e lo slice `used` ha $d + 1$ posizioni.

```go file=examples/D1/coloring/coloring.go region=greedy
c := make([]int, g.N())
for v := range c {
    c[v] = -1 // not colored yet
}
for _, v := range order {
    used := make([]bool, g.Degree(v)+1) // colors 0..deg(v) suffice
    for _, u := range g.Neighbors(v) {
        if c[u] >= 0 && c[u] < len(used) {
            used[c[u]] = true
        }
    }
    k := 0
    for used[k] { // the least free color
        k++
    }
    c[v] = k
}
return c
```

::: theorem thm:greedy-bound (Stima della colorazione golosa)
Per ogni ordine dei vertici, l'@alg:greedy-coloring restituisce una colorazione di $G$ con al più $\Delta(G) + 1$ colori. In particolare $\chi(G) \le \Delta(G) + 1$.
:::

::: proof
Quando l'algoritmo colora $v_i$, assegna a $v_i$ un colore che nessun vicino precedente possiede. Prendi un arco $v_i v_j$ con $i < j$. Quando $v_j$ viene colorato, $v_i$ è un vicino precedente, quindi $c(v_j) \ne c(v_i)$. Quindi $c$ è una colorazione. L'insieme $U$ nel passo 2 ha al più $\deg(v_i) \le \Delta(G)$ elementi, quindi uno dei numeri $1, \dots, \Delta(G) + 1$ non appartiene a $U$, e il più piccolo colore libero è al più $\Delta(G) + 1$.
:::

::: lean thm:greedy-bound
:::

L'uguaglianza vale per il grafo completo $K_n$, che ha $\Delta = n - 1$ e $\chi = n$. Per molti grafi la stima è lontana dalla verità: una stella con $n - 1$ foglie ha $\Delta = n - 1$ e $\chi = 2$.

## L'ordine conta

Il risultato della colorazione golosa dipende dall'ordine, come mostra la @fig:greedy-order.

::: figure fig:greedy-order {fig=d1-greedy-order width=1.0}
Il grafo a corona su otto vertici: $a_i$ è unito a $b_j$ quando $i \ne j$. I piccoli numeri grigi indicano l'ordine dei vertici. (a) Nell'ordine $a_1, b_1, a_2, b_2, \dots$ ogni coppia $a_i, b_i$ riceve un nuovo colore, e la colorazione golosa usa 4 colori. (b) Nell'ordine $a_1, \dots, a_4, b_1, \dots, b_4$ la colorazione golosa usa 2 colori.
:::

::: example ex:col-crown (Il grafo a corona)
Il grafo a corona su $2m$ vertici ha i vertici $a_1, \dots, a_m$ e $b_1, \dots, b_m$, e un arco $a_i b_j$ per ogni $i \ne j$. È bipartito, quindi il suo numero cromatico è 2. Nell'ordine $a_1, b_1, a_2, b_2, \dots, a_m, b_m$ l'algoritmo goloso assegna ad $a_i$ e $b_i$ il colore $i$. Per vederlo, supponi che valga per le coppie precedenti a $i$. Allora $a_i$ vede i colori $1, \dots, i - 1$ su $b_1, \dots, b_{i-1}$, quindi prende $i$, e $b_i$ vede gli stessi colori su $a_1, \dots, a_{i-1}$ e prende anch'esso $i$. Quindi la colorazione golosa usa $m$ colori dove ne bastano 2.
:::

::: proposition prop:col-good-order (Esiste un buon ordine)
Ogni grafo $G$ ammette un ordine dei suoi vertici per il quale l'@alg:greedy-coloring usa esattamente $\chi(G)$ colori.
:::

::: proof
Sia $k = \chi(G)$ e fissa una colorazione $c$ con $k$ colori. Ordina i vertici in modo che tutti i vertici di colore 1 rispetto a $c$ vengano per primi, poi tutti quelli di colore 2, e così via. Dimostriamo che l'algoritmo goloso assegna a ogni vertice $v$ un colore al più $c(v)$. Supponi che ciò valga per tutti i vertici precedenti a $v$ e sia $c(v) = j$. I vicini di $v$ colorati prima di $v$ hanno colori $c$ minori di $j$, poiché la classe di $v$ è un insieme indipendente. Per ipotesi, l'algoritmo goloso ha assegnato loro colori in $\{1, \dots, j - 1\}$. Quindi al più $j - 1$ colori sono bloccati per $v$ e il colore libero più piccolo è al più $j$. Così l'algoritmo goloso usa al più $k$ colori e non può usarne meno, poiché $k = \chi(G)$.
:::

::: lean prop:col-good-order
:::

La dimostrazione non è utile in pratica, poiché parte da una colorazione ottima, e non si conosce alcun metodo rapido che trovi il numero cromatico di ogni grafo. Possiamo solo provare ordini che tendono a funzionare bene.

## L'ordine di Welsh-Powell

Un vertice di grado grande è difficile da colorare in ritardo, quando molti dei suoi vicini hanno già un colore. D. Welsh e M. Powell [@welsh1967] hanno proposto di colorare i vertici in ordine di grado decrescente.

```go file=examples/D1/coloring/coloring.go region=welshpowell
order := make([]int, g.N())
for v := range order {
    order[v] = v
}
slices.SortStableFunc(order, func(u, v int) int {
    return g.Degree(v) - g.Degree(u) // larger degree first
})
return order
```

::: proposition prop:col-welsh-powell (Stima di Welsh-Powell)
Siano i vertici ordinati in modo che $\deg(v_1) \ge \deg(v_2) \ge \dots \ge \deg(v_n)$. Allora la colorazione golosa in questo ordine usa al più
$$ \max_{1 \le i \le n} \min\bigl(\deg(v_i) + 1, \; i\bigr) $$ {#eq:col-welsh-powell}
colori. Quindi $\chi(G)$ è al più questo numero.
:::

::: proof
Quando $v_i$ viene colorato, l'insieme $U$ del passo 2 ha al più $\deg(v_i)$ elementi e anche al più $i - 1$ elementi, poiché solo $i - 1$ vertici vengono prima di $v_i$. Quindi $c(v_i) \le \min(\deg(v_i), i - 1) + 1$, che è il termine corrispondente a $i$ nell'@eq:col-welsh-powell.
:::

::: lean prop:col-welsh-powell
:::

Questa stima non è mai peggiore di $\Delta(G) + 1$, ed è migliore quando pochi vertici hanno grado grande. Per la ruota $W_5$ i gradi sono $5, 3, 3, 3, 3, 3$, i termini sono $1, 2, 3, 4, 4, 4$, e la stima è 4, che è $\chi(W_5)$. L'@exr:col-random-orders prova molti ordini casuali.

::: pitfall pit:col-greedy-optimal (La colorazione golosa dà una stima dall'alto, non la risposta)
Quando la colorazione golosa usa 5 colori, non ne segue che $\chi(G) = 5$: la colorazione golosa dà solo una stima dall'alto. Per dimostrare che $\chi(G) \ge 5$ serve un ragionamento separato, come una clique di dimensione 5.
:::

::: check chk:col-greedy
1. Esegui la colorazione golosa sul cammino con vertici $1, 2, 3, 4$ (archi $12, 23, 34$) nell'ordine $1, 4, 2, 3$. Quanti colori usa? Da' un ordine che usa 2 colori.
2. Che cosa dà il @thm:greedy-bound per il grafo di Petersen, in cui ogni vertice ha grado 3?
3. Un grafo ha i gradi $6, 6, 2, 2, 2, 2, 2, 2$. Quale stima dà l'@eq:col-welsh-powell?
:::
