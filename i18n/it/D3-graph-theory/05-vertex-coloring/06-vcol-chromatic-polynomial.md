---
title: Il polinomio cromatico
source: content/D3-graph-theory/05-vertex-coloring/06-vcol-chromatic-polynomial.md
source_hash: "8753db6d"
translator: agent
reviewed_by: ""
---

Nel 1912 G. D. Birkhoff contò le colorazioni proprie di una carta con $k$ colori [@birkhoff1912]. Sperava di dimostrare che il conteggio è positivo per $k = 4$. Il piano non funzionò, ma il conteggio ha una struttura ricca.

::: definition def:vcol-chromatic-polynomial (Polinomio cromatico)
Sia $G$ un grafo e $k \ge 0$ un intero. Indichiamo con $P(G, k)$ il numero di colorazioni proprie di $G$ con colori dell'insieme $\{1, \dots, k\}$. Non è necessario usare tutti i $k$ colori.
:::

::: lean def:vcol-chromatic-polynomial
:::

Quindi $\chi(G)$ è il più piccolo $k$ tale che $P(G, k) > 0$. Il grafo $\overline{K_n}$ senza archi ha $P(\overline{K_n}, k) = k^n$. Per $K_n$ i vertici prendono colori diversi uno dopo l'altro, quindi
$$ P(K_n, k) = k (k - 1) (k - 2) \cdots (k - n + 1) . $$
La ricorsione qui sotto mostra che per ogni $G$ il conteggio è un polinomio in $k$, di grado $n$. Lo chiamiamo **polinomio cromatico** di $G$, e scriviamo $P(G, x)$ per il suo valore in un numero reale $x$.

## Eliminazione e contrazione

Lo strumento fondamentale è una ricorsione sugli archi. Per un arco $e = uv$, il grafo $G/e$ è la contrazione del Capitolo 1: $u$ e $v$ diventano un unico vertice, adiacente a tutti i vicini di $u$ e di $v$. Di due archi che diventano paralleli se ne tiene uno solo.

