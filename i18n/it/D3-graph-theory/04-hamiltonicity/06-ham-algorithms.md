---
title: Algoritmi
source: content/D3-graph-theory/04-hamiltonicity/06-ham-algorithms.md
source_hash: "6295a637"
translator: agent
reviewed_by: ""
---

Non si conosce alcun test efficiente per un ciclo hamiltoniano. Il problema è NP-completo; è uno dei 21 problemi di Karp [@karp1972]. D12 Algoritmi e D14 Complessità computazionale spiegano cosa significa questo. Quindi le condizioni sufficienti di questo capitolo non possono avere un viceversa facile da verificare, a meno che P = NP. Questa sezione dà un algoritmo esatto molto più veloce di una ricerca su tutti gli ordinamenti, e un'euristica veloce per grafi densi.

## Programmazione dinamica su sottoinsiemi

Una ricerca su tutti gli ordinamenti dei vertici richiede un tempo proporzionale a $n!$. Bellman, e nello stesso anno Held e Karp, diedero un metodo basato sugli insiemi [@bellman1962; @held1962]. Fissa un vertice $0$. Per un insieme $S$ che contiene $0$ e un vertice $v \in S$, sia $R(S, v)$ vero quando qualche cammino da $0$ a $v$ ha insieme dei vertici esattamente $S$.

::: theorem thm:ham-held-karp (Bellman, Held e Karp) {lean="none: a statement about the running time of an algorithm"}
Il valore $R(\{0\}, 0)$ è vero, e per $\lvert S \rvert \ge 2$ e $v \in S - \{0\}$,
$$ R(S, v) = \bigvee_{w \in S - \{v\},\ wv \in E} R(S - \{v\}, w) . $$
Il grafo $G$ con $n \ge 3$ è hamiltoniano se e solo se $R(V, v)$ vale per qualche vicino $v$ di $0$. Il test richiede un tempo proporzionale a $2^n n^2$.
:::

::: proof
Un cammino da $0$ a $v \ne 0$ con insieme dei vertici $S$ è formato da un cammino da $0$ a un vicino $w$ di $v$ con insieme dei vertici $S - \{v\}$, seguito dall'arco $wv$. Questo dà la ricorrenza. Un ciclo hamiltoniano che passa per $0$ è un cammino da $0$ a un vicino $v$ di $0$ che passa per tutti i vertici, insieme all'arco $v0$. Ci sono $2^{n-1}$ insiemi $S$ e al più $n$ scelte di $v$, e ogni valore richiede al più $n$ passi.
:::

Il programma calcola i valori in avanti. Memorizza, per ogni insieme $S$ come maschera di bit, l'insieme degli estremi $v$ con $R(S, v)$ vero come seconda maschera di bit.

::: algorithm alg:ham-held-karp (Held-Karp)
1. poni $R(\{0\}) = \{0\}$
2. per gli insiemi $S$ che contengono $0$, in ordine crescente delle maschere: per ogni $v \in R(S)$ e ogni vicino $w \notin S$ di $v$, aggiungi $w$ a $R(S \cup \{w\})$
3. restituisci vero quando $R(V)$ contiene un vicino di $0$
:::

```go file=examples/D3/hamilton/hamilton.go region=heldkarp
reach := make([]uint32, 1<<n)
reach[1] = 1 // the path with the vertex 0 only
// the sets s that contain 0, in increasing order
for s := 1; s < 1<<n; s += 2 {
    for v := 0; v < n; v++ {
        if reach[s]>>v&1 == 0 {
            continue
        }
        for _, w := range g.Neighbors(v) {
            if s>>w&1 == 0 {
                reach[s|1<<w] |= 1 << w
            }
        }
    }
}
all := 1<<n - 1
end := -1
for _, v := range g.Neighbors(0) {
    if reach[all]>>v&1 == 1 {
        end = v // a Hamiltonian path from 0 to a neighbour of 0
    }
}
```

L'ordine delle maschere è corretto, poiché $S \cup \{w\}$ è un numero maggiore di $S$. La @fig:ham-held-karp mostra la tabella per un grafo piccolo. La funzione `HeldKarp` poi risale la tabella per recuperare un ciclo. Il test lo confronta con una ricerca a ritroso (*backtracking*) su grafi casuali con al più 11 vertici. La stessa ricorrenza con lunghezze al posto di valori di verità risolve il [problema del commesso viaggiatore]{.idx} in un tempo proporzionale a $2^n n^2$. Per quel problema, non si conosce alcun algoritmo con tempo $c^n$ per una costante $c < 2$.

