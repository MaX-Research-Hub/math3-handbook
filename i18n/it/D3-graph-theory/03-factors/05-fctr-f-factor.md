---
title: Il teorema di Tutte sugli f-fattori
source: content/D3-graph-theory/03-factors/05-fctr-f-factor.md
source_hash: "d752bf53"
translator: agent
reviewed_by: ""
---

Un $k$-fattore richiede lo stesso grado in ogni vertice. Spesso però ogni vertice ha un grado voluto suo. Tutte ridusse questa domanda generale agli accoppiamenti perfetti.

## Gli $f$-fattori e il gadget

::: definition def:fctr-f-factor ($f$-fattore)
Sia $G$ un grafo e $f$ una funzione da $V(G)$ ai numeri interi non negativi. Un **$f$-fattore** di $G$ è un fattore $H$ di $G$ tale che $\deg_H(v) = f(v)$ per ogni vertice $v$.
:::

::: lean def:fctr-f-factor
:::

Un $k$-fattore è un $f$-fattore con $f(v) = k$ per ogni $v$. Se $f(v) > \deg_G(v)$ per un certo $v$, non esiste un $f$-fattore. Altrimenti il gadget di Tutte trasforma $G$ in un grafo $G_f$ come segue.

- Ogni vertice $v$ di grado $d$ diventa $d$ vertici *esterni*, uno per ogni arco in $v$, e $d - f(v)$ vertici *interni*.
- Ogni vertice interno di $v$ è adiacente a tutti i vertici esterni di $v$.
- Ogni arco $uv$ di $G$ unisce il vertice esterno di $u$ relativo a $uv$ al vertice esterno di $v$ relativo a $uv$.

La @fig:fctr-gadget mostra il gadget per un vertice.

::: figure fig:fctr-gadget {fig=d3-fctr-gadget width=0.6}
Primo riquadro: un vertice $v$ con quattro archi e $f(v) = 2$. Secondo riquadro: il suo gadget, con quattro vertici esterni $o_1, \dots, o_4$ e $4 - 2 = 2$ vertici interni (cerchietti vuoti). I vertici interni prendono $o_1$ e $o_3$ nell'accoppiamento. I vertici $o_2$ e $o_4$ devono essere accoppiati lungo i loro archi, quindi $v$ mantiene i due archi $e_2$ ed $e_4$.
:::

::: theorem thm:fctr-gadget (Gadget di Tutte) {lean="none: Mathlib has no f-factors; the gadget graph and its matchings are a long proof"}
Sia $f(v) \le \deg_G(v)$ per ogni vertice $v$. Allora $G$ ha un $f$-fattore se e solo se $G_f$ ha un accoppiamento perfetto.
:::

::: proof
Sia $H$ un $f$-fattore. Per ogni arco di $H$, accoppia tra loro i suoi due vertici esterni. Per ogni vertice $v$ restano così $\deg_G(v) - f(v)$ vertici esterni di $v$ liberi, tanti quanti i vertici interni di $v$. Ogni vertice interno è adiacente a tutti loro, quindi possiamo accoppiarli. Il risultato è un accoppiamento perfetto di $G_f$.

Viceversa, sia $N$ un accoppiamento perfetto di $G_f$. I vicini di un vertice interno di $v$ sono vertici esterni di $v$, quindi i vertici interni di $v$ occupano $\deg_G(v) - f(v)$ vertici esterni di $v$. Gli altri $f(v)$ vertici esterni di $v$ sono accoppiati lungo gli archi di $G$. Sia $H$ l'insieme degli archi di $G$ i cui due vertici esterni sono accoppiati tra loro. Allora ogni vertice $v$ appartiene a esattamente $f(v)$ archi di $H$, quindi $H$ è un $f$-fattore.
:::

Il gadget ha $\sum_v (2 \deg_G(v) - f(v)) = 4m - \sum_v f(v)$ vertici. Quindi l'algoritmo dei fiori decide in tempo polinomiale se $G$ ha un $f$-fattore e, in caso affermativo, lo trova.

::: algorithm alg:fctr-f-factor (Un $f$-fattore con il gadget)
1. se $f(v) > \deg_G(v)$ per un certo $v$, restituisci che non esiste un $f$-fattore
2. costruisci il gadget $G_f$
3. trova un accoppiamento massimo $N$ di $G_f$ con l'@alg:gmat-blossom
4. se $N$ non è perfetto, restituisci che non esiste un $f$-fattore
5. restituisci gli archi $uv$ di $G$ i cui due vertici esterni sono accoppiati tra loro in $N$
:::

La funzione `FFactor` in `examples/D3/factors` costruisce il gadget come segue. L'array `end` contiene i due vertici esterni di ogni arco.