::: theorem thm:vcol-deletion-contraction (Eliminazione e contrazione)
Per ogni arco $e$ di un grafo $G$,
$$ P(G, k) = P(G - e, k) - P(G / e, k) . $$ {#eq:vcol-deletion-contraction}
:::

::: proof
Sia $e = uv$. Le colorazioni proprie di $G - e$ si dividono in due gruppi. Nel primo gruppo, $u$ e $v$ hanno colori diversi. Queste sono le colorazioni proprie di $G$. Nel secondo gruppo, $u$ e $v$ hanno lo stesso colore. Una tale colorazione induce una colorazione propria di $G/e$, con il colore comune sul vertice fuso. Ogni colorazione propria di $G/e$ proviene da esattamente una colorazione di questo gruppo. Quindi $P(G - e, k) = P(G, k) + P(G/e, k)$.
:::

::: lean thm:vcol-deletion-contraction
:::

I grafi al secondo membro hanno meno archi. Un grafo senza archi ha $k^n$ colorazioni, quindi l'induzione sugli archi mostra che $P(G, k)$ è un polinomio in $k$. La @fig:vcol-deletion-contraction applica la ricorsione a $C_4$.

::: figure fig:vcol-deletion-contraction {fig=d3-vcol-deletion-contraction width=0.9}
Eliminazione e contrazione per (a) il ciclo $C_4$ con l'arco $e = uv$. (b) Il grafo $C_4 - e$ è un cammino con $k (k - 1)^3$ colorazioni proprie. (c) Il grafo $C_4 / e$ è un triangolo con $k (k - 1) (k - 2)$ colorazioni proprie.
:::

::: example ex:vcol-four-cycle (Il ciclo di lunghezza 4)
Dalla @fig:vcol-deletion-contraction,
$$ P(C_4, k) = k (k - 1)^3 - k (k - 1)(k - 2) = k (k - 1)(k^2 - 3k + 3) = k^4 - 4k^3 + 6k^2 - 3k . $$
Per $k = 2$ questo dà le due colorazioni che si alternano lungo il ciclo.
:::

::: proposition prop:vcol-tree-polynomial (Alberi e cicli) {lean="none: Mathlib has no chromatic polynomial, and the D3 count of colorings is a number, not a polynomial"}
Ogni albero $T$ con $n$ vertici ha $P(T, k) = k (k - 1)^{n-1}$. Per $n \ge 3$, il ciclo $C_n$ ha
$$ P(C_n, k) = (k - 1)^n + (-1)^n (k - 1) . $$ {#eq:vcol-cycle-polynomial}
:::

::: proof
Per un albero, si usa l'induzione su $n$. Il caso $n = 1$ è ovvio. Per $n \ge 2$, sia $v$ una foglia di $T$. Ogni colorazione propria di $T - v$ si estende in $k - 1$ modi, poiché $v$ deve evitare il colore del suo unico vicino. Quindi $P(T, k) = (k - 1) P(T - v, k)$.

Per il ciclo, si usa l'induzione su $n$. Per $n = 3$, $P(C_3, k) = k(k - 1)(k - 2) = (k - 1)^3 - (k - 1)$. Per $n \ge 4$, prendi un arco $e$ di $C_n$. Allora $C_n - e$ è un cammino con $n$ vertici, e $C_n / e$ è $C_{n-1}$. Per il @thm:vcol-deletion-contraction e per l'induzione,
$$ P(C_n, k) = k (k - 1)^{n-1} - (k - 1)^{n-1} - (-1)^{n-1} (k - 1) = (k - 1)^n + (-1)^n (k - 1) . $$
:::

Grafi diversi possono avere lo stesso polinomio: è il caso di tutti gli alberi con $n$ vertici.

## I coefficienti

::: proposition prop:vcol-polynomial-coefficients (I coefficienti) {lean="none: Mathlib has no chromatic polynomial, so its coefficients are not available"}
Sia $G$ un grafo con $n \ge 1$ vertici e $m$ archi, e scriviamo $P(G, k) = \sum_{i=0}^{n} c_i k^i$. Allora:

1. $c_n = 1$ e $c_{n-1} = -m$;
2. i coefficienti si alternano di segno: $(-1)^{n-i} c_i \ge 0$ per ogni $i$;
3. $c_0 = 0$.
:::

::: proof
Si usa l'induzione su $m$. Se $m = 0$, allora $P(G, k) = k^n$, e tutte e tre le affermazioni valgono. Sia $m \ge 1$ e sia $e$ un arco. Il grafo $G - e$ ha $n$ vertici e $m - 1$ archi. Il grafo $G/e$ ha $n - 1 \ge 1$ vertici e al più $m - 1$ archi. Per induzione, $P(G - e, k) = k^n - (m - 1) k^{n-1} + \dots$ e $P(G/e, k) = k^{n-1} - \dots$. Sottraendo come nell'@eq:vcol-deletion-contraction si ottiene $c_n = 1$ e $c_{n-1} = -(m - 1) - 1 = -m$.

Per i segni, il coefficiente di $k^i$ in $P(G - e, k)$ ha segno $(-1)^{n-i}$ oppure è nullo. Il coefficiente di $k^i$ in $P(G/e, k)$ ha segno $(-1)^{n-1-i}$ oppure è nullo, quindi il suo opposto ha segno $(-1)^{n-i}$ oppure è nullo. La somma di due numeri con lo stesso segno ha quel segno. Entrambi i termini costanti sono nulli, quindi $c_0 = 0$.
:::

Quindi il polinomio cromatico non ha radici negative. Per $x < 0$, ogni termine $c_i x^i$ ha segno $(-1)^{n-i} (-1)^i = (-1)^n$ oppure è nullo, e il termine $x^n$ non è nullo. Quindi $(-1)^n P(G, x) > 0$. Il numero di componenti connesse è il più piccolo $i$ tale che $c_i \ne 0$ (@exr:vcol-components).

Anche il valore in $-1$ conta qualcosa. Un'orientazione di $G$ è [aciclica]{.idx} se non ha cicli orientati.

::: theorem thm:vcol-stanley (Teorema di Stanley) {lean="none: needs the chromatic polynomial at a negative value and acyclic orientations, which Mathlib does not have"}
Per ogni grafo $G$ con $n$ vertici, $(-1)^n P(G, -1)$ è il numero di orientazioni acicliche di $G$.
:::

R. Stanley dimostrò questo risultato nel 1973 [@stanley1973]. Per $K_n$ il valore è $n!$, e un'orientazione aciclica di $K_n$ equivale a un ordine lineare dei suoi vertici.

## Calcolo del polinomio

::: algorithm alg:vcol-chromatic-polynomial (Polinomio cromatico per eliminazione e contrazione)
**Input:** un grafo con vertici $0, \dots, n - 1$, dato da una lista di archi.

**Output:** i coefficienti $c_0, \dots, c_n$ del suo polinomio cromatico.

1. Se non ci sono archi, restituisci $k^n$.
2. Altrimenti, prendi il primo arco $e = uv$. Calcola il polinomio di $G - e$ e il polinomio di $G/e$ per ricorsione.
3. Restituisci la differenza.
:::

Il programma `chrom` in `examples/D3/coloring` usa interi esatti. Per formare $G/e$, fonde $v$ in $u$ e dà all'ultimo vertice il numero $v$, rimasto libero.

```go file=examples/D3/coloring/coloring.go region=chrompoly
p := make([]*big.Int, n+1)
for i := range p {
    p[i] = new(big.Int)
}
if len(edges) == 0 { // n vertices and no edge: k^n
    p[n].SetInt64(1)
    return p
}
u, v := edges[0][0], edges[0][1]
rest := edges[1:]
// G / e: v merges into u, and the last vertex n-1 takes the number v
merged := [][2]int{}
seen := map[[2]int]bool{}
for _, e := range rest {
    a, b := e[0], e[1]
    if a == v {
        a = u
    }
    if b == v {
        b = u
    }
    if a == n-1 {
        a = v
    }
    if b == n-1 {
        b = v
    }
    f := [2]int{min(a, b), max(a, b)}
    if !seen[f] { // two edges to the same vertex become one
        seen[f] = true
        merged = append(merged, f)
    }
}
del, con := chrom(n, rest), chrom(n-1, merged)
for i := range del {
    p[i].Set(del[i])
    if i < len(con) {
        p[i].Sub(p[i], con[i]) // P(G) = P(G - e) - P(G / e)
    }
}
return p
```

Ogni chiamata genera due chiamate con un arco in meno, quindi il tempo è al più $2^m$ volte un polinomio. Il test confronta il risultato con un conteggio di tutte le colorazioni per $k \le 5$. Non è probabile che esista un metodo veloce, poiché il test $P(G, 3) > 0$ stabilisce se $G$ è 3-colorabile, un problema NP-completo.

La @fig:vcol-chromatic-poly traccia tre polinomi cromatici vicino agli interi piccoli.

::: figure fig:vcol-chromatic-poly {fig=d3-vcol-chromatic-poly width=0.75}
I polinomi cromatici di $C_4$, $C_5$ e $K_4 - e$ per $-0.3 \le k \le 2.8$. Tutti e tre si annullano per $k = 0$ e $k = 1$. I grafi $C_5$ e $K_4 - e$ richiedono tre colori, quindi i loro polinomi si annullano anche per $k = 2$. Il polinomio di $C_4$ è positivo per $k = 2$, poiché $C_4$ è bipartito.
:::

In questi termini, il teorema dei quattro colori [@appel1977] afferma che $P(G, 4) > 0$ per ogni grafo planare $G$.

::: check chk:vcol-chromatic-polynomial
1. Calcola $P(K_{1,3}, k)$ e $P(K_4 - e, k)$.
2. $k^4 - 3k^3 + 3k^2$ può essere un polinomio cromatico?
3. Trova il numero di orientazioni acicliche di $C_4$ dall'@ex:vcol-four-cycle.
:::
