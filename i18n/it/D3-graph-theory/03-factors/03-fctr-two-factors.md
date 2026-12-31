---
title: 2-fattori
source: content/D3-graph-theory/03-factors/03-fctr-two-factors.md
source_hash: "9a05bb05"
translator: agent
reviewed_by: ""
---

Un grafo regolare di grado pari può avere un numero dispari di vertici, e allora non ha 1-fattori. Un 2-fattore non ha questo ostacolo. Petersen dimostrò che ogni grafo regolare di grado pari ha un 2-fattore. La sua idea unisce i circuiti euleriani con il teorema di Kőnig.

## Teorema del 2-fattore di Petersen

::: theorem thm:fctr-petersen-two-factor (Teorema del 2-fattore di Petersen) {lean="none: needs Euler tours and Kőnig's theorem on regular bipartite graphs; the proof is long"}
Sia $k \ge 1$. Ogni grafo $2k$-regolare ha un 2-fattore.
:::

::: proof
Ogni vertice di $G$ ha grado pari, quindi ogni componente di $G$ ha un circuito euleriano per il @thm:euler-trail. Percorri questi circuiti e orienta ogni arco nella direzione del percorso. Ogni passaggio per un vertice usa un arco per entrare e uno per uscire, e questo vale anche all'inizio, poiché il circuito è chiuso. Quindi ogni vertice ha $k$ archi uscenti e $k$ archi entranti.

Costruisci un grafo bipartito $H$ con due copie $v^+$ e $v^-$ di ogni vertice $v$. Per ogni arco da $u$ a $v$, unisci $u^+$ a $v^-$. Ogni vertice di $H$ ha grado $k$, quindi $H$ ha un accoppiamento perfetto $N$ per il @cor:match-regular.

Per ogni vertice $u$, l'accoppiamento $N$ contiene un arco $u^+ v^-$ e un arco $w^+ u^-$. Vengono da un arco $u v$ uscente da $u$ e da un arco $w u$ entrante in $u$. Sono archi distinti di $G$: se fossero lo stesso arco, allora $v = w$ e l'arco $uv$ sarebbe percorso due volte, una per verso. Quindi gli archi di $G$ che derivano da $N$ danno a ogni vertice grado esattamente 2, e formano un 2-fattore.
:::

La @fig:fctr-euler-split segue la dimostrazione sull'ottaedro, e la @fig:fctr-two-factor mostra il risultato.

::: figure fig:fctr-euler-split {fig=d3-fctr-euler-split width=0.8}
Primo riquadro: l'ottaedro, un grafo 4-regolare, con il circuito euleriano $0\,1\,3\,5\,1\,2\,3\,4\,5\,0\,2\,4\,0$ come frecce. Secondo riquadro: il grafo $H$ con un arco $u^+ v^-$ per ogni freccia da $u$ a $v$. È 2-regolare, e gli archi spessi formano un suo accoppiamento perfetto.
:::

::: figure fig:fctr-two-factor {fig=d3-fctr-two-factor width=0.4}
L'accoppiamento perfetto della @fig:fctr-euler-split manda $0 \to 2 \to 4 \to 0$ e $1 \to 3 \to 5 \to 1$, quindi il 2-fattore è dato dai due triangoli (linee continue). Gli altri archi formano l'esagono $0\,1\,2\,3\,4\,5$ (linee tratteggiate), un secondo 2-fattore.
:::

::: corollary cor:fctr-two-factorable (Grafi regolari di grado pari) {lean="none: rests on Petersen's 2-factor theorem"}
Ogni grafo $2k$-regolare con $k \ge 1$ è 2-fattorizzabile.
:::

::: proof
Per induzione su $k$. Prendi un 2-fattore $F$ per il @thm:fctr-petersen-two-factor. Allora $G - F$ è $2(k - 1)$-regolare. Per $k = 1$ non ha archi. Per $k \ge 2$ è 2-fattorizzabile per induzione, e $F$ completa la fattorizzazione.
:::

## L'algoritmo

La dimostrazione è un algoritmo, e il codice riusa due programmi di D1.

::: algorithm alg:fctr-two-factor (Un 2-fattore da un circuito euleriano)
1. trova un circuito euleriano di ogni componente con l'@alg:hierholzer
2. per ogni passo da $u$ a $v$ di un circuito, aggiungi l'arco $u^+ v^-$ a un grafo bipartito $H$
3. trova un accoppiamento perfetto $N$ di $H$ con l'@alg:bipartite-matching
4. restituisci gli archi $uv$ di $G$ con $u^+ v^- \in N$
:::

Questa è la funzione `TwoFactor` di `examples/D3/factors`. Un lato di $H$ contiene i vertici $u^+$ e l'altro i vertici $v^-$.

```go file=examples/D3/factors/factors.go region=twofactor
n := g.N()
b := matching.Graph{L: n, R: n, Adj: make([][]int, n)}
for _, comp := range components(g) {
    local := make(map[int]int, len(comp)) // the number of each vertex inside its component
    for i, v := range comp {
        local[v] = i
    }
    var edges [][2]int
    for _, e := range g.Edges() {
        if i, ok := local[e[0]]; ok {
            edges = append(edges, [2]int{i, local[e[1]]})
        }
    }
    walk := euler.Circuit(len(comp), edges)
    for s := 0; s+1 < len(walk); s++ { // the step u -> v of the circuit
        u, v := comp[walk[s]], comp[walk[s+1]]
        b.Adj[u] = append(b.Adj[u], v)
    }
}
matchL, _, _ := matching.Max(b)
factor := make([][2]int, n)
for u, v := range matchL {
    factor[u] = [2]int{u, v} // u leaves by the edge uv
}
return factor
```