```go file=examples/D3/factors/factors.go region=gadget
edges := g.Edges()
outer := make([][]int, g.N()) // outer[v] lists the outer vertices of v
end := make([][2]int, len(edges))
size := 0
for i, e := range edges {
    for s, v := range e {
        end[i][s] = size
        outer[v] = append(outer[v], size)
        size++
    }
}
var inner [][]int
for v := range outer {
    k := len(outer[v]) - f[v] // the number of inner vertices of v
    if k < 0 {
        return nil // f(v) is larger than the degree of v
    }
    for ; k > 0; k-- {
        inner = append(inner, append([]int{size}, outer[v]...))
        size++
    }
}
h := graphs.New(size)
for _, e := range end {
    _ = h.AddEdge(e[0], e[1])
}
for _, in := range inner {
    for _, x := range in[1:] {
        _ = h.AddEdge(in[0], x)
    }
}
```

Poi `blossom.Max` trova un accoppiamento del gadget, e gli archi con i due vertici esterni accoppiati tra loro formano il fattore. Il test confronta `FFactor` con una ricerca su tutti gli insiemi di archi su 1500 grafi casuali con al più 8 vertici, con valori casuali di $f$. Trova anche un 1-fattore del grafo di Petersen.

## Il teorema dell'$f$-fattore

Il teorema di Tutte applicato a $G_f$ dà una condizione su $G$ stesso. Per un insieme $X$ di vertici poni $f(X) = \sum_{v \in X} f(v)$. Per insiemi disgiunti $S$ e $T$, chiama una componente $C$ di $G - S - T$ *dispari* quando $f(C)$ più il numero di archi tra $C$ e $T$ è dispari, e sia $q(S, T)$ il numero delle componenti dispari.

::: theorem thm:fctr-f-factor (Teorema dell'$f$-fattore di Tutte) {lean="none: Tutte's f-factor theorem is not in Mathlib; the proof is long"}
Un grafo $G$ ha un $f$-fattore se e solo se
$$ f(S) - f(T) + \sum_{v \in T} \deg_{G - S}(v) - q(S, T) \ge 0 $$
per tutti gli insiemi disgiunti $S$ e $T$ di vertici.
:::

Per $f(v) = 1$ per ogni $v$ e $T = \emptyset$, la condizione dice $\lvert S \rvert \ge \operatorname{odd}(G - S)$. Questo è il teorema di Tutte. Non dimostriamo il caso generale. La breve dimostrazione di Tutte applica il teorema di Tutte a $G_f$ con una scelta attenta dell'insieme [@tutte1954]; vedi anche [@lovasz1986] e [@akiyama2011].

## Successioni di gradi

Un grafo semplice con gradi $d_1, \dots, d_n$ è un $f$-fattore di $K_n$ con $f(v_i) = d_i$. Per $K_n$ la condizione del @thm:fctr-f-factor assume una forma semplice. Erdős e Gallai l'hanno trovata per primi, con altri metodi.

::: theorem thm:fctr-erdos-gallai (Erdős e Gallai) {lean="none: the Erdős-Gallai theorem is not in Mathlib; the proof is long"}
Siano $d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ interi. Sono i gradi di un grafo semplice se e solo se $d_1 + \dots + d_n$ è pari e per ogni $k = 1, \dots, n$
$$ \sum_{i \le k} d_i \le k(k - 1) + \sum_{i > k} \min(d_i, k) . $$
:::

La necessità è un conteggio. I $k$ vertici di grado maggiore hanno in tutto al più $k(k - 1)$ estremi negli archi tra loro. Da ogni altro vertice $v_i$ arrivano a loro al più $\min(d_i, k)$ archi. La sufficienza segue dal @thm:fctr-f-factor per $K_n$, dove $S$ contiene i vertici di grado grande e $T$ quelli di grado piccolo.

La successione $3, 3, 3, 1$ ha somma pari, ma per $k = 2$ la condizione diventa $6 \le 2 + 2 + 1$, che è falsa. Quindi nessun grafo semplice ha questi gradi. Infatti i tre vertici di grado 3 sarebbero adiacenti a tutti gli altri vertici, e l'ultimo vertice avrebbe grado 3.

::: check chk:fctr-f-factor
1. Quanti vertici ha $G_f$ quando $G$ è il grafo di Petersen e $f(v) = 1$ per ogni $v$?
2. Che cos'è $G_f$ quando $f(v) = \deg_G(v)$ per ogni $v$? Quale $f$-fattore dà?
3. $4, 4, 4, 1, 1$ è la successione di gradi di un grafo semplice?
:::