::: figure fig:ham-held-karp {fig=d3-ham-held-karp width=0.75}
La tabella $R$ per il 5-ciclo $0 1 2 3 4$ con le corde $13$ e $24$. Una riga è un insieme $S$ che contiene $0$, e un punto nella colonna $v$ significa che $R(S, v)$ vale. L'ultima riga contiene i vicini $1$ e $4$ di $0$, quindi il grafo è hamiltoniano.
:::

## Rotazioni di Pósa

Per grafi grandi e densi, una ricerca casuale funziona bene. Sia $P = x_0 x_1 \dots x_k$ un cammino con estremo $v = x_k$. Se $v$ ha un vicino $x_i$ con $i < k - 1$, allora
$$ x_0 \dots x_i \, x_k x_{k-1} \dots x_{i+1} $$
è un cammino sugli stessi vertici con nuovo estremo $x_{i+1}$. Questa è una [rotazione]{.idx}, come nella dimostrazione del teorema di Dirac in D1 (@fig:dirac-rotation). Pósa usò le rotazioni per dimostrare che i grafi casuali con circa $c\, n \log n$ archi sono quasi certamente hamiltoniani [@posa1976].

::: algorithm alg:ham-posa (Euristica di Pósa)
1. inizia un cammino da un vertice casuale
2. ripeti: sia $v$ l'estremo del cammino. Se il cammino ha tutti gli $n$ vertici e $v$ è adiacente all'inizio, restituisci il ciclo
3. scegli un vicino casuale $w$ di $v$. Se $w$ non è nel cammino, estendi il cammino con $w$. Se $w$ è nel cammino e non è il vertice precedente a $v$, ruota in $w$
4. fermati dopo un numero fisso di passi
:::

```go file=examples/D3/hamilton/hamilton.go region=posa
path := []int{rng.IntN(n)}
pos := make([]int, n) // pos[v] is the place of v on the path, or -1
for v := range pos {
    pos[v] = -1
}
pos[path[0]] = 0
for ; steps > 0; steps-- {
    v := path[len(path)-1]
    if len(path) == n && g.HasEdge(v, path[0]) {
        return path // the path closes to a Hamiltonian cycle
    }
    nb := g.Neighbors(v)
    if len(nb) == 0 {
        return nil
    }
    w := nb[rng.IntN(len(nb))]
    switch {
    case pos[w] < 0: // extend the path by w
        pos[w] = len(path)
        path = append(path, w)
    case pos[w] < len(path)-2: // rotate: reverse the part after w
        slices.Reverse(path[pos[w]+1:])
        for i := pos[w] + 1; i < len(path); i++ {
            pos[path[i]] = i
        }
    }
}
return nil
```

L'euristica può fallire, quindi un risultato `nil` non dimostra nulla. Quando restituisce un ciclo, il ciclo è corretto, e il test lo controlla. Su 200 grafi casuali con $n$ tra 20 e 99 e probabilità di arco $0.3$, il test richiede almeno 190 cicli entro $100 n^2$ passi. Sul grafo di Petersen deve fallire, per il @thm:ham-petersen.

Perché le rotazioni aiutano? Fissa l'inizio $x_0$ di un cammino di lunghezza massima, e sia $R$ l'insieme degli estremi che le rotazioni possono raggiungere. Il lemma di Pósa afferma che $\lvert N(R) \rvert \le 2 \lvert R \rvert - 1$ (@exr:ham-posa-lemma). In un grafo dove ogni insieme piccolo ha molti vicini, $R$ deve essere grande. Allora una delle molte coppie di estremi è probabilmente un arco, che chiude il cammino in un ciclo.

::: check chk:ham-algorithms
1. Quanti valori $R(S, v)$ usa il @thm:ham-held-karp per $n = 20$? Confrontali con $19!$.
2. Ruota il cammino $1 2 3 4 5 6$ sull'arco $6 3$. Qual è il nuovo cammino?
3. Perché l'euristica salta il caso in cui $w$ è il vertice precedente a $v$?
:::