Il circuito euleriano e l'accoppiamento bipartito richiedono un tempo proporzionale al più a $nm$, come in D1. La funzione `TwoFactorization` chiama `TwoFactor` $k$ volte e toglie ogni fattore, come nel @cor:fctr-two-factorable. Il test costruisce 300 grafi $2k$-regolari casuali come unioni di cicli hamiltoniani casuali, alcuni con due componenti. Verifica che i fattori siano 2-regolari e che insieme formino una partizione degli archi.

## Decomposizioni hamiltoniane

La 2-fattorizzazione più bella usa solo cicli hamiltoniani.

::: definition def:fctr-hamiltonian-decomposition (Decomposizione hamiltoniana)
Una **decomposizione hamiltoniana** di un grafo è una 2-fattorizzazione in cui ogni 2-fattore è un ciclo hamiltoniano.
:::

::: lean def:fctr-hamiltonian-decomposition
:::

Il grafo completo $K_{2k+1}$ è $2k$-regolare, e Walecki trovò una sua decomposizione hamiltoniana negli anni Ottanta dell'Ottocento. Disponi $2k$ vertici su una circonferenza e un vertice $\infty$ al centro. Uno zigzag di corde parallele attraverso la circonferenza, chiuso per $\infty$, è un ciclo hamiltoniano. Le sue $k$ rotazioni usano ogni arco una volta, come nella @fig:fctr-walecki.

::: figure fig:fctr-walecki {fig=d3-fctr-walecki width=0.85}
La decomposizione di Walecki di $K_7$ in tre cicli hamiltoniani, con 6 nel ruolo di $\infty$. Il ciclo $i$ va da 6 a $i$, attraversa a zigzag l'esagono lungo corde parallele fino a $i + 3$, e ritorna a 6. Il vertice 6 è disegnato un po' fuori dal centro, così che nessun diametro gli passi sopra.
:::

::: theorem thm:fctr-walecki (Walecki) {lean="none: Mathlib has no Hamiltonian decompositions; the explicit construction is long"}
Per ogni $k \ge 1$ il grafo completo $K_{2k+1}$ ha una decomposizione hamiltoniana.
:::

::: proof
Prendi i vertici $\infty$ e $0, 1, \dots, 2k - 1$, e conta modulo $2k$. Per $i = 0, \dots, k - 1$ sia $P_i$ il cammino
$$ i,\ i + 1,\ i - 1,\ i + 2,\ i - 2,\ \dots,\ i - (k - 1),\ i + k . $$
Questo cammino visita $i + j$ per $0 \le j \le k$ e $i - j$ per $1 \le j \le k - 1$. Questi sono $2k$ numeri diversi modulo $2k$, quindi $P_i$ è un cammino hamiltoniano dei vertici $0, \dots, 2k - 1$, con estremi $i$ e $i + k$. I suoi archi sono $\{i + j, i - j\}$, con somma $2i$, e $\{i - j, i + j + 1\}$, con somma $2i + 1$. Sia $C_i$ il cammino $P_i$ chiuso dagli archi $\infty i$ e $\infty (i + k)$, un ciclo hamiltoniano.

Un arco $ab$ con $a, b \ne \infty$ appartiene a $P_i$ solo quando $a + b \equiv 2i$ oppure $a + b \equiv 2i + 1$. Le coppie $\{2i, 2i + 1\}$ per $i = 0, \dots, k - 1$ sono disgiunte, quindi nessun arco appartiene a due cammini. Un arco $\infty a$ appartiene a $C_i$ solo quando $a \equiv i$ oppure $a \equiv i + k$, il che vale per un solo $i$. Quindi i cicli sono disgiunti sugli archi. Hanno in totale $k(2k + 1)$ archi, che è il numero di archi di $K_{2k+1}$. Quindi formano una partizione degli archi.
:::

Le corde con la stessa somma $a + b$ sono parallele nel disegno, e questo spiega gli zigzag della @fig:fctr-walecki.

::: algorithm alg:fctr-walecki (Costruzione di Walecki)
1. numera i vertici $0, 1, \dots, 2k$, con $2k$ nel ruolo di $\infty$
2. per $i = 0, \dots, k - 1$, restituisci il ciclo $2k,\ i,\ i + 1,\ i - 1,\ \dots,\ i + k$, con gli altri vertici modulo $2k$
:::

```go file=examples/D3/factors/factors.go region=walecki
m := 2 * k
cycles := make([][]int, k)
for i := 0; i < k; i++ {
    c := []int{m, i} // the extra vertex, then the zigzag from i
    for j := 1; j < k; j++ {
        c = append(c, (i+j)%m, (i-j+m)%m)
    }
    cycles[i] = append(c, (i+k)%m)
}
return cycles
```

Il test verifica per $k = 1, \dots, 15$ che ogni ciclo sia hamiltoniano e che i cicli usino ogni arco una volta. Verifica anche il girone di D1 per $K_2, K_4, \dots, K_{20}$ nello stesso modo.

::: check chk:fctr-two-factors
1. Nella @fig:fctr-euler-split, trova un altro accoppiamento perfetto di $H$. Quale 2-fattore dà?
2. Sia $k = 1$, così che $G$ sia un'unione di cicli disgiunti. Qual è il grafo $H$ della dimostrazione, e quale 2-fattore dà la dimostrazione?
3. Scrivi il ciclo $C_1$ della costruzione di Walecki per $k = 3$, e confrontalo con la @fig:fctr-walecki.
:::
